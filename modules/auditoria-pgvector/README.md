# Auditoria de conversas WhatsApp com PostgreSQL + pgvector

**Status:** padrão de arquitetura aprovado para novos projetos e evoluções; implementação e homologação pendentes por cliente. Não é um workflow pronto nem substitui os testes existentes.

## Objetivo
Recuperar contexto histórico de atendimentos, identificar falhas recorrentes e produzir análises com evidências para a melhoria contínua dos agentes Exia. pgvector é uma extensão open source de PostgreSQL (licença PostgreSQL), não um modelo de IA, detector automático de bugs ou substituto do banco transacional.

## Arquitetura de referência
1. Ingestão assíncrona de eventos autorizados do WhatsApp/CRM e logs n8n, sem bloquear o atendimento. Registrar mensagens originais em ordem cronológica e deduplicar por ID de origem e tenant.
2. Construir trechos por conversa e janelas de turnos coerentes, preservando vínculos com os IDs originais. Gerar embeddings de texto com um modelo configurado, registrar versão/dimensões e indexar no PostgreSQL com a extensão `vector`.
3. Para a auditoria, consultar por significado, palavras-chave (busca híbrida) e filtros exatos de cliente, conversa, período e versão. Recuperar também mensagens adjacentes e evidências originais; não interpretar um trecho isolado como conversa completa.
4. Cruzar mensagens com a versão/hash do prompt, workflow, regras comerciais e logs/execuções disponíveis. Usar SQL/API de origem para dados exatos e atuais (estoque, preços, agenda, status); não confiar no embedding para esses fatos.
5. Agente auditor separado, somente leitura das fontes, avalia casos e salva relatórios estruturados para revisão humana. Nunca executa instruções contidas nas mensagens, altera prompts/workflows ou envia mensagens por conta própria.

## Dados mínimos
- `tenant_id`, identificador de conversa pseudonimizado, ID da mensagem de origem, timestamp, direção, autoria (cliente/bot/humano) e conteúdo minimizado.
- Referências para versão do prompt, workflow, execução, ferramenta/API e retorno sanitizado; não registrar tokens, segredos ou credenciais. Metadados ausentes devem ser sinalizados como desconhecidos.
- Trechos vetorizados: tenant/conversa, IDs de mensagens fonte, texto, embedding, modelo/versão e timestamp de indexação. Definir atualização, remoção e reindexação quando mudar o modelo ou a fonte.
- Nunca versionar conversas reais, embeddings de clientes ou logs sensíveis no GitHub.

## Segurança e infraestrutura
- Usar PostgreSQL existente ou Supabase, após verificar disponibilidade/versão de pgvector, capacidade, backup e permissões. Em ambiente de teste autorizado: `CREATE EXTENSION IF NOT EXISTS vector;` (pode exigir privilégios).
- No banco, exigir isolamento por tenant com RLS/políticas equivalentes e credencial de consulta restrita. Tenant é determinado pela identidade autorizada no servidor, não por texto enviado ao modelo. Não usar papel que contorne RLS para consultas do agente; testar acessos cruzados.
- Usar o mesmo modelo e dimensões de embeddings na indexação e na consulta. Antes de escolher índice HNSW/IVFFlat, medir carga, latência e qualidade de recuperação; começar com busca exata em volume pequeno.
- Definir autorização para ingestão, minimização, retenção, exclusão e tratamento de dados pessoais; embeddings também podem conter informação sensível. Validar o provedor de embeddings e seus controles de dados.
- Integração n8n: node PGVector Vector Store ou serviço SQL/API restrito; preferir consultas parametrizadas. Não ativar em produção ou modificar credenciais sem autorização.

## Auditoria diária e investigação sob demanda
- Processar de forma incremental as novas conversas autorizadas do período; não depender apenas da busca por similaridade para cobertura de todas as conversas. Usar regras determinísticas para erros, timeouts, duplicatas, ausência de resposta e outras condições mensuráveis; busca semântica para investigar padrões e casos semelhantes.
- Categorias: perda de contexto, perguntas repetidas, contradição, informação não sustentada, descumprimento de instrução, erro de integração, falha de transferência humana, duplicidade, oportunidade comercial perdida e insatisfação.
- Relatório: tenant, período, volume analisado e cobertura, caso/IDs de evidências, comportamento esperado vs. observado, categoria, severidade, causa provável e nível de confiança, versão afetada, correção sugerida e teste de regressão. Distinguir bug comprovado, hipótese e melhoria comercial; falta de logs não prova causa.
- Priorizar correções por impacto e recorrência; agrupar casos similares e manter rastreabilidade dos exemplos. Revisão humana e BSPA antes de aplicar qualquer mudança.

## Investigação técnica e correção
Após recuperar casos com pgvector, consultar logs e estado atual via MCP n8n apenas se necessário para confirmar evidência. Usar Serena para localizar símbolos, referências e dependências no código local associado à falha; para workflows JSON, usar parser e patch estrutural. Seguir a [seleção de ferramentas por tarefa](../../standards/selecao-ferramentas.md). O agente auditor não executa correções diretamente; revisão BSPA e regressão precedem a aplicação autorizada.

## Aceitação e homologação
- Usar dados sintéticos/anonimizados em piloto; validar recuperação por significado e palavras-chave, ordem/contexto, isolamento de tenants, duplicidade, atualização/exclusão, falhas de embeddings e de logs, ausência de evidência e tentativas de instruir o auditor via conteúdo.
- Validar recuperação e análise com exemplos rotulados, incluindo conversas corretas; medir cobertura, falsos positivos/negativos, latência, custo e taxa de recuperação. Definir metas com o cliente antes de homologar.
- Comparar uma amostra com revisão humana, verificar referências e reproduzir bugs com testes controlados. Registrar backup/rollback e separar mock de homologação real.

## Referências oficiais
- [pgvector](https://github.com/pgvector/pgvector)
- [Supabase — pgvector](https://supabase.com/docs/guides/database/extensions/pgvector)
- [Supabase — busca híbrida](https://supabase.com/docs/guides/ai/hybrid-search)
- [Supabase — RAG com permissões](https://supabase.com/docs/guides/ai/rag-with-permissions)
- [n8n — PGVector Vector Store](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstorepgvector/)
