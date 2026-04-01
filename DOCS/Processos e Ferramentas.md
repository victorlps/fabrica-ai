# Processos e Ferramentas de Gestão AI-First

Na Fábrica 5.0, a gestão de projeto abandona o microgerenciamento humano. Adotamos o **Management-as-Code**, orquestrando o fluxo de trabalho através de repositórios Git, tickets automatizados (Linear) e automação assíncrona (n8n).

## 1. A Toolchain Completa (O Estado da Arte)

| **Camada** | **Ferramenta Escolhida** | **Onde Roda** | **Função no Ecossistema** |
| --- | --- | --- | --- |
| **Orquestração** | **Dify** | Vaio | Interface de chat e painel dos Agentes. |
| **Roteamento** | **LiteLLM** | Pop!_OS | Gatekeeper de LLMs e proteção de Rate Limits. |
| **Pesquisa** | **Brave Search (MCP)** | Nuvem | Permite ao Agente Pesquisador varrer a web em tempo real. |
| **Gestão (Kanban)** | **Linear**  (ou GitHub) | Nuvem (SaaS) | Interface de tickets conectada aos Agentes. |
| **Controle de Versão** | **GitHub** | Nuvem (SaaS) | Código fonte e gatilhos de CI/CD. |
| **Memória (RAG)** | **pgvector** | Vaio | Banco de conhecimento semântico (Post-Mortems). |
| **Observabilidade** | **Langfuse** | Vaio | Auditoria de telemetria, custos e qualidade. |
| **Automação (Alertas)** | **n8n** | Vaio | Ouve Webhooks de nuvem e integra falhas à Fábrica. |

## 2. Linear vs. GitHub Issues

Ambas as ferramentas são suportadas via servidores MCP (@linear/mcp e @modelcontextprotocol/server-github).

- **Linear (Recomendado):** É a ferramenta de estado da arte para *Agile*. Ultrarrápida, sincroniza nativamente com o Git e possui um plano Free ideal (até 250 issues). O Arquiteto IA cria os tickets aqui.

- **GitHub Issues:** Nativo e 100% gratuito. Mantém código e gestão sob o mesmo teto sem ferramentas de terceiros.

## 3. Workflow de Execução e Automação (A Dança dos Agentes)

O trabalho flui através da malha de Agentes com o mínimo de intervenção burocrática sua:

- **Briefing e Debate:** Você e o **PM** debatem. O PM cria o draft-prd.md. O **Arquiteto** lê o rascunho, consulta a **Memória RAG** para não ferir diretrizes da Fábrica e critica o PM.

- **Delegação de Pesquisa (Opcional):** Se o projeto usar uma tecnologia nova, o Arquiteto aciona o **Pesquisador** para ler a documentação na web e mastigar a informação.

- **Ticketing Automático:** Após o consenso, o Arquiteto gera o architecture.md e usa o MCP-Linear para criar Issues detalhadas.

- **Execução:** O **Engenheiro** consulta o Linear, desenvolve no Pop!_OS e faz o commit referenciando a issue (git commit -m "fix: login bug (closes LIN-12)"). A issue é fechada automaticamente pela integração do GitHub.

- **Self-Healing (Automação n8n):** * Se um App em produção (Supabase/Vercel) der erro crítico, o webhook de nuvem aciona o **n8n** no Vaio.

  - O n8n processa o erro, abre automaticamente um ticket de Bug no Linear e envia um alerta (via API do Dify ou Slack/Discord) acordando a Engenharia para investigação.

- **Auto-Learning:** O Agente de **Governança** (SRE) audita o Langfuse no fim do dia e grava aprendizados arquiteturais ou de roteamento no pgvector.

## 4. Configuração dos Servidores MCP (Nó Pop!_OS)

Para que as Squads tenham autonomia gerencial e de pesquisa, as credenciais devem estar configuradas no .mcp.json local:

{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["-y", "@linear/mcp"],
      "env": { "LINEAR_API_KEY": "sua_chave_do_linear" }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "seu_token_github" }
    },
    "postgres-memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://fabrica:senha@100.x.x.x:5432/dify"]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": { "BRAVE_API_KEY": "sua_chave_brave_aqui" }
    }
  }
}


## Conclusão

O seu papel transiciona de "digitador de código" para **Diretor da Fábrica**. Você atua como mediador no debate da concepção, aprova Pull Requests, prioriza Issues no Linear e monitora a telemetria. A engrenagem pesada de código, pesquisa web, gestão de tickets e memória (RAG) é operacionalizada pela IA de ponta a ponta.
