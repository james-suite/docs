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
updated: 2026-12-24
---

> **Status geral:** todos os itens abaixo são **propostas aguardando validação do Arthur**. Nenhuma escolha desta página deve ser tratada como decisão fechada até aprovação explícita.

## Backup

**Proposta (aguardando validação do Arthur):** usar `restic` como motor de backup, com criptografia no cliente antes de sair do servidor. Destinos: **S3 compatível + SFTP/rsync + Google Drive** (Google Drive registrado explicitamente como destino fraco/conveniência, sem garantia de *append-only*). `APP_KEY` fica fora do backup e protegida em kit de recuperação offline; a restauração é testada em *gates* com arquivo canário; o repositório remoto usa modo *append-only* com `prune` rodando fora de produção. A sessão do WhatsApp fica fora do backup.

**Por quê:** `restic` deduplica, criptografa e valida integridade sem depender de serviço proprietário. Separar `APP_KEY` e rodar `prune` fora de produção evita que um comprometimento do servidor apague ou exponha histórico completo.

**Alternativas descartadas:** `tar`/SQL dump cru sem criptografia prévia; confiar apenas no Google Drive; incluir sessão do WhatsApp no backup (risco de revogação/dupla sessão).

## Segurança

Todas as medidas abaixo são **propostas aguardando validação do Arthur**:

- **Sem E2EE de cliente:** o servidor precisa ler os dados para agregações, alertas, busca interna e contexto controlado da IA. *Alternativa descartada:* E2EE ponta-a-ponta no cliente (inviabilizaria briefing, relatórios e indexação no servidor).
- **Criptografia em repouso (AES-256-GCM desde o dia 1):** usar apenas `encryptString` / casts do Laravel para campos sensíveis. *Alternativa descartada:* `Crypt::encrypt` com serialização PHP (`serialize`) ou adiar criptografia para fase posterior.
- **Envelope por arquivo (`FILE_KEK` + `DEK` por documento):** cada documento privado tem sua chave de dados envolvida pela `FILE_KEK`, facilitando rotação e isolamento. *Alternativa descartada:* chave única global para todo o storage.
- **Passkey como login principal + senha de reserva:** equilíbrio entre segurança resistente a phishing e recuperação sem depender só de um autenticador. *Alternativa descartada:* **passkey-only** (registrada como opção futura caso o usuário prefira eliminar senha).
- **Sessão em banco revogável, cookie `__Host-`, sem `remember-me`:** permite encerrar sessões individualmente e reduz superfície de cookie. *Alternativa descartada:* sessão stateless em cookie ou `remember-me` de longa duração.
- **MCP com Sanctum por escopo e expiração explícita:** tokens nomeados, escopo mínimo e validade obrigatória. *Alternativa descartada:* token global sem expiração.
- **Chat sem imagem externa + CSP `img-src` restrita (anti-EchoLeak):** impede exfiltração silenciosa de dados via markdown/imagem gerada em resposta de IA. *Alternativa descartada:* permitir imagens remotas arbitrárias no chat.
- **SSRF com allowlist e validação de IP:** toda busca externa resolve e valida o IP antes da conexão (bloqueando loopback, link-local e faixas privadas). *Alternativa descartada:* blocklist por hostname.
- **Caddy com `admin off`:** fecha a API administrativa local desnecessária em produção. *Alternativa descartada:* deixar admin endpoint ativo.
- **Supply chain com cooldown e Actions pinadas por SHA:** reduz risco de pacote comprometido recém-publicado e tags móveis no CI. *Alternativa descartada:* Actions por tag (`@v4`) e atualização automática imediata.

## Classificação de dados

**Proposta (aguardando validação do Arthur):** credenciais e conteúdos crus de **conversa, e-mail e saúde** nunca entram em Meilisearch, `failed_jobs`, log, snapshot de Livewire ou header de MCP. O índice de busca é tratado como **derivado reconstruível** e fica fora do backup externo.

**Por quê:** reduz o raio de explosão de logs, dumps de fila e índices externos. Se o índice vazar ou corromper, pode ser reconstruído a partir do banco protegido.

**Alternativa descartada:** indexar texto integral de conversas, e-mails ou prontuários junto aos demais dados e incluir índices no backup externo.

## WhatsApp

**Proposta (aguardando validação do Arthur):** manter o número pessoal fora da API oficial (incompatível com o caso de uso) e usar um sidecar baseado em **whatsmeow** (**WAHA GOWS** ou **WuzAPI** — escolha de empacotamento; risco de ban equivalente). Cobranças automatizadas saem com **texto variado, revisão em lote e espaçamento** entre envios. WhatsApp **nunca** é canal de notificação para o Arthur (o briefing e alertas usam tela inicial + Push).

**Por quê:** o risco de banimento exige cautela no volume e revisão humana antes do envio em lote. Como canal pessoal de alerta do próprio sistema, Push é mais confiável e barato.

**Alternativas descartadas:** API oficial do WhatsApp (incompatível com número pessoal) e **Evolution** (fora por telemetria obrigatória).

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
