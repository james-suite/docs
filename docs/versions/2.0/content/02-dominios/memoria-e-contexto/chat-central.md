---
id: chat-central
title: Chat central de IA
description: Conversa contínua exclusivamente na web com ferramentas dos módulos, propostas revisáveis e camada de aprovação/confiança no mesmo backend.
type: domain-plan
status: proposed
visibility: public
tags: james/2.0, planejamento, domínio, IA
related: ia-e-memoria, assistente-pessoal-rag, arquitetura-2-0, componentes-tecnicos, referencias-open-source, fases-2-0, decisoes-e-pendencias, financas, cartoes, agenda-tarefas, veiculos, diario, lugares-checkins, documentos-arquivos, notificacoes
source_refs: https://github.com/CopilotKit/OpenBot, https://laravel.com/docs/13.x/ai-sdk
updated: 2026-12-03
---

## Papel no produto

O chat central é uma peça central da experiência do James 2.0 desde as fases iniciais (protótipo mínimo junto à agenda/CalDAV na Fase 07), mantendo o produto completo, self-hosted e gratuito — mas **nunca obrigatório**. Desligar a IA, não configurar provedor/chave ou operar sem conexão externa oculta ou desativa o chat sem afetar nenhum cadastro manual, formulário, relatório ou fluxo dos módulos.

O desenho combina duas referências técnicas principais:

- **[OpenBot](https://github.com/CopilotKit/OpenBot) (MIT, self-hosted):** referência de UX e segurança para conversa com streaming, protocolo orientado a eventos/UI (AG-UI) e um **gateway explícito de aprovação e auditoria** antes de qualquer ação com efeito.
- **[Laravel AI SDK](https://laravel.com/docs/13.x/ai-sdk) (MIT, em avaliação):** candidato a harness do agente dentro do próprio monólito Laravel, modelando agentes e ferramentas como classes PHP (`description`, `schema`, `handle`) com loop de ferramentas gerenciado pelo SDK, saída estruturada e streaming.

## Experiência de conversa e propostas

- **Conversa contínua:** histórico persistente por usuário/espaço (`ai_conversations` e `ai_messages`), retomável entre sessões, com política de retenção própria (separada da auditoria vitalícia).
- **Streaming e transparência:** respostas exibidas progressivamente, com indicação clara das ferramentas consultadas, fontes clicáveis (validando existência e permissão antes de renderizar) e abstenção explícita quando não houver evidência suficiente.
- **Propostas de ação revisáveis:** toda escrita sugerida pelo modelo gera uma proposta tipada exibida no fluxo da conversa com ações diretas de **confirmar**, **editar** (inclusive abrindo o formulário do módulo quando necessário) ou **descartar**.
- **Mesmo backend dos módulos:** o chat nunca mantém regras paralelas nem acessa o banco diretamente. Cada leitura consulta serviços/queries autorizados do domínio, e cada escrita executa exclusivamente as Actions e Policies do módulo dono do dado, com idempotência, verificação de revisão e desfazer quando aplicável.

## Ferramentas iniciais por módulo (proposta)

As ferramentas entram de forma incremental: **leitura primeiro** (cálculos determinísticos, busca e resumos); **escrita somente via proposta tipada** validada pelo domínio. O modelo nunca recebe SQL, nome de tabela ou acesso fora da allowlist da tarefa atual.

**Princípio de economia de tokens (código primeiro):** oferecer o **máximo de ferramentas prontas, específicas e bem recortadas** por domínio — já fazendo filtros, agregações, cálculos, ordenação e validações em código PHP/SQL — para que o agente receba apenas o resultado enxuto e não desperdice tokens lendo listas extensas de dados crus nem fazendo várias rodadas para montar o que o código resolve diretamente. Tudo o que puder ser automatizado apenas com código (regras locais, parsers, rotinas agendadas, validações e projeções) fica em código determinístico, reservando o LLM apenas para interpretação, síntese e interação em linguagem natural.

| Módulo | Ferramentas iniciais de leitura | Ferramentas de escrita (somente via proposta) |
| --- | --- | --- |
| [Finanças](doc:financas) | Consultar saldos de contas, resumo de gastos/receitas por período/categoria/tag/pessoa (calculado no domínio), listar transações recentes e detalhar transação. | Criar rascunho de transação sem nota (`TransactionDraft`, sempre `Draft`, sem efetivar pagamento), propor classificação de tags específicas (`TagClassification`). Nunca efetiva pagamento ou transferência sem fluxo financeiro explícito. |
| [Cartões](doc:cartoes) | Consultar fatura aberta/fechada, limite comprometido, parcelas futuras e resumo por cartão. | Sem escrita direta inicial; consultas apoiam lembretes e revisão no editor financeiro. |
| [Agenda e tarefas](doc:agenda-tarefas) | Buscar compromissos por período/termo, listar tarefas pendentes e verificar disponibilidade. | Criar, editar, cancelar ou excluir compromisso (`CalendarCommand`) e criar/atualizar tarefa, sempre com alvo validado, revisão e confirmação proporcional ao efeito. |
| [Veículos](doc:veiculos) | Consultar último odômetro, histórico de abastecimentos/serviços, consumo médio e manutenções previstas. | Propor lançamento de odômetro, tarefa de manutenção ou rascunho de evento de serviço para revisão. |
| [Diário](doc:diario) | Buscar entradas em diários explicitamente autorizados (por texto/período e, na Fase 15, busca híbrida) com citações. | Propor rascunho de entrada ou vínculo a registro existente; nunca reescreve uma entrada original já salva. |
| [Lugares e check-ins](doc:lugares-checkins) | Consultar lugares cadastrados e histórico de visitas/check-ins por período. | Propor cadastro de lugar ou rascunho de visita; nunca cria check-in automático nem captura localização em segundo plano. |
| [Documentos e arquivos](doc:documentos-arquivos) | Localizar documentos por título, tipo, emissor, validade, tags e registros vinculados. | Propor atualização de metadados, validade ou vínculo documental; nunca apaga arquivo nem envia documento sensível a provedor externo sem autorização explícita. |
| [Notificações](doc:notificacoes) | Listar pendências da central de atenção e lembretes próximos. | Propor criação/adiamento de lembrete ou rascunho de e-mail, sempre sujeito à aprovação/confiança por destinatário. |

## Camada de aprovação e confiança — proposta

Em vez de exibir um cartão de aprovação genérico idêntico para toda e qualquer operação — o que gera fadiga e reduz atenção real — o chat usa uma **camada de aprovação e confiança por ferramenta e por destinatário**, registrada no banco, auditável e revogável a qualquer momento:

| Nível / política | Comportamento | Exemplos típicos |
| --- | --- | --- |
| **Leitura autorizada** | Executa dentro da allowlist da tarefa, filtrada por `space_id` e permissões de fonte; sem pedir clique prévio. | Consultar saldo, listar faturas, buscar compromissos ou entradas de diário liberadas. |
| **Escrita com confirmação obrigatória (padrão)** | Gera proposta tipada com prévia dos campos/alvos afetados e exige clique explícito em confirmar/editar/descartar. | Alterar/cancelar/excluir evento, salvar rascunho financeiro, criar/editar registros, enviar e-mail ou mensagem externa. |
| **Confiança delegada (opt-in revogável)** | Política explícita configurada pelo usuário para uma ferramenta específica (e, quando aplicável, para um destinatário/escopo específico), com registro da versão da política e desfazer disponível. | Exemplos em avaliação: criação inequívoca de evento na agenda pessoal ou aplicação automática de tags específicas (`AutomaticTags`). |
| **Bloqueado para execução automática** | Nunca elegível para confiança delegada: exige sempre ação explícita do usuário no domínio. | Efetivar pagamento/transferência, exclusão definitiva de dados/documentos, alteração de credenciais/permissões e envio de mensagens a destinatários não aprovados. |

Cada confirmação ou execução sob política de confiança registra no log de auditoria: usuário, `ai_run_id`, ferramenta, alvo e revisão esperada, política aplicada (confirmação humana vs. `policy_revision` delegada), destinatário quando houver, chave de idempotência e resultado sanitizado. Revogar uma confiança tem efeito imediato e invalida propostas pendentes incompatíveis.

## Canal único: navegador (web)

O chat central opera **exclusivamente pela interface web do James** (Livewire/Flux UI), com streaming, histórico persistente, citações clicáveis, propostas interativas e painel de políticas de confiança.

- **Sem mensageiros externos para conversa com IA:** não haverá conversa com o modelo via Telegram, WhatsApp ou outros mensageiros. Toda interação com o chat acontece no navegador.
- **Sem ditado/voz nativo no web:** entrada por voz/ditado fica fora de escopo — o usuário utiliza as ferramentas de ditado do próprio sistema operacional (desktop) ou teclado do celular diretamente no campo de texto.
- **Notificações permanecem independentes:** alertas e lembretes continuam no módulo de [Notificações](doc:notificacoes), exclusivamente via central interna, Web Push e e-mail.

## O que permanece em aberto para validação

- Formato exato de streaming e eventos de proposta na UI Livewire/Flux (avaliando Reverb/Echo vs. streaming HTTP/SSE no protótipo da Fase 07).
- Granularidade inicial da tabela de confiança (`tool_trust_policies`) por ferramenta, escopo e destinatário, e prazo de expiração das propostas pendentes.
