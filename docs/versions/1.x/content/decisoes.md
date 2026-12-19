---
id: decisoes
title: Decisões arquiteturais
description: Registro das decisões técnicas e de produto que orientam a evolução do James.
type: architecture
status: observed
visibility: public
tags: arquitetura, decisões, adr
related: arquitetura, tecnologias, contribuicao
source_refs: https://github.com/james-suite/james/blob/master/README.md, https://github.com/james-suite/james/blob/master/composer.json, https://github.com/james-suite/james/blob/master/package.json
---

Registro de decisões do projeto.

## 001 — Laravel Puro sem Livewire

**Data:** 09 de Junho de 2026

**Contexto:**
Necessidade de manter o código organizado e previsível em um projeto de longo prazo com muitos módulos. Livewire adiciona uma camada de abstração que dificulta o controle fino do comportamento dos componentes.

**Decisão:**
Usar Laravel puro com Blade e Alpine.js para interações leves no frontend.

**Observações:**
Decisão revisável no futuro caso surja necessidade de reatividade mais complexa. Alpine.js cobre a maioria dos casos de UI sem overhead.

## 002 — PostgreSQL em Dev e Prod

**Data:** 09 de Junho de 2026

**Contexto:**
Necessidade de usar extensões específicas do PostgreSQL (unaccent, pg_trgm) para busca textual sem acentuação em módulos com grande volume de texto (contatos, notas, documentos, receitas).

**Decisão:**
Usar PostgreSQL tanto em desenvolvimento quanto em produção via Laravel Sail, eliminando divergências entre ambientes.

**Observações:**
SQLite foi descartado por não suportar as extensões necessárias. As extensões unaccent e pg_trgm são habilitadas via migration inicial.

## 003 — Identidade Visual

**Data:** 09 de Junho de 2026

**Contexto:**
Necessidade de definir uma identidade visual consistente antes de iniciar o desenvolvimento das views, aproveitando a identidade já validada no projeto Aurum.

**Decisão:**
Cor de acento <span style="display:inline-block; width:14px; height:14px; background-color:#DAA520; border-radius:20%; margin-bottom:-1px;"></span> **#DAA520** (dourado), fundo branco, tipografia limpa, sidebar fixa em tela grande e colapsável em tela pequena. Design minimalista sem elementos decorativos desnecessários.

**Observações:**
A mesma cor de acento é usada no Aurum, mantendo consistência visual entre os projetos pessoais. O dourado é usado pontualmente para não sobrecarregar a interface.

## 004 — Pipeline Automatizado de Ícones (Heroicons)

**Data:** 11 de Junho de 2026

**Contexto:**
O componente monolítico `icon.blade.php` com SVGs hardcoded era difícil de manter e limitava a quantidade de ícones disponíveis. Era necessário um pipeline automatizado para disponibilizar todos os 300+ ícones e mantê-los atualizáveis facilmente.

