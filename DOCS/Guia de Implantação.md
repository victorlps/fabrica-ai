# Guia Prático de Implantação (Deployment)

## Fase 1: Nó de Infraestrutura (Servidor Vaio)

- Crie o diretório ~/fabrica-5.0/infra e gere o docker-compose.yml:

version: '3.8'
services:
  fabrica-postgres:
    image: pgvector/pgvector:pg16
    container_name: fabrica-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: dify
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init-db.sql:ro
    ports:
      - "5432:5432"

  fabrica-n8n:
    image: n8nio/n8n:latest
    container_name: fabrica-n8n
    restart: unless-stopped
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: fabrica-postgres
      NODES_EXCLUDE: "[]" # Permite execução de comandos no host
    volumes:
      - n8n_data:/home/node/.n8n
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - "5678:5678"

volumes:
  pg_data:
  n8n_data:


- Inicialize o Dify e o Langfuse apontando as variáveis de ambiente para o fabrica-postgres (IP da Tailscale).

## Fase 2: Nó Local (Pop!_OS)

- Crie a estrutura /local/litellm/ com config.yaml, router_plugin.py, safe_deploy.sh e a pasta staging/.

- Gere o docker-compose.yml:

version: '3.8'
services:
  litellm:
    image: ghcr.io/berriai/litellm:main-latest
    container_name: fabrica-litellm
    ports:
      - "4000:4000"
    volumes:
      - ./litellm/config.yaml:/app/config.yaml:ro
      - ./litellm/router_plugin.py:/app/router_plugin.py:ro
      - ./litellm/staging:/app/staging # Crucial para edição da IA
    env_file: .env
    command: [ "--config", "/app/config.yaml" ]


## Fase 3: Conexão Mesh Final

No painel do Dify (Nó Vaio), vá em Providers -> Adicione OpenAI-Compatible:

- URL: http://IP_LOCAL_TAILSCALE:4000/v1

- Modelo Padrão: fabrica-default
