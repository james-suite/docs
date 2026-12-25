---
id: seguranca-backup-whatsapp-propostas
title: Segurança, backup, WhatsApp e decisões técnicas (propostas)
description: Defaults recomendados após confronto das pesquisas externas, todos pendentes de validação do Arthur.
type: planning
status: proposed
visibility: public
tags: james/2.0, planejamento, segurança, backup, whatsapp
related: arquitetura-2-0, portabilidade-backup, notificacoes, agenda-tarefas, decisoes-e-pendencias
source_refs:
updated: 2026-12-25
---

> **Status geral:** os itens marcados com **(Decisão fechada — 25/12/2026)** foram aprovados pelo Arthur no `/grill-me` de 25/12/2026. Os demais itens permanecem como **propostas aguardando validação do Arthur**.

## Backup

- **Motor de backup (proposta em aberto — aguardando confirmação):** `restic` segue como candidato principal recomendado (binário único, deduplicação, criptografia no cliente, S3/SFTP/rclone), mas ainda aguarda decisão final do Arthur. *Alternativas consideradas:* `borg` + `borgmatic` (sem S3/Drive nativo), `spatie/laravel-backup` + GPG (sem deduplicação).
- **Destinos (Decisão fechada — 25/12/2026):** **S3 compatível** (com suporte a Object Lock/append-only) + **SFTP/rsync** + **Google Drive**. O Google Drive permanece como destino opcional explicitamente marcado na UI como **conveniência / sem proteção append-only**, com aviso recomendando S3/B2/R2 ou SFTP para proteção contra ransomware. *Alternativa descartada:* remover Google Drive ou tratá-lo como equivalente a destinos imutáveis.
- **Exclusões, retenção e teste de restore (Decisão fechada — 25/12/2026):** ficam fora do backup o **índice do Meilisearch** (reconstruível do banco), a **sessão do WhatsApp** (evita revogação/dupla sessão), caches e modelos Ollama. Retenção padrão **7 diários / 4 semanais / 12 mensais**. Teste automatizado de restauração roda **1× por semana** em diretório temporário isolado com arquivo canário. `APP_KEY` permanece fora do backup em kit de recuperação offline. *Alternativas descartadas:* incluir índice/sessão no backup, testar apenas mensalmente ou rodar apenas verificação parcial sem restore completo.

## Segurança

- **Autenticação e recuperação (Decisão fechada — 25/12/2026):** **Passkey como login principal** com suporte a **múltiplas passkeys cadastradas** (ex.: iPhone + notebook) + **senha de reserva longa gerada pelo sistema** + **trava progressiva de tentativas** + **aviso explícito quando houver login por senha** + recuperação offline via CLI/SSH no próprio servidor (`php artisan james:recover`). *Alternativas descartadas:* passkey-only sem reserva ou senha + TOTP como padrão.
- **Tokens MCP por faixa de risco (Decisão fechada — 25/12/2026):** tokens Sanctum do `/mcp` têm escopo mínimo e **expiração obrigatória por faixa de risco** — leitura até **90 dias**, escrita/propostas até **30 dias**, escopo sensível até **7 dias** — com renovação simplificada pela interface. *Alternativas descartadas:* expiração única para todos os tokens ou tokens sem expiração.
- **Supply chain do instalador bare-metal (Decisão fechada — 25/12/2026):** distribuição por **tarball de release pré-buildado** (`vendor` + assets compilados) com **checksum SHA-256** verificado pelo instalador; build gerado apenas no CI com GitHub Actions pinadas por SHA e cooldown de pacotes. *Alternativa descartada:* `git clone` + `composer install` + `npm run build` diretamente no servidor de produção.

Medidas abaixo seguem como **propostas aguardando validação do Arthur**:

- **Sem E2EE de cliente:** o servidor precisa ler os dados para agregações, alertas, busca interna e contexto controlado da IA. *Alternativa descartada:* E2EE ponta-a-ponta no cliente (inviabilizaria briefing, relatórios e indexação no servidor).
- **Criptografia em repouso (AES-256-GCM desde o dia 1):** usar apenas `encryptString` / casts do Laravel para campos sensíveis. *Alternativa descartada:* `Crypt::encrypt` com serialização PHP (`serialize`) ou adiar criptografia para fase posterior.
- **Envelope por arquivo (`FILE_KEK` + `DEK` por documento):** cada documento privado tem sua chave de dados envolvida pela `FILE_KEK`, facilitando rotação e isolamento. *Alternativa descartada:* chave única global para todo o storage.
- **Sessão em banco revogável, cookie `__Host-`, sem `remember-me`:** permite encerrar sessões individualmente e reduz superfície de cookie. *Alternativa descartada:* sessão stateless em cookie ou `remember-me` de longa duração.
- **Chat sem imagem externa + CSP `img-src` restrita (anti-EchoLeak):** impede exfiltração silenciosa de dados via markdown/imagem gerada em resposta de IA. *Alternativa descartada:* permitir imagens remotas arbitrárias no chat.
- **SSRF com allowlist e validação de IP:** toda busca externa resolve e valida o IP antes da conexão (bloqueando loopback, link-local e faixas privadas). *Alternativa descartada:* blocklist por hostname.
- **Caddy com `admin off`:** fecha a API administrativa local desnecessária em produção. *Alternativa descartada:* deixar admin endpoint ativo.

