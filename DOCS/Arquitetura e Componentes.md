# Detalhe de Arquitetura e Componentes

A topologia da Fábrica 5.0 isola responsabilidades para garantir que falhas no desenvolvimento local não afetem a infraestrutura central e vice-versa. Os nós comunicam-se de forma segura através da rede Mesh (Tailscale) utilizando IPs privados (100.x.x.x).

## 1. Nó de Infraestrutura (Nó Vaio)

Atua como o "Cérebro" e o "Cofre" da operação. Focado em persistência, observabilidade e orquestração.

### A. Memória Semântica (PostgreSQL + pgvector)

O banco centralizado gerencia a memória da fábrica, eliminando bancos vetoriais isolados.

- **Schema Obrigatório:**
CREATE EXTENSION IF NOT EXISTS vector;
CREATE SCHEMA IF NOT EXISTS memory;
CREATE TABLE IF NOT EXISTS memory.context (
    id BIGSERIAL PRIMARY KEY,
    project TEXT NOT NULL,
    content TEXT NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}',
    embedding vector(1536),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);


- **Função:** Prover contexto via RAG. Antes de iniciar tarefas críticas, os agentes consultam padrões arquiteturais ou "Post-Mortems" de falhas passadas.

### B. Orquestração, Automação e Observabilidade

- **Dify:** Painel de controle central, hospeda os Prompts dos Agentes e as conexões com as ferramentas.

- **Langfuse:** Captura telemetria granular. Registra custos, tokens e latência de cada requisição que passa pelo LiteLLM.

- **n8n:** Motor de automação assíncrona. Ouve webhooks da Nuvem (ex: alertas de erro do Vercel/Supabase) e aciona os Agentes do Dify em caso de incidentes (Self-Healing).

## 2. Nó Local (Nó Pop!_OS)

Atua como os "Músculos" e o "Sistema Nervoso Periférico". Focado em roteamento de baixa latência e execução de código.

### A. LiteLLM (The Gatekeeper)

Localizado na máquina do desenvolvedor por motivos estratégicos:

- **Latência Zero:** Comunica-se instantaneamente com proxies de assinatura que rodam na mesma máquina (ex: Anthropic local).

- **Segurança:** Mantém chaves de API restritas fora do servidor Vaio.

- **Execução:** Aplica o *Tag Routing* inline através de scripts Python.

### B. Integração MCP (Model Context Protocol)

Dota os Agentes do Dify de capacidades operacionais através de servidores locais:

- **MCP-Filesystem:** Leitura e escrita de código/documentação na pasta workspaces/.

- **MCP-Terminal:** Execução de comandos bash (npm, git, docker build).

- **MCP-Linear/GitHub:** Leitura e escrita no Kanban/Issues para gestão do projeto (*Management-as-Code*).

- **MCP-Postgres:** Acesso de leitura/escrita à Memória Semântica no Vaio.
