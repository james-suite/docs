---
id: tags-financeiras
title: Tags financeiras
description: Classificação flexível de transações e itens financeiros.
type: feature
status: observed
visibility: public
tags: finanças, tags, classificação
related: financas, transacoes, relatorios
source_refs: https://github.com/james-suite/james/blob/master/app/Models/FinancialTag.php, https://github.com/james-suite/james/blob/master/routes/financial.php
---

## Visão Geral

As **Tags Financeiras** substituem o conceito de "Categorias". Elas deixam classificar transações ou itens sob várias perspectivas, sem precisar de árvores de "Categoria > Subcategoria".

## Tabela: `financial_tags`

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `id` | bigint | Chave primária. |
| `name` | string | Nome identificador único da tag. |
| `icon` | string | Nome do componente de ícone (ex: `heroicon-o-shopping-cart`, `tabler-basket`, `phosphor-coffee`). |
| `color_hex` | string | Código de cor hexadecimal associado à tag (ex: `#10b981`). |
| `is_protected` | boolean | Flag que impede edição ou exclusão das tags obrigatórias do sistema. |
| `created_at` | timestamp | Data de criação. |
| `updated_at` | timestamp | Data da última atualização. |

## Tabela Auxiliar: `financial_taggables` (Polimórfica)

A relação é polimórfica na tabela `financial_taggables`:
- Diretamente em uma **Transação Completa** (`financial_transactions`).
- Apenas em um **Item da Transação** (`financial_transaction_items`), ideal para separar impostos, juros e produtos de uma única Nota Fiscal.
- Possui a coluna booleana `is_primary` para definir qual tag resume a transação nos gráficos de Sankey e Fluxo de Caixa.

## Diagrama Relacional (ER)

{{diagram:tags-model}}

## Regras de Negócio e Comportamento

- **Exclusão Definitiva (Hard Deletes):** Tags não possuem Lixeira (soft deletes). A exclusão é estritamente bloqueada caso a tag já esteja associada a alguma transação ou item. Se ela estiver livre, é deletada definitivamente.
- **Tags de Sistema Protegidas:** As tags estruturais (ex: *Transferência*, *Reembolso*, *Juros*, *Saldo Inicial*, *Pagamento Parcial*) são semeadas pelo sistema com `is_protected = true`. O usuário não pode deletá-las nem renomeá-las.
- **Ícones (Blade Icons):** O sistema aceita ícones de Heroicons (`heroicon-o-*`), Tabler Icons (`tabler-*`) e Phosphor Icons (`phosphor-*`), validados pela regra `ValidIcon`.
- **Seeder Flexível:** Ao configurar o ambiente inicial, tags comuns (como *Alimentação*, *Mercado*, *Transporte*, *Moradia*) são criadas desprotegidas via `FinancialTagSeeder`, permitindo personalização livre.
- **Seleção Avançada e Criação Inline:** A tela dedicada de tags tem seletor visual de cores e busca rápida de ícones via Ajax. O componente `tags-selector` também deixa **criar novas tags dentro do modal** (via `POST /financial/tags` em JSON), escolhendo nome e cor sem abrir nova aba. A tag criada já entra selecionada e aparece nos outros seletores abertos na página.
