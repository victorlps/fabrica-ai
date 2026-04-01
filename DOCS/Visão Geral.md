# **Fábrica de Software 5.0 (Unified Mesh)**

A Fábrica 5.0 é um ecossistema de desenvolvimento "AI-First" desenhado para autonomia, resiliência e aprendizado contínuo. Ela abandona o conceito de "chatbots assistentes" e adota uma **Malha de Ação Unificada** operada por Agentes Especialistas (Multi-Agent System), unindo o poder de processamento de um servidor central com a agilidade de uma estação de trabalho local.

## **Princípios Fundamentais**

- **Inteligência Centralizada, Execução Onipresente:** A orquestração (Dify) reside no servidor, mas as "mãos" operacionais da IA (via protocolo MCP) atuam tanto na infraestrutura quanto no workspace local do desenvolvedor.

- **Data Plane de Latência Zero:** O roteamento de LLMs é feito de forma programática (Inline Python Hook) no proxy local, garantindo decisões instantâneas sem saltos de rede desnecessários.

- **Governance-as-Code (Self-Healing):** A IA possui autonomia para evoluir seu próprio sistema de roteamento, porém protegida por um pipeline de validação e rollback automático (*Safe Deploy*), impedindo a corrupção da infraestrutura.

- **Memória Semântica RAG:** O ecossistema possui "lembrança". Cada decisão arquitetural e falha técnica (Post-Mortem) é indexada em um banco vetorial (pgvector), permitindo que a fábrica aprenda com o tempo.

- **Divisão Estrita de Esferas:** A infraestrutura local (Pop!_OS + Vaio) é EXCLUSIVAMENTE a **Esteira de Produção**. Os aplicativos finais gerados (ex: AI Concilia) são **Cloud-Native** (implantados em nuvens escaláveis como Supabase, Vercel ou AWS).

## **Topologia da Malha (VPN Tailscale)**

- **Nó de Infraestrutura (Vaio):** Hospeda os serviços pesados 24/7 (Orquestrador, Memória, Observabilidade, Automação).

- **Nó Local (Pop!_OS):** Hospeda o Gatekeeper (LiteLLM), os Proxies locais de IA (ex: Claude Code) e os compiladores/workspaces do desenvolvedor.

## **Estrutura de Diretórios (Standard)**

fabrica-5.0/
├── infra/                  # Configurações do Servidor (Vaio)
├── local/                  # Configurações do Proxy e Ferramentas (Pop!_OS)
│   └── litellm/
│       ├── staging/        # Área de rascunho isolada para edição da IA
│       ├── config.yaml     # Regras de Resiliência
│       ├── router_plugin.py # Lógica de Roteamento Semântico
│       └── safe_deploy.sh  # Pipeline de rollback automático
└── workspaces/             # Projetos em desenvolvimento (Docs e Código)

