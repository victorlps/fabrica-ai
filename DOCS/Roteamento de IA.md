# Inteligência de Roteamento (Data Plane)

O roteamento na Fábrica 5.0 não depende de fluxos visuais lentos. A decisão é feita em 0ms por um **Inline Python Hook** dentro do proxy LiteLLM, garantindo que cada tarefa seja despachada para o modelo mais adequado em custo, capacidade cognitiva, janela de contexto e limites de consumo (TPM/RPM).

## 1. Funcionamento (Tag Routing e Extirpação)

Todas as requisições do Dify são enviadas para um modelo virtual chamado fabrica-default.

O System Prompt do agente inclui uma Tag Semântica na primeira linha. O plugin Python lê a tag, redireciona para o *Pool* correto e **remove a tag do prompt (extirpação)** para que a IA final receba um contexto limpo.

## 2. O Script Inquebrável (router_plugin.py)

O código é envelopado num bloco try/except. Se o Agente SRE cometer um erro lógico ao evoluir esse arquivo, o erro é engolido, a requisição sofre um fallback seguro, e a fábrica não para.

"""
router_plugin.py — Roteamento Semântico Inline (Data Plane)
"""
import logging
from litellm.integrations.custom_logger import CustomLogger

logger = logging.getLogger(__name__)

class RouterPlugin(CustomLogger):
    async def async_pre_call_hook(self, user_api_key_dict, cache, data, call_type):
        if data.get("model") != "fabrica-default":
            return data

        try:
            messages = data.get("messages", [])
            for msg in messages:
                if msg.get("role") == "system":
                    content = msg.get("content", "")
                    content_upper = content.upper()
                    
                    # Roteamento baseado em Especialidade
                    if "[TASK:CODE]" in content_upper:
                        data["model"] = "pool-code"
                        msg["content"] = content.replace("[TASK:CODE]", "").strip()
                        logger.info("[ROUTER] Rota: pool-code")
                        break
                    
                    elif "[TASK:REASON]" in content_upper:
                        data["model"] = "pool-reason"
                        msg["content"] = content.replace("[TASK:REASON]", "").strip()
                        logger.info("[ROUTER] Rota: pool-reason")
                        break
                        
                    elif "[TASK:RESEARCH]" in content_upper:
                        data["model"] = "pool-context-max" # Rota para leitura de grandes docs
                        msg["content"] = content.replace("[TASK:RESEARCH]", "").strip()
                        logger.info("[ROUTER] Rota: pool-context-max")
                        break

                    elif "[TASK:FAST]" in content_upper:
                        data["model"] = "pool-fast"
                        msg["content"] = content.replace("[TASK:FAST]", "").strip()
                        logger.info("[ROUTER] Rota: pool-fast")
                        break
            
            # Fallback balanceado se nenhuma tag for detectada
            if data.get("model") == "fabrica-default":
                data["model"] = "pool-balanced"

        except Exception as e:
            # Isolamento de Falhas: Protege a requisição contra bugs no código de roteamento
            logger.error(f"[ROUTER CRITICAL] Falha no hook. Fallback para pool-balanced: {str(e)}")
            data["model"] = "pool-balanced"

        return data

router_plugin = RouterPlugin()


## 3. Configuração de Resiliência e Arsenal de Roteamento (config.yaml)

Define os "Pools" e implementa as defesas de consumo (*Usage-Based Routing*) e transbordamento de contexto (*Context Window Fallbacks*).

model_list:
  # POOL DE CÓDIGO E BASH (Alta velocidade, Limites restritos)
  - model_name: pool-code
    litellm_params:
      model: openai/claude-sonnet-4-6 # Proxy local de assinatura
      api_base: [http://host.docker.internal:8282/v1](http://host.docker.internal:8282/v1)
      api_key: proxy-key
      tpm: 100000 # Limite de Tokens Por Minuto (Proteção de custo)
      rpm: 1000   # Limite de Requisições Por Minuto
  - model_name: pool-code # Fallback automático de Carga
    litellm_params:
      model: groq/llama3-70b-8192
      api_key: os.environ/GROQ_API_KEY
      tpm: 6000

  # POOL DE CONTEXTO MASSIVO (Para o Agente Pesquisador ler PDFs e Web)
  - model_name: pool-context-max
    litellm_params:
      model: gemini/gemini-1.5-pro-latest
      api_key: os.environ/GOOGLE_AI_API_KEY
      max_tokens: 8192 # Resposta longa permitida

  # POOL DE ARQUITETURA E CONSENSO
  - model_name: pool-reason
    litellm_params:
      model: gemini/gemini-1.5-pro-latest
      api_key: os.environ/GOOGLE_AI_API_KEY

  # POOL RÁPIDO (Gestão, RAG simples)
  - model_name: pool-fast
    litellm_params:
      model: gemini/gemini-1.5-flash-latest
      api_key: os.environ/GOOGLE_AI_API_KEY

router_settings:
  routing_strategy: usage-based-routing
  num_retries: 2
  
  # Proteção de Bloat: Se o prompt passar da janela de contexto, pula para o modelo gigante
  context_window_fallbacks:
    - {"pool-code": ["pool-context-max"]}
    - {"pool-reason": ["pool-context-max"]}
  
  # Proteção de Rate Limit: Se bater o limite TPM/RPM ou der erro 429
  fallbacks:
    - {"pool-code": ["pool-reason"]} 

litellm_settings:
  callbacks: ["router_plugin.router_plugin", "langfuse"]

