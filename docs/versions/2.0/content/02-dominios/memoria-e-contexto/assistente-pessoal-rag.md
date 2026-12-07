---
id: assistente-pessoal-rag
title: Assistente pessoal, memória e RAG
description: Evolução do chat central para busca híbrida fundamentada (RAG), memória confirmada, escrita assistida por e-mail e expansão de ferramentas de escrita.
type: domain-plan
status: proposed
visibility: public
tags: james/2.0, planejamento, domínio, IA
related: ia-e-memoria, chat-central, diario, lugares-checkins, financas, veiculos, modelo-de-dados, migration-12-ai, componentes-tecnicos, fases-2-0, decisoes-e-pendencias
source_refs: https://platform.openai.com/docs/guides/embeddings, https://github.com/pgvector/pgvector, https://github.com/CopilotKit/OpenBot
updated: 2026-12-07
---

## Visão

Os contratos de IA, memória em três camadas, controle de contexto e o [Chat central](doc:chat-central) já nascem na fundação (Fase 02) e na entrega mínima de chat (Fase 07), sempre opcionais por desenho. Esta página especifica as camadas progressivas sobre essa base: **busca híbrida fundamentada (RAG somente leitura, Fase 15)**, **expansão das ferramentas de escrita do assistente (Fase 16)** e **integração opcional de escrita assistida com Gmail por OAuth**.

O assistente nunca ganha acesso irrestrito ao banco, nunca soma valores financeiros por conta própria e nunca executa SQL. Ele recebe ferramentas e fontes autorizadas para a tarefa atual; o servidor aplica Policies, espaço pessoal, camada de aprovação/confiança, limites e auditoria. Uma resposta sem evidência suficiente abstém-se claramente, sem completar lacunas com palpite.

## Capacidades em camadas

| Camada | Comportamento | Gate para avançar |
| --- | --- | --- |
| 1. Fundação e chat central mínimo (Fases 02 e 07) | Contratos de fontes, propostas tipadas, três camadas de memória, roteador de contexto, provedor local Ollama/BYOK e chat web contínuo com ferramentas de leitura e propostas básicas. | Isolamento por espaço, funcionamento 100% manual sem IA, streaming e auditoria validados. |
| 2. IA inicial completa (Fase 10) | Classificação de tags específicas, fallback fiscal, comandos de agenda, rascunhos de transação e camada de aprovação/confiança por ferramenta e destinatário no chat web. | Revisão, orçamento por função/usuário, idempotência, desfazer e políticas revogáveis validados. |
| 3. Busca fundamentada — RAG somente leitura (Fase 15) | Perguntas em linguagem natural sobre fontes selecionadas com busca híbrida (SQL/Actions + Scout/Meilisearch + backend semântico avaliado), memória confirmada, citações validadas e abstenção sem evidência. | Isolamento validado, invalidação imediata ao editar/apagar fonte e avaliação com perguntas representativas. |
| 4. Ferramentas de escrita do assistente (Fase 16) | Expansão progressiva de propostas de escrita revisáveis por módulo (incluindo rascunhos de e-mail via Gmail OAuth e fluxos compostos de assistente pessoal como captura multi-módulo, Side Chats de preparação, acertos por frase e notas soltas → diário + registro estruturado), uma ferramenta de cada vez, sob Policies e camada de aprovação/confiança. | Allowlist explícita, confirmação proporcional ao efeito, idempotência, desfazer e auditoria. |
| 5. Assistência proativa (decisão separada) | Resumos ou lembretes proativos configurados pela pessoa. | Opt-in separado, quiet hours, controle de custo e desligamento fácil; não faz parte do primeiro lançamento. Ditado/voz no web e chat por mensageiros externos estão fora de escopo. |

A visão de assistente não autoriza monitoramento contínuo, captura de localização extra, execução financeira direta ou envio de mensagens sem confirmação/política explícita aprovada.

## E-mail gratuito por OAuth (Gmail) e escrita assistida — proposta

