---
id: ia-e-memoria
title: IA, provedores, contexto e contratos
description: Contratos de IA desde a fundação (opcionais por desenho), provedor local Ollama, BYOK, três camadas de memória, controle de contexto e funções iniciais.
type: domain-plan
status: proposed
visibility: public
tags: james/2.0, planejamento, domínio, IA
related: planejamento-2-0, modelo-de-dados, financas, produtos-precos, tags, agenda-tarefas, diario, lugares-checkins, notificacoes, chat-central, assistente-pessoal-rag, migrations, enums
source_refs: https://laravel.com/docs/13.x/ai-sdk, https://github.com/CopilotKit/OpenBot
updated: 2026-12-25
---

## Princípio central: na fundação, mas opcional por desenho

O James 2.0 traz os contratos de IA, contexto e memória para a fundação (Fase 02) e oferece o [Chat central](doc:chat-central) desde cedo (Fase 07), mantendo o produto completo, self-hosted e gratuito. Ao mesmo tempo, a IA é **estritamente opcional por desenho**:

- **Código determinístico primeiro, LLM por último:** automatizar o máximo possível apenas com código (regras locais, parsers determinísticos, filtros, agregações SQL, validações e fluxos prontos). Quanto mais trabalho o código fizer antes e depois, menos tokens e menos rodadas de LLM são consumidos — o modelo só entra onde linguagem natural, desambiguação ou síntese realmente forem necessários.
- **Sem IA, o James funciona 100%:** todo cadastro manual, formulário, relatório, importação, exportação, agenda, CalDAV e notificação opera integralmente sem IA configurada, sem chave de API e sem conexão externa.
- **Falha de IA nunca bloqueia o uso manual:** indisponibilidade do Ollama, erro de provedor, timeout ou orçamento esgotado degradam apenas o recurso assistido, permitindo salvar e editar qualquer registro normalmente.

### O que a IA pode fazer vs. o que nunca faz

| A IA pode | A IA nunca faz |
| --- | --- |
| Consultar dados autorizados via ferramentas de leitura do domínio (Allowlist por tarefa). | Escrever diretamente no banco de dados ou contornar Models/Actions/Policies. |
| Classificar transações/itens com tags específicas (criando tag ausente quando autorizado) e atuar como fallback fiscal revisável. | Somar valores financeiros manualmente ou substituir cálculos determinísticos do domínio. |
| Preparar propostas tipadas de escrita (rascunhos financeiros, comandos de agenda, tarefas, notas, mensagens) para revisão e confirmação proporcional. | Executar SQL arbitrário, receber nomes de tabela/classe livres ou chamar ferramentas fora da allowlist da tarefa. |
| Responder perguntas no [Chat central](doc:chat-central) com citações validadas e abster-se quando faltar evidência. | Alternar silenciosamente de provedor, chave ou modelo em caso de erro ou quota excedida. |
| Aprender preferências apenas como candidatas até confirmação explícita do usuário. | Efetivar pagamentos/transferências, alterar categorias financeiras ou enviar mensagens externas sem autorização/confirmação. |

## Contratos desde a fundação

Trazer estes contratos para a Fase 02 evita retrabalho quando o chat central, a IA inicial completa e o RAG forem ativados:

- **Fontes autorizadas por módulo:** cada módulo declara o que pode ser consultado/indexado; o usuário liga ou desliga fontes (diário íntimo, saúde, finanças, coordenadas e **dados sensíveis do perfil pessoal** como CPF/RG exigem consentimento explícito).
- **Propostas tipadas de ação:** toda escrita assistida nasce como proposta estruturada com alvo, revisão esperada e esquema validado no servidor.
- **Confirmação proporcional ao efeito:** leitura autorizada roda na allowlist; escrita exige revisão/confirmação por padrão, com suporte a políticas explícitas de confiança por ferramenta e destinatário no [Chat central](doc:chat-central).
- **Idempotência e desfazer:** toda execução e aplicação usa chave idempotente e verificação de revisão para não duplicar registros nem aplicar mudanças obsoletas; operações aplicáveis oferecem desfazer rastreável.
- **Auditoria, retenção e revogação:** registrar quem pediu, qual ferramenta/modelo rodou, qual política autorizou e o resultado sanitizado (sem chain-of-thought nem segredos). Revogar permissão ou apagar fonte tem efeito imediato e invalida propostas e dados derivados.

