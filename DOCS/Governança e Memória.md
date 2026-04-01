# Governança AI-First (Control Plane)

O Agente de Governança possui autonomia para reescrever as regras do roteador LiteLLM. Para evitar o **Paradoxo do Bloqueio** (onde a IA corrompe o próprio proxy, perdendo o acesso a si mesma), o sistema exige a utilização do Pipeline de Implantação Segura.

## 1. O Script Guarda-Costas (safe_deploy.sh)

A IA é terminantemente proibida de editar os arquivos em produção. Todo código (.py ou .yaml) é escrito na pasta isolada /staging/. Em seguida, a IA aciona este script via terminal.

#!/bin/bash
# safe_deploy.sh - Previne Suicídio Digital com Rollback Automático

echo "Iniciando Safe Deploy..."
cd /app/litellm

# 1. Backup da Produção Atual
cp config.yaml config.yaml.bak
cp router_plugin.py router_plugin.py.bak

# 2. Promover Staging para Produção
cp staging/config.yaml ./config.yaml
cp staging/router_plugin.py ./router_plugin.py

# 3. Reiniciar o Gatekeeper
docker compose restart litellm
echo "Aguardando 5 segundos para o boot..."
sleep 5

# 4. Health Check (Testar se a IA sobreviveu à própria mudança)
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:4000/health)

if [ "$HTTP_CODE" -eq 200 ]; then
    echo "SUCESSO: LiteLLM saudável (HTTP 200). Deploy concluído."
    exit 0
else
    echo "FALHA CRÍTICA (HTTP $HTTP_CODE): O novo código corrompeu o servidor."
    echo "Iniciando Rollback..."
    cp config.yaml.bak config.yaml
    cp router_plugin.py.bak router_plugin.py
    docker compose restart litellm
    echo "Rollback concluído. A Fábrica foi salva do seu erro."
    exit 1
fi


## 2. A Memória RAG (O Processo de Aprendizado)

Se o script acionar o Rollback (Exit Code 1), o Agente de Governança é instruído a:

- Analisar o erro lógico ou de sintaxe que ele mesmo cometeu.

- Usar a ferramenta **Memory-RAG** (conector MCP Postgres) para gravar um "Post-Mortem" no pgvector.

  - *Exemplo:* "Ação: Trocar provider para Groq no config.yaml. Erro: Esquecimento da chave de ambiente OS. Lição: Sempre validar chaves ao inserir novos models."

- No futuro, antes de propor uma mudança, o agente é obrigado pelo seu System Prompt a buscar no banco vetorial falhas similares. Isso garante que a IA não sofra de amnésia e repita a mesma falha na semana seguinte.