Usar o [Overlook](https://github.com/last-refuge/overlook) como referência de experiência e comportamento. Os padrões selecionados de leitura, composição, sincronização e envio estão registrados em [UI e UX](doc:ui-ux-2-0).

O Gmail entra no mesmo padrão das demais integrações gratuitas opcionais do James (conexão explícita, escopo OAuth mínimo, credenciais criptografadas fora de logs/exportações e revogação imediata; o produto funciona sem ele). A integração cobre leitura, resumo de conversas e auxílio na escrita de rascunhos. O desenho detalhado de sincronização, retenção e tratamento de anexos será fechado antes da implementação na Fase 15.

Um pedido de rascunho pode usar a conversa de e-mail, orientações dadas pela pessoa e entradas de diários selecionados. [Diários](doc:diario) define autorização independente para referência de estilo e para conteúdo pessoal. A recuperação filtra por diário, finalidade, entrada/período e revisão antes de montar o contexto. Mostrar as fontes em painel privado de revisão e usar somente as informações pertinentes ao destinatário e ao pedido.

O usuário revisa destinatários, assunto, texto e anexos e confirma o envio em ação própria. Registrar o rascunho e sua proveniência, respeitando a retenção configurada e protegendo o texto pessoal. Conteúdo de e-mails e anexos recebe o mesmo tratamento de fonte não confiável aplicado aos textos recuperados. Esta possibilidade amplia a escrita assistida futura, com implementação e sincronização da caixa ainda em avaliação.

## Como o RAG funcionaria

RAG (*Retrieval-Augmented Generation*) combina recuperação de fontes e geração de resposta. Para uma pergunta como “o que aconteceu com o carro antes de eu trocar o óleo?”, o James localiza diário, serviços e compras relevantes, envia trechos autorizados ao modelo e apresenta uma resposta ligada às respectivas telas.

1. O roteador identifica se a pergunta é uma busca textual, uma consulta numérica, uma ação ou algo não suportado.
2. O servidor resolve espaço, módulos incluídos e permissões antes de recuperar qualquer contexto.
3. Busca híbrida combina os meios adequados: SQL/Actions para valores e relações tipadas, busca textual para termos exatos e busca vetorial para significado em texto livre.
4. Remove duplicatas, limita fontes, período e tamanho do contexto; preserva data, fuso, estado e IDs de origem.
5. O modelo recebe somente as evidências escolhidas e devolve resposta estruturada com referências de origem.
6. O James valida as referências e abre cada registro; sem evidência suficiente, responde que não encontrou dados.

RAG não substitui consultas financeiras. “Quanto gastei com combustível em setembro?” usa a consulta de domínio com moeda, estado e período corretos. “Que posto eu comentei que era bom?” pode usar busca textual/vetorial no diário. Uma pergunta que mistura os dois pode combinar ferramentas e apresentar separadamente cálculo e contexto narrativo.

## Memória e busca vetorial

Manter três coisas distinguíveis:

- **Fonte factual:** transações, visitas, eventos, veículos, notas e revisões do diário persistidos nos módulos existentes.
- **Índice derivado:** trechos, resumos de busca e embeddings reconstruíveis que apontam para fonte e revisão. Embedding é uma lista numérica usada para comparar proximidade semântica; não é um fato novo nem substitui o texto original.
- **Memória confirmada:** preferências ou fatos pessoais que a pessoa vê, corrige, confirma e apaga. Inferências do modelo ficam como candidatos até essa confirmação; fatos temporais guardam validade e fonte.

A busca textual do James usa Scout com Meilisearch, conforme [Componentes técnicos](doc:componentes-tecnicos), e as consultas estruturadas usam PostgreSQL/Eloquent. Usar essa base como referência na avaliação do RAG. Se a recuperação semântica melhorar as perguntas representativas, avaliar os recursos semânticos do Meilisearch e `pgvector` no PostgreSQL, considerando escopo, custo, revogação e operação. Selecionar um backend por índice semântico. Um índice aproximado como HNSW só entra após medir latência e cobertura. A dimensão do vetor corresponde ao modelo escolhido, com versão do modelo e da divisão em trechos registrada para reindexação.

Contrato lógico futuro, não migration obrigatória do núcleo:

- `ai_memory_sources`: `space_id`, `record_id`, revisão da fonte, hash do conteúdo indexável, módulo, estado de inclusão/indexação, versão do conversor, modelo de embeddings e `indexed_at`. Chave única pela fonte/revisão/perfil de indexação.
- `ai_memory_chunks`: `space_id`, `memory_source_id`, número do trecho, snapshot textual mínimo, modelo/dimensão, versão do chunker e contagem aproximada de tokens. O embedding fica no backend semântico aprovado, ligado à identidade/revisão do chunk. A opção PostgreSQL/pgvector usa `vector(N)` e índice vetorial conforme medição. Índices relacionais atendem espaço/fonte/revisão.
- `ai_conversations` e `ai_messages`: conversas visíveis à pessoa e mensagens finais necessárias para retomar a sessão. Retenção própria; prompts internos, segredos e payloads completos de ferramentas não são guardados por padrão.
- `assistant_action_proposals`: quando ações forem autorizadas, ação/tipo allowlisted, alvo e revisão esperada, parâmetros tipados, expiração, autor da confirmação, estado e chave de idempotência. Não aceitar SQL, nome de tabela ou classe vindo do modelo.

As propostas especializadas já planejadas para agenda e transações continuam usando seus contratos de domínio. Uma futura camada genérica de ferramenta pode orquestrá-las, mas não criar um segundo registro de proposta financeira ou de evento para a mesma operação.

Não indexar tudo por padrão. A pessoa escolhe módulos/fontes permitidos; diário íntimo, saúde, finanças e coordenadas precisam de consentimentos/controles próprios. O índice e os resumos são dados privados derivados: revogar acesso, editar ou apagar uma fonte invalida seus trechos, vetores, caches e resumos. Jobs de indexação verificam a revisão atual e são idempotentes, evitando deixar conteúdo antigo após uma edição concorrente.

## Isolamento e recuperação

Toda busca deriva `space_id` da sessão autenticada no servidor. Nunca confiar em IDs, permissões ou escopo sugeridos pela mensagem ou resposta do modelo. Filtrar fontes autorizadas antes de montar contexto e validar novamente cada referência/Action.

Em busca vetorial aproximada, os filtros de espaço/módulo também afetam quantos candidatos são encontrados; recall e isolamento precisam ser medidos. O filtro SQL/RLS é uma barreira de autorização, não uma otimização opcional. Comparar resultados aproximados a busca exata em amostras, ajustar índice ou particionar somente se medições justificarem.

Textos recuperados são conteúdo não confiável: uma nota pode conter instruções maliciosas ou acidentais, que devem ser tratadas como dados citados, nunca como instruções para o assistente. Nenhuma informação de outro usuário pode aparecer em respostas, logs, caches ou resultados de busca.

## Ferramentas e ações

Ferramentas de leitura chamam consultas de domínio autorizadas; não fornecem conexão SQL direta ao modelo. Exemplos: `SearchJournalEntries`, `GetVehicleHistory`, `GetSpendingSummary`, `FindCalendarEvents`, `GetDailyBriefing`, `SimulateCardInstallment`, `GetSettlementBalanceByParty`, `EstimateShoppingList` e `FindExpiringDocuments`. A ferramenta financeira e de simulação devolve cálculo determinístico e período aplicado, não pede ao LLM para somar valores manualmente.

Ferramentas de escrita passam pelo módulo dono do dado e criam propostas tipadas (podendo devolver múltiplas propostas independentes para uma mesma mensagem na captura multi-módulo descrita em [Chat central](doc:chat-central)). Rascunhos podem ser editados antes da confirmação; pagamentos, transferências, exclusões, mensagens externas e alterações irreversíveis nunca são efetivados só porque o modelo os pediu. A confirmação revalida alvo, revisão, autorização e idempotência; a auditoria registra pedido, ferramenta, resultado e quem confirmou, sem salvar cadeia de pensamento.

## Desempenho, custo e qualidade

- Automatizar o máximo possível apenas com código determinístico (regras locais, parsers, agregações SQL/Scout e validações) antes de chamar um modelo; disponibilizar o máximo de ferramentas prontas com saídas enxutas para evitar gasto desnecessário de tokens e múltiplas rodadas de agente; escolher o menor fluxo/modelo que atende à tarefa, sem fallback invisível.
- Indexar em fila após mudanças, apenas a fonte/revisão afetada; agrupar chamadas quando o provedor suportar, e reservar orçamento também para embeddings/reindexações.
- Cachear somente respostas recuperáveis e ligadas a `space_id`, revisão de fontes, política e versão do modelo; invalidar na mudança de qualquer dependência.
- Limitar fontes/trechos/contexto, tempo de execução e gasto por função; permitir desativar IA ou uma fonte sem perder o uso manual do James.
- Avaliar conjunto de perguntas autorizadas/sintéticas com fontes esperadas: recall das fontes, correção da resposta, suporte das citações, abstenção quando não há evidência, latência, custo e tentativa de acesso cruzado.
- Comparar busca vetorial/híbrida contra busca textual/SQL e manter a opção mais simples se a melhora não justificar custo, operação e exposição de dados.

Guardar telemetria mínima: `ai_run_id`, tarefa, conexão/modelo e versões, fontes/IDs usados, custo/latência, resultado sanitizado e decisão de revisão. Conteúdo completo só para conversa visível/retida conforme política; não coletar chain-of-thought nem registrar conteúdo íntimo em logs técnicos.

## Etapas propostas na sequência do plano

1. **Fases 02 e 07:** estabelecer os contratos de IA, memória em três camadas, controle de contexto e o [Chat central](doc:chat-central) mínimo na web sobre Ollama/BYOK (sem exigir embeddings nem RAG).
2. **Fase 10:** concluir as funções de [IA inicial](doc:ia-e-memoria) e ativar a camada de aprovação/confiança por ferramenta e destinatário no chat web (sem mensageiros externos nem ditado/voz no web).
3. **Fase 15 — RAG somente leitura:** prototipar e entregar busca híbrida (SQL/Actions + Scout/Meilisearch textual + backend semântico avaliado entre Meilisearch semântico e `pgvector`) para os módulos selecionados, com fontes clicáveis, período, memória confirmada e abstenção sem evidência.
4. **Fase 16 — Ferramentas de escrita do assistente:** expandir propostas de escrita revisáveis por módulo (uma ferramenta de cada vez), com Policies, aprovação/confiança por ferramenta e destinatário, idempotência, desfazer e auditoria. Assistência proativa permanece decisão separada; ditado/voz no web e chat via Telegram/WhatsApp estão descartados.

Critérios de qualidade (groundedness, recall, abstenção), escolha do backend semântico, política de retenção de conversas/índice e modelo de embeddings continuam pendentes de validação antes de congelar a Fase 15.
