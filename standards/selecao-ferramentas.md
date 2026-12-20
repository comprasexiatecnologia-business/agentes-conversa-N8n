# Seleção de ferramentas por tarefa — Serena, n8n e pgvector

**Padrão Exia:** usar a ferramenta mais específica e econômica para a informação ou ação necessária. Não executar todas as ferramentas em todas as tarefas. Serena é MCP local para desenvolvimento; pgvector é extensão de dados para recuperação de contexto; MCP n8n é acesso à instância autorizada.

## Roteamento obrigatório

| Necessidade | Primeira escolha | Complemento somente se necessário |
|---|---|---|
| Ler um Markdown conhecido, um fragmento simples ou editar texto pontual | Ferramentas nativas de arquivos, busca e patch | Serena somente se houver benefício estrutural real |
| Localizar funções, classes, símbolos, referências e dependências no código local; refatorar JS/TS/Python suportados | Serena (MCP local, backend LSP) | Git diff e testes locais |
| Alterar nodes/conexões em export JSON de workflow | Parser JSON, patch estrutural e validação local; skill oficial n8n específica | Serena para código extraído ou scripts associados e suportados, não para validar semântica do workflow |
| Entender configuração, expressões, tipos de nodes e boas práticas | Skill oficial n8n correspondente e documentação oficial | MCP n8n apenas para descobrir contrato/estado real autorizado |
| Consultar execução, logs, workflow ou estado atual do n8n | MCP n8n/API autorizada, consulta pontual | Snapshot local sanitizado e Serena somente para investigação do código |
| Buscar contexto por significado em conversas do WhatsApp, documentos ou casos semelhantes | PostgreSQL + pgvector, busca híbrida e filtros do tenant | SQL para recuperar a sequência original, logs/prompt e auditor conforme módulo |
| Consultar fatos exatos (IDs, hora, preço, estoque, agenda, contagens, status) | SQL parametrizado/API da fonte de verdade | pgvector apenas para descobrir candidatos, nunca como prova do fato |
| Validar correção, regressão e segurança | Testes determinísticos, mocks e diff Git | Homologação controlada com APIs reais quando autorizada |

## Instalação do Serena no Mac
Pré-requisito: [uv](https://docs.astral.sh/uv/getting-started/installation/) instalado. Se já houver Serena, conferir `serena --help`, versão e configuração antes de reinstalar. A documentação oficial recomenda instalar pelo uv, não por marketplaces MCP/plugin.

No Terminal, com autorização para instalar:
```bash
uv tool install -p 3.13 serena-agent
serena init
```

Configurar somente os clientes utilizados:
```bash
# Claude Code
serena setup claude-code

# OpenAI Codex
serena setup codex
```

Reiniciar o agente, abrir na raiz do projeto autorizado e verificar conexão via `/mcp`. No app Codex, confirmar explicitamente que o projeto correto foi ativado. Evitar conexões duplicadas. Selecionar o contexto próprio do cliente (claude-code/codex) para reduzir ferramentas sobrepostas; confirmar ferramentas e linguagens realmente disponíveis antes de prometer capacidades. Em ambiente com instalação não permitida, usar ferramentas locais nativas e registrar a pendência.

## Modo eficiente de trabalho
1. Classificar a tarefa e escolher a fonte de verdade pelo quadro acima; carregar só a skill/referência específica.
2. Se necessário, ativar Serena apenas na pasta local autorizada do cliente. Confirmar raiz e linguagem; consultar índice de símbolos/estrutura antes de abrir corpos e referências relevantes. Usar leitura por trecho em vez de arquivos completos. Permitir fallback nativo se o LSP estiver indisponível ou a operação for simples.
3. Uma vez identificada a causa, produzir patch mínimo, verificar referências afetadas, revisar Git diff e executar testes locais. Não indexar todo repositório por padrão; indexar apenas quando volume e recorrência justificarem.
4. Para auditoria de conversas, aplicar o [módulo pgvector](../modules/auditoria-pgvector/README.md). Usar busca vetorial limitada e recuperar evidências cronológicas; chamar MCP n8n somente para lacunas que exijam estado/log real. Usar Serena depois, apenas para localizar/corrigir código local relacionado ao diagnóstico.
5. Reutilizar snapshots, hashes e checkpoints; não reler o mesmo arquivo nem reconsultar o mesmo dado sem mudança de versão. Encerrar com evidências e pendências, sem alegar economia sem medição.

## Segurança
- Não indexar/persistir segredos, exports reais, logs sensíveis, contatos, backups ou dados de outros clientes. Revisar ignore rules e escopo do projeto antes de ativar; manter estado local e memórias Serena fora do Git e nunca gravar informações sensíveis em memória. Usar workspaces isolados por cliente.
- Serena não autentica, testa ou opera workflows n8n por si só. Não utilizar suas ferramentas de shell para contornar permissões, realizar ações externas ou publicar automaticamente.
- Em investigação de incidentes, separar correção proposta de alteração aplicada; respeitar BSPA, backup, autorização explícita, regressão e rollback.
- Licença do Serena: aplicação GPL-3.0-or-later; SolidLSP MIT. Usar como ferramenta separada de desenvolvimento; revisar obrigações antes de redistribuir/embutir componentes em produto proprietário.

## Referências oficiais
- [Serena](https://github.com/oraios/serena)
- [Configuração de clientes Claude Code e Codex](https://oraios.github.io/serena/02-usage/030_clients.html)
- [Workflow de projeto](https://github.com/oraios/serena/blob/main/docs/02-usage/040_workflow.md)
- [Skills oficiais n8n](https://github.com/n8n-io/skills)