## Três camadas de memória e contexto

O James separa três camadas com contratos e ciclos de vida distintos:

1. **Fonte factual:** os registros tipados dos módulos (transações, pagamentos, faturas, eventos, veículos, documentos, entradas de diário, lugares). É sempre a única fonte oficial dos fatos.
2. **Índice derivado:** trechos, resumos e embeddings reconstruíveis, sempre armazenando fonte (`record_id`), revisão (`source_revision`), modelo e versão do chunker. Editar, arquivar fora do escopo, revogar acesso ou apagar a fonte invalida imediatamente seus trechos, vetores e resumos.
3. **Memória confirmada (Decisão fechada — 25/12/2026):** preferências e fatos pessoais que o usuário visualiza, corrige, confirma e apaga em painel próprio. A fonte canônica é o banco (**PostgreSQL**), com **exportação/edição legível em Markdown** e índice derivado reconstruível. A memória nasce só do que o dono escreveu ou validou; qualquer inferência do modelo fica como candidata até confirmação explícita, carregando validade temporal. **Esquecer de propósito** apaga o fato e grava uma entrada em blocklist ("não re-extrair") para impedir que a IA volte a inferi-lo. A memória é **global compartilhada por padrão**, com opção de **sidechat isolado ("sem memória global")**. Conversas via cliente MCP externo podem ser gravadas no histórico com badge de proveniência (`mcp_client_id`), e procedimentos recorrentes aprendidos pela IA nascem como rascunhos de receita/regra reutilizável ativados somente após aprovação do dono.

### Rotina noturna (sleep) de memória em duas fases

Por decisão de 21/12/2026, a consolidação noturna roda em duas fases:
- Fase 1 faz apenas higiene não-destrutiva: deduplica cópias exatas, reindexa e marca memórias possivelmente obsoletas como candidatas.
- Fase 2 concentra edição, fusão semântica e poda, sempre esperando aprovação do dono e sem apagar histórico.

## Controle de contexto explícito

Antes de montar qualquer prompt, o backend aplica um pipeline determinístico de contexto:

1. **Roteador explícito e Skills sob demanda (`SKILL.md`):** classifica a entrada em **busca textual**, **consulta numérica**, **ação** ou **não suportado** (evitando enviar consultas simples ou não permitidas ao modelo sem necessidade). Seguindo o padrão `managed-skills` (como em [OpenBot (Nightly Labs)](https://github.com/nightly-labs/openbot)), mantém apenas um catálogo mínimo (nome + descrição curta) de *skills* por domínio (`financas`, `agenda`, `veiculos`, `gmail-triagem`, `agendamentos-filtros` etc.) e carrega o `SKILL.md` completo e suas ferramentas **somente** quando relevantes para a solicitação atual.
2. **Recuperação híbrida e camadas de contexto:** antes de acionar RAG, o roteador monta o contexto em camadas em vez de despejar tudo no prompt. O pacote de evidência é limitado e deduplicado, e a busca declara sua completude (quando não varreu tudo). Combina SQL/Actions para valores, saldos e relações tipadas com o **Meilisearch desde a fundação** (busca textual e semântica).
3. **Orçamento, compactação e retenção (`retain`):** impõe limites explícitos de fontes, quantidade de trechos, janela de período e tamanho máximo de contexto, filtrados por `user_id` e permissões no servidor. No Chat Central contínuo, aplica **janela deslizante** nas mensagens recentes, monitor de uso da janela e **compactação progressiva** do histórico antigo — precedida por extração (`retain`) de fatos/preferências candidatas para a memória confirmada (evitando "amnésia de compactação"), mantendo Side Chats isolados quando configurado.
4. **Validação de citações e abstenção:** toda referência retornada pelo modelo é validada contra os registros autorizados antes de ser exibida. Sem evidência suficiente, a resposta declara claramente que não encontrou dados — sem completar lacunas com palpite.

## Provedores gratuitos e self-hosted

- **Padrão — Ollama local (endpoint compatível com OpenAI):** roda no próprio servidor do usuário (instalação direta no sistema operacional), sem custo por uso e sem enviar dados pessoais para serviços externos.
- **Opção — Chave pessoal do usuário (BYOK):** conexão própria para provedor externo compatível, mantendo cobrança e quota separadas por usuário.
- **Opção — Chave da instalação:** oferecida pelo administrador da instalação apenas quando explicitamente habilitada e sempre acompanhada de orçamento por usuário.
- **Configuração pela interface:** provedor, modelo padrão, modelo específico por função/tarefa (ex.: chat, classificação de tags, fallback fiscal, embeddings na Fase 15), chave pessoal (BYOK), orçamento e teste de conexão podem ser configurados e trocados diretamente pela interface do James, sem precisar editar arquivos de ambiente no servidor a cada ajuste.
- **Segurança de credenciais:** chaves pessoais ficam criptografadas no servidor, mascaradas na UI e fora de exportações, auditoria e logs. A chave de criptografia integra o procedimento de backup/recuperação da instalação (não equivale a criptografia ponta a ponta contra o administrador do servidor). O mesmo princípio estende-se à proposta de **credenciais opacas (*Blind Credential Injection*)** para login em portais externos em background: o LLM nunca recebe senhas/tokens (apenas um `credential_id` e `allowed_domains`), o backend aplica *domain pinning* estrito e *redaction* automática nas saídas, pausa em 2FA/CAPTCHA e mantém credenciais bancárias bloqueadas para automação ([Chat central](doc:chat-central) e [Migration 12](doc:migration-12-ai)).
- **Sem fallback silencioso:** falha, indisponibilidade ou quota excedida nunca trocam automaticamente de provedor, chave ou modelo em segundo plano. Endpoints locais/customizados passam por validação administrativa para impedir SSRF contra serviços internos não autorizados.

## Tokenização reversível de dado sensível para IA (Decisão fechada — 25/12/2026)

Antes de qualquer contexto chegar ao modelo, o backend substitui deterministicamente dados sensíveis por placeholders efêmeros, garantindo que a IA não veja valores reais sem necessidade:

- **Escopo tokenizado (dono e terceiros):** CPF, CNPJ, RG e números de documento, conta/agência, cartão, chave Pix, telefone/WhatsApp, e-mail, endereço e placa/RENAVAM. **Não tokenizam:** nomes de contato e valores/saldos financeiros.
- **Placeholders por conversa e por valor canônico:** cada conversa gera tokens novos (`{{CPF_1}}`, `{{PIX_1}}` etc.). Quando o mesmo valor canônico aparece em vários papéis (ex.: CPF que também é chave Pix ou telefone), recebe **um único token** com os papéis anotados.
- **Mapa efêmero e persistência limpa:** o mapa `token ↔ valor` existe apenas no servidor e **expira com a conversa**. Memória confirmada, transcrições, logs e índices de busca guardam apenas a referência à entidade/campo ou o placeholder — nunca valores reais nem tokens reaproveitados de conversas antigas.
- **Detokenização e saídas externas:** o software substitui de volta pelo valor real automaticamente apenas na tela/canal autenticado do dono. Qualquer saída para terceiros (ex.: WhatsApp/e-mail) exige **confirmação explícita exibindo a prévia do texto final detokenizado** antes do envio.
- **Exceção com consentimento pontual:** se uma tarefa realmente exigir que o modelo receba o valor real, o fluxo pede consentimento explícito pontual — podendo liberar para **qualquer provedor** configurado quando autorizado pelo dono naquela ação.

## Harness do agente: Laravel AI SDK (em avaliação)

O [Laravel AI SDK](https://laravel.com/docs/13.x/ai-sdk) (MIT) é o candidato principal para atuar como harness do agente dentro do Laravel:

- Modela **agentes** e **ferramentas** como classes PHP com `description`, `schema` e `handle`, gerenciando o loop de chamadas de ferramenta, saída estruturada e streaming sobre provedores (incluindo Ollama/OpenAI-compatible e BYOK).
- **Limite explícito:** o SDK não concede controle automático sobre todo o Laravel nem acesso direto ao banco. Cada ferramenta precisa ser criada, descrita, validada e autorizada explicitamente no domínio do James, passando pelas Policies e Actions correspondentes e evitando configuração global mutável entre usuários em workers compartilhados.
- A adoção definitiva será validada em protótipo (compatibilidade com o kit de 2027, streaming, Ollama local e isolamento de credenciais por execução).

## Funções iniciais especializadas

Além do [Chat central](doc:chat-central) (que entra em versão mínima na Fase 07), a Fase 10 entrega as funções especializadas integradas aos formulários:

### Classificação de tags para transações e itens (Decisão fechada — 25/12/2026)

1. Aplicar regra local explícita por empresa/texto e opções já confirmadas antes de chamar o modelo.
2. Enviar somente descrição, tipo de registro e contexto mínimo autorizado, com a lista de tags existentes do catálogo do dono.
3. **A IA classifica apenas em tags já existentes no catálogo (nunca cria tag nova sozinha).** Se nenhuma tag existente descrever o registro com precisão, a IA apenas **sugere um nome candidato** para aprovação explícita do dono antes de criar a tag.
4. Registrar execução, provedor/modelo, versão do prompt, revisão do registro, uso e resultado sanitizado. Categorias financeiras nunca são alteradas por IA.

### Técnicas de IA (Adiado — 25/12/2026)

Todas as escolhas detalhadas de técnicas de IA — incluindo política de *structured output*, embeddings local vs API, modelo específico, reranking, chunking fino, guardrails detalhados contra *prompt injection*, roteamento de modelos e *evals* — estão **explicitamente adiadas aguardando o deep research pendente**.

### Fallback para documentos fiscais

Primeiro tentar XML/payload estruturado e o leitor determinístico disponível para a UF. Usar `FiscalExtraction` apenas como fallback quando esses caminhos não cobrirem o documento, com autorização específica antes de enviar nota/imagem à conexão escolhida. Campos extraídos são candidatos revisáveis com proveniência; o modelo nunca confirma compra, pagador, conta ou pagamento.

### Rascunho de transação sem nota (`TransactionDraft`)

Interpreta descrições naturais (ex.: “ontem gastei R$ 28 no Café Central”) e cria uma `FinancialTransaction` em estado `Draft`, sem `FiscalDocument`. Campos ausentes ou ambíguos geram pergunta, não palpite. Não presume pagador, conta, cartão, categoria ou pagamento efetivado. Identificação de produtos respeita GTIN global vs. PLU/SKU/RCN por estabelecimento/empresa e decodificação determinística de etiquetas variáveis.

### Comandos explícitos de agenda (`CalendarCommand`)

Interpreta pedidos como “dia 2 de novembro às 14h tenho dentista” em proposta tipada (`Create`, `Update`, `Cancel` ou `Delete`) usando as mesmas ferramentas de agenda do [Chat central](doc:chat-central). Edição, cancelamento e exclusão exigem confirmação mostrando alvo e mudanças; criação inequívoca pode usar política de confiança delegada (opt-in) com desfazer e auditoria.

## Custo, orçamento e falhas

- **Local e determinístico primeiro:** automatizar o máximo de etapas possível só com código (regras locais, parsers, consultas SQL/Scout já filtradas e agregadas, validações e cálculos prontos) antes de acionar qualquer LLM. Oferecer o máximo de ferramentas prontas e específicas para devolver respostas já resumidas/estruturadas, evitando enviar listas grandes de dados crus ou gastar múltiplas rodadas e tokens desnecessários. Escolher sempre o menor modelo/fluxo que atende à tarefa.
- **Orçamento explícito:** controle por função e por usuário (e global na chave da instalação), com reserva sob bloqueio antes da chamada e reconciliação após conclusão. Contagem/custo desconhecido aparece como desconhecido/estimado, nunca como zero.
- **Idempotência e dados sanitizados:** timeout, cancelamento e repetição respeitam chave idempotente; não guardar prompts completos por padrão quando bastarem hash, versão e resultado estruturado. Descrições, notas e textos externos são tratados como conteúdo não confiável contra *prompt injection*.
- **Preparação assistida para migração:** continua como ajuda opcional (inclusive externa sobre cópia exportada do 1.x), seguindo [Compatibilidade 1.x](doc:compatibilidade-legado).