**Decisão:**
Foi decidido adotar a geração automática de ícones SVG a partir do repositório oficial [tailwindlabs/heroicons](https://github.com/tailwindlabs/heroicons) via script Python (`scripts/sync-heroicons.py`). Com isso, todos os ícones ficam disponíveis e atualizáveis com um único comando.

**Uso:**
```blade
{{-- Outline (24px, stroke) --}}
<x-icons.outline.home class="size-6" />

{{-- Solid (24px, fill) --}}
<x-icons.solid.check class="size-6" />

{{-- Mini (20px, fill) --}}
<x-icons.mini.chevron-down class="size-5" />

{{-- Micro (16px, fill) --}}
<x-icons.micro.star class="size-4" />

{{-- Dinâmico (via variável) --}}
<x-dynamic-component :component="'icons.outline.' . $icon" class="size-6" />
```

**Atualização:**
Para atualizar os ícones para a versão mais recente do Heroicons:
```bash
python3 scripts/sync-heroicons.py
```

**Observações:**
- Os ícones gerados ficam em `resources/views/components/icons/` e são versionados no Git.
- Ao atualizar os ícones, basta rodar o script e commitar o resultado.
- O script suporta `--dry-run` e `--verbose` para depuração.

## 005 — Ambiente de Desenvolvimento com Laravel Sail e Docker

**Data:** 11 de Junho de 2026

**Contexto:**
Havia a necessidade de manter o ambiente padronizado, simplificando a inicialização de serviços pesados localmente, sem a necessidade de instalar instâncias separadas (como banco de dados ou servidor de e-mails) na máquina hospedeira.

**Decisão:**
Foi decidido utilizar o [Laravel Sail](https://laravel.com/docs/sail) como ambiente de desenvolvimento Docker principal contendo os serviços essenciais para o projeto, especificamente: PostgreSQL e Mailpit.

**Uso:**
Para subir os containers:
```bash
./vendor/bin/sail up
```
Para acessar os recursos expostos:
- **Aplicação web:** `http://localhost`
- **Mailpit Dashboard:** `http://localhost:8025`

Para executar comandos Artisan, use o prefixo `sail`:
```bash
./vendor/bin/sail artisan migrate
```

## 006 — Adoção da Spatie Media Library com Armazenamento Privado

**Data:** 12 de Junho de 2026

**Contexto:**
Com o desenvolvimento do módulo CRM e o planejamento dos módulos de Finanças, surgiu a necessidade de gerenciar arquivos anexos, como fotos de perfil (avatares) de contatos, recibos e documentos financeiros. Criar colunas de caminho em várias tabelas duplicaria a lógica de *upload* e dificultaria o controle. Precisávamos de uma única forma de anexar arquivos a qualquer modelo do Eloquent.

**Decisão:**
Foi decidido adotar o pacote `spatie/laravel-medialibrary`. Ele associa arquivos a modelos do Eloquent com relacionamentos polimórficos, implementando a interface `HasMedia` e o *trait* `InteractsWithMedia`. Assim, toda a gestão de *media* fica em uma única estrutura de banco de dados.

**Segurança e privacidade:**
Como o James é um "Life OS" para uso pessoal ("Single User"), **é proibido salvar dados pessoais ou anexos de contatos no disco público (`public`)**.

Para manter os arquivos privados:
- O pacote foi configurado globalmente no `.env` (`MEDIA_DISK=private`), forçando o uso do disco privado do servidor.
- Nenhum arquivo fica acessível por URL estática da web.
- Imagens, avatares e documentos são servidos apenas por rotas dedicadas no Laravel, protegidas pelo *middleware* `auth`. Só o usuário logado consegue ver esses recursos.

## 007 — Padronização de Data, Moeda e Locale

**Data:** 13 de Junho de 2026

**Decisão:**
- Locale e moeda configuráveis via `.env` (`APP_LOCALE` e `APP_CURRENCY`)
- Adição dos arquivos nativos de tradução do Laravel para Inglês (`en`) e Português do Brasil (`pt_BR`) para mensagens do sistema e validação
- Criação do Helper `DateHelper` e macros do Carbon (ex: `$date->formatDate()`) para formatação global padronizada de datas
- Uso nativo da classe `Number::currency()` para valores monetários

## 008 — Nomenclatura Contatos vs CRM

**Data:** 13 de Junho de 2026

**Contexto:**
O módulo originalmente chamado "CRM" passava uma ideia corporativa que não combina com um ERP pessoal simples (Life OS). Contatos do dia a dia não entram em um funil de clientes.

**Decisão:**
O módulo foi renomeado de "CRM" para "Contatos". A essência e arquitetura do módulo permanecem as mesmas: servir como a "Single Source of Truth" (SSOT) para pessoas e relacionamentos, usando entidades puramente passivas e sem acesso ao sistema.

## 009 — Editor Visual Markdown

**Data:** 13 de Junho de 2026

**Contexto:**
A necessidade de registrar anotações ricas para os contatos (e futuramente em outros módulos) demandava um editor de texto, porém armazenar HTML diretamente no banco de dados traz riscos de segurança (XSS) e dificulta a portabilidade dos dados entre diferentes plataformas ou exportações.

**Decisão:**
Adoção de Markdown puro no banco de dados para os campos de anotações (ex: campo `notes` em `contacts`). Na interface de usuário, será utilizado um editor visual que exporta em Markdown (como EasyMDE). O Markdown será renderizado em HTML de forma segura apenas no momento da exibição.

## 010 — Busca Textual com PostgreSQL (unaccent + pg_trgm)

**Data:** 13 de Junho de 2026

**Contexto:**
O James possui múltiplos módulos com campos de texto livre (nome, notas, descrições, etc.) que precisam de busca eficiente e sem acentuação.

**Decisão:**
- Extensões `unaccent` e `pg_trgm` habilitadas na migration inicial, para rodar antes de qualquer outra migration
- Trait Searchable criado em app/Traits/Searchable.php com escopo search() que aceita um termo e uma ou mais colunas
- Busca via unaccent() + ILIKE para matching sem acento
- Ordenação por relevância via similarity() do pg_trgm
- Para múltiplas colunas, usa GREATEST() para rankear pelo melhor match
- Índice GIN criado por model nas colunas que serão buscadas

**Observações:**
- O trait é aplicado individualmente por model, apenas onde há busca textual
- Colunas numéricas e de relacionamento não usam o trait
- A busca global do Dashboard agregará resultados de múltiplos models usando o mesmo escopo

## 011 — Prevenção Estrita de Lazy Loading (Spatie Media Library)

**Data:** 20 de Junho de 2026

**Contexto:**
O Laravel possui a proteção `Model::preventLazyLoading(! app()->isProduction())` ativada por padrão no ambiente local para evitar problemas de N+1 queries. No entanto, a biblioteca `spatie/laravel-medialibrary` possui um comportamento padrão que burla essa verificação utilizando carregamento explícito (via `loadMissing`) caso o relacionamento não esteja carregado. Isso esconde potenciais problemas de performance (N+1) durante o desenvolvimento.

**Decisão:**
A configuração `FORCE_MEDIA_LIBRARY_LAZY_LOADING` foi definida explicitamente como `false` nos arquivos de ambiente (`.env` e `.env.example`).
Isso força a biblioteca a usar lazy loading implícito natural, permitindo que o Laravel intercepte e lance a exceção `LazyLoadingViolationException` caso o relacionamento `media` não seja carregado previamente via Eager Loading.

**Observações:**
- Esta configuração faz qualquer lista ou loop com avatares ou documentos avisar sobre o N+1.
- Deve-se sempre usar `->with('media')` nas queries do Eloquent quando iterar sobre múltiplos models com arquivos vinculados.

## 012 — Reorganização e Namespaces de Componentes Blade

**Data:** 20 de Junho de 2026

**Contexto:**
Com o crescimento da aplicação, o diretório `resources/views/components/` começou a ficar poluído. Componentes estruturais (layouts), elementos genéricos de interface (UI), inputs (form) e itens de navegação (nav) estavam todos misturados na raiz, dificultando a manutenção.

**Decisão:**
Os componentes foram fisicamente separados em subdiretórios lógicos (`ui/`, `form/`, `layout/`, `nav/`). 
Para evitar verbosidade no uso (ex: ter que digitar `<x-ui.button>`) e para manter retrocompatibilidade com views já escritas, esses diretórios foram registrados diretamente no `boot()` do `AppServiceProvider` usando o `Blade::anonymousComponentPath()`. Assim, continua sendo possível chamar `<x-button>` de forma limpa, mas o projeto fica organizado nos bastidores.

## 013 — Abstração de Componentes Complexos de Formulário

**Data:** 20 de Junho de 2026

**Contexto:**
As views de criação e edição (ex: de Contatos) estavam se tornando excessivamente grandes e complexas, misturando HTML estrutural com lógicas extensas em Alpine.js para funcionalidades avançadas como crop de avatar, campos dinâmicos e editor Markdown.

**Decisão:**
Foi decidido extrair essas lógicas para componentes Blade altamente reutilizáveis e isolados:
- `form-image-cropper`: Encapsula toda a interface e scripts do Alpine para seleção, preview e recorte (crop) de imagens em formulários.
- `form-markdown-editor`: Isola a integração e inicialização do editor visual (EasyMDE) para campos de texto rico.
- `form-key-value-repeater`: Componente para gerenciamento dinâmico (adicionar/remover/editar) de pares de chave e valor (ex: múltiplos e-mails e telefones salvos em JSON).

Essa abstração encurtou bastante as views (centenas de linhas a menos na criação de contatos), facilitou a leitura e deixou os componentes prontos para reuso nos próximos módulos.

## 014 — Biblioteca Gráfica (Apache ECharts)

**Data:** 22 de Junho de 2026

**Contexto:**
Para a visualização de dados financeiros (Evolução Patrimonial, Fluxo de Caixa, Despesas por Categoria), precisávamos de uma biblioteca capaz de renderizar gráficos complexos, como o Diagrama de Sankey (cashflow) com alta qualidade visual, mantendo a performance com milhares de dados e sem depender de frameworks JavaScript pesados (como React).

**Decisão:**
Adoção do **Apache ECharts** como biblioteca padrão para visualização de dados no James.

**Observações:**
O ECharts tem suporte nativo ao Diagrama de Sankey (necessário para o fluxo de caixa), renderiza rápido em Canvas e SVG e se integra via JavaScript Vanilla, o que combina com a stack Laravel + Alpine.js. Ele vai renderizar todos os gráficos analíticos do painel de finanças.

## 015 — Separação de Contexto de Dados em Relatórios (Drill-down)

**Data:** 06 de Julho de 2026

**Contexto:**
Na implementação do recurso de filtro de tags (Drill-down) na tela de Relatórios Financeiros, precisávamos que a tabela de "Transações do Período" exibisse individualmente as compras de cartão de crédito (para poder filtrá-las por tag), enquanto os gráficos da mesma página (como o Sankey e a Evolução de Saldo) precisavam visualizar a fatura fechada como uma única despesa agregada, evitando distorções de fluxo de caixa.

**Decisão:**
Optamos por manter uma separação clara entre as coleções de dados: uma exclusamente agregada usada pelos gráficos (`flattenTransactionsForTags` agrupando a fatura) e outra exclusiva consumida pela tabela (`tableTransactions`), que descompacta iterativamente a fatura preservando a estrutura dos models subjacentes. Essa divisão permite granularidade avançada na UI (como exibir as faturas descompactadas em linhas) sem ferir a integridade agregada do fluxo financeiro visual.

## 016 — Regime de Competência para Compras no Cartão

**Data:** 06 de Julho de 2026

**Contexto:**
Na tela principal (Dashboard), no gráfico "Top Despesas (30 Dias)", as compras feitas em cartão de crédito não estavam sendo registradas caso a fatura ainda estivesse aberta ou pendente, já que a busca padronizava olhar apenas para despesas efetivadas (`is_posted = true`).

**Decisão:**
Adotamos o **Regime de Competência** para exibir gastos nos dashboards de análise. A consulta passou a incluir despesas efetivadas ou qualquer compra em cartão de crédito (`financial_credit_card_invoice_id IS NOT NULL`). Com isso, compras no crédito entram nos gastos na data em que foram feitas, sem esperar o pagamento da fatura.

## 017 — Escopo da Interface Mobile

**Data:** 13 de Julho de 2026

**Contexto:**
O sistema tem dashboards, relatórios e gráficos difíceis de operar em telas pequenas. No celular, o uso mais comum é cadastrar, editar ou consultar algo rápido.

**Decisão:**
A versão mobile do sistema (telas pequenas) terá o escopo reduzido para priorizar o **cadastro/edição de dados** e **visualizações simples**. A interface deve se adequar a esse cenário, ocultando proativamente painéis complexos, relatórios densos ou tabelas muito largas que prejudiquem a usabilidade no celular. A prioridade no mobile é a agilidade na entrada de dados e a leitura rápida de informações essenciais.

## 018 — Comportamento de Botões de Voltar/Cancelar

**Data:** 13 de Julho de 2026

**Contexto:**
Com o sistema crescendo, é comum acessar uma mesma tela de detalhes ou formulário a partir de diferentes origens (ex: acessar os detalhes de uma transação a partir do Dashboard, do Fluxo de Caixa ou da tela do Contato). Fixar uma rota estática de "voltar" nos botões causava perda de contexto na navegação.

**Decisão:**
Os botões de "Voltar" e "Cancelar" devem ter um comportamento relativo à tela anterior, levando o usuário de volta de onde ele veio (preservando o fluxo natural da navegação). No entanto, é obrigatório implementar uma lógica de segurança (fallback) para evitar que o usuário fique "preso" na mesma tela caso o referer (página anterior) seja a própria página atual (o que pode ocorrer após validações de formulário, reloads ou acesso direto via URL). Nesses casos, o botão deve redirecionar para a rota base/index do módulo correspondente.

## 019 — Padronização Estrita de Interface e Componentização

**Data:** 13 de Julho de 2026

**Contexto:**
Com o crescimento e a adição de novos módulos, notou-se uma divergência visual e estrutural em formulários, disposição de botões de ação e, principalmente, nos modais de confirmação (como exclusão e restauração de registros). Isso prejudica a experiência do usuário, que precisa reaprender os padrões a cada nova tela, e aumenta a dificuldade de manutenção.

**Decisão:**
Estabelecemos um padrão único de layout. Modais destrutivos (excluir/restaurar) usam textos e estrutura iguais em componentes centralizados. A posição dos botões de ação (Salvar, Cancelar, Voltar) e o layout de formulários seguem o mesmo formato no sistema inteiro, extraindo componentes Blade (`x-ui.*`, `x-form.*`, etc.) e partials para evitar HTML duplicado.

## 020 — Skill de Convenções do Projeto (/project-conventions)

**Data:** 14 de Julho de 2026

**Contexto:**
Para manter o rigor e a padronização no desenvolvimento do projeto, precisávamos de uma forma automatizada e centralizada de garantir que as decisões de arquitetura, estilos (Tailwind) e componentes (Blade/Alpine) fossem sempre respeitadas pelas inteligências artificiais e desenvolvedores atuando no código.

**Decisão:**
Foi criada a skill `.agents/skills/project-conventions/SKILL.md`, que concentra essas regras e deve ser lida (via `/project-conventions` ou gatilhos de contexto) antes e durante a criação ou refatoração de views. Ela proíbe valores arbitrários no Tailwind, define a ordem de atributos do AlpineJS e indica quais componentes Blade usar, sem depender só da memória de contexto.

## 021 — Módulo de Auditoria com Spatie Activitylog

**Data:** 18 de Julho de 2026

**Contexto:**
Em um ERP pessoal que reúne finanças, contatos e dívidas, precisamos ver o histórico de mudanças: o que mudou, quando mudou e se a alteração veio de erro manual ou rotina automática.

**Decisão:**
Adoção da biblioteca `spatie/laravel-activitylog` (v5+) em todas as Models de negócio principais. O sistema registra os eventos de ciclo de vida (`created`, `updated`, `deleted`, `restored`, `forceDeleted`) salvando o diff exato (`old` vs `attributes`). A interface em `/audit` traduz atributos, formata valores e separa ações do usuário autenticado de rotinas automáticas ("Sistema / Rotina Automática", `causer_id = null`).

## 022 — Sistema de Notificações Multi-canal e Bot do Telegram

**Data:** 16 de Agosto de 2026

**Contexto:**
Eventos como fechamento de faturas, lembretes de despesas recorrentes e liquidações de acertos precisam avisar o usuário sem que ele cheque o sistema todo dia. Notificações salvas só no banco não chegam quando ele está longe do computador.

**Decisão:**
Criação de um pipeline unificado de notificações centrado na classe `GeneralNotification` e no enum `NotificationLevel` (`Info`, `Success`, `Warning`, `Danger`). O sistema sempre grava a notificação internamente (alimentando `/notifications` e o contador na sidebar) e, se configurado, envia também pelo **Telegram** (`notification-channels/telegram`) e por **E-mail**. Há tratamento para evitar erro com links locais (`localhost`) e falhar de forma segura (*fail-gracefully*) quando faltam chaves de API.

## 023 — Padronização de Status com Enums Nativos do PHP (`TransactionStatus` e `InvoiceStatus`)

**Data:** 14 de Agosto de 2026

**Contexto:**
O controle de efetivação de transações financeiras usava uma flag booleana (`is_posted`), o que impedia estados intermediários (como rascunhos de conciliação ou lançamentos parciais). O status das faturas de cartão também dependia de checagens manuais de datas e valores espalhadas pelo código.

**Decisão:**
Adoção de Enums tipados do PHP (`App\Enums\TransactionStatus` com `Draft`, `Pending`, `Posted` e `App\Enums\InvoiceStatus` com `Paid`, `PartiallyPaid`, `Open`, `Overdue`, `Closed`). A coluna `is_posted` foi substituída por `status` em `financial_transactions`. Os enums trazem métodos de UI (`label()` e `color()`), centralizam regras visuais e dão *type-safety* às queries e serviços.

## 024 — Centralização da Fatura Corrente no Modelo de Cartão de Crédito

**Data:** 14 de Agosto de 2026

**Contexto:**
O cálculo de qual fatura deveria ser exibida no painel de cartões ou vinculada a uma nova compra exigia consultas redundantes e lógica dispersa entre controllers e services, gerando inconsistências quando faturas possuíam datas de fechamento personalizadas ou ajustadas por feriados.

**Decisão:**
Centralização da lógica de resolução de fatura no método `setCurrentInvoice()` do modelo `FinancialCreditCard`. O modelo agora orquestra o cálculo do saldo aberto, quantidade de transações e status da fatura de forma atômica e performática, permitindo que a view e os serviços consumam o estado consolidado diretamente da entidade.

## 025 — Automação de Atualizações e Deploy Zero-Touch (`app:update`)

**Data:** 14 de Julho de 2026 (Atualizado em 16 de Agosto de 2026)

**Contexto:**
Atualizar o sistema em produção envolvia múltiplos comandos manuais sequenciais (modo de manutenção, git pull, composer install, npm build, migrações, clear/cache, restart de processos). O esquecimento de qualquer etapa poderia deixar o sistema em estado inconsistente ou travar workers em execução.

**Decisão:**
Criação do comando Artisan `php artisan app:update`. Ele automatiza toda a esteira de atualização com animações de progresso (`spin`), detecção de alterações no Git, compilação de assets, migrações com `--force`, geração de caches e reinicialização automática do **Supervisor** sem solicitação de senha via concessão restrita no `sudoers`.