## Classificação de dados e Meilisearch

**Decisão fechada (25/12/2026):**

- **Nunca entram no índice do Meilisearch (nem em `failed_jobs`, logs, snapshots Livewire ou headers MCP):** segredos, credenciais, CPF, chave Pix e dados de conta — inclusive quando aparecerem no meio de uma conversa ou e-mail (campos sensíveis são sanitizados/removidos antes de indexar).
- **Opt-in por módulo (desligado por padrão):** **conversa, e-mail e saúde** só entram no Meilisearch com opt-in explícito por módulo. No onboarding, o James pergunta se o dono deseja ativar esses três módulos, explicando em uma linha o que cada um expõe.
- **Efeito do opt-in:** busca global (`Ctrl+K`) e busca da IA só enxergam módulos com opt-in ligado. Com opt-in desligado, o módulo continua achável por filtro, data e busca exata dentro da própria tela. Ligar o opt-in indexa retroativamente; desligar apaga imediatamente os documentos daquele módulo do índice; apagar um registro remove também do índice.
- **Isolamento e reconstrução:** o índice roda apenas em `127.0.0.1`, fica **fora do backup externo** e é totalmente reconstruível a partir do banco. A chave do Meilisearch nunca vai para o frontend. Todo retorno de busca entregue à IA passa pela mesma sanitização e checagem de permissão por módulo antes de chegar ao modelo.

*Alternativas descartadas:* proibição rígida permanente (inviabilizando busca/RAG nesses módulos mesmo com consentimento) ou indexação irrestrita por padrão.

## WhatsApp

**Decisões fechadas (25/12/2026):**

- **Driver e isolamento:** manter o número pessoal fora da API oficial e usar **`WuzAPI` (`whatsmeow`, MIT)** em quarentena local apenas em `127.0.0.1`, com **sessão fora do backup**, **webhook assinado** e **versão pinada** com atualização deliberada (nunca automática). O James fala com o sidecar exclusivamente atrás de uma **abstração própria mínima** (`parear`, `enviar`, `receber`, `status`), sem vazar chamadas do WuzAPI pelo domínio — permitindo trocar o driver no futuro (ex.: `whatsapp-rust`) sem alterar o restante da aplicação. *Alternativas descartadas:* API oficial, Evolution (telemetria), WAHA (recursos atrás de paywall) e Baileys (Node.js mais pesado e sensível a quebras).
- **Regras de cobrança automatizada:** envios em lote sempre exigem **revisão e confirmação prévia**, respeitam **janela de horário (09h–20h)**, **espaçamento aleatório (30–90s)**, **texto variado** e **teto diário** (ex.: 10 mensagens). Quando o contato responde, a mensagem entra na caixa de entrada do James/Chat como contexto para revisão humana — o sistema **nunca auto-responde nem dá baixa automaticamente**. WhatsApp **nunca** é canal de notificação ou briefing para o Arthur (apenas tela inicial + Push). *Alternativas descartadas:* auto-resposta da IA sobre valores ou limitar apenas a envio unitário sem lote.

## Push iOS

**Proposta (aguardando validação do Arthur):** adotar **Declarative Web Push**, modelo *pull-first*, com briefing pré-computado. O push funciona apenas como **campainha com TTL curto**, sem carregar dados sensíveis no payload. As chaves **VAPID** entram no backup criptografado.

**Por quê:** minimiza vazamento em provedores de push e garante que o conteúdo exibido venha sempre do servidor autenticado.

**Alternativa descartada:** enviar corpo completo do briefing/alertas dentro do payload do push.

## Calendário

**Proposta (aguardando validação do Arthur):** começar com **feed `.ics` somente leitura**. **CalDAV editável** (`sabre/dav` embutido) só entra se a necessidade real aparecer no uso. Mantém-se exclusividade por calendário.

**Por quê:** cobre 90% da leitura em clientes externos com custo operacional mínimo e sem manter protocolo bidirecional complexo desde o primeiro dia.

**Alternativa descartada:** implementar CalDAV editável completo logo na primeira versão.

## WASM e binários compilados

**Proposta (aguardando validação do Arthur):** PHP continua orquestrando e guardando regras de negócio e bibliotecas. O caminho quente vai para **WASM no cliente** (leitura de QR já usa `zxing-wasm`; candidatos: compressão/redimensionamento de imagem antes do upload, pré-processo de OCR, PDF/gráfico pesado e busca local instantânea) e **binários compilados no servidor** (Meilisearch, Typst, `restic`, sidecar do WhatsApp).

**Por quê:** para um único usuário, CPU do PHP raramente é o gargalo. Usar WASM ou binário nativo apenas onde há ganho real evita complexidade prematura.

**Alternativa descartada:** reescrever regras de negócio em Rust/Go por princípio ou rodar processamento pesado de PDF/imagem dentro do request PHP.
