---
id: cartoes
title: Cartões de crédito
description: Cartões, limites, faturas, dias úteis e pagamentos no módulo financeiro.
type: feature
status: observed
visibility: public
tags: finanças, cartões, faturas
related: financas, contas-financeiras, transacoes, automacoes
source_refs: https://github.com/james-suite/james/blob/master/app/Models/FinancialCreditCard.php, https://github.com/james-suite/james/blob/master/app/Models/FinancialCreditCardInvoice.php, https://github.com/james-suite/james/blob/master/routes/financial.php
---

## Visão Geral

O módulo de **Cartões de Crédito** gerencia limites, datas de vencimento/fechamento e o ciclo de vida das faturas (invoices). Um cartão está sempre vinculado a uma [Conta Financeira](doc:contas-financeiras) de onde o dinheiro sairá quando a fatura for paga. O módulo possui inteligência de dias úteis para mover automaticamente datas que caiam em finais de semana ou feriados nacionais.

## Tabelas

### `financial_credit_cards`

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `id` | bigint | Chave primária. |
| `financial_account_id` | foreignId | Conta corrente vinculada para débito do pagamento. |
| `name` | string | Nome do cartão (Ex: Nubank Platinum). |
| `credit_limit` | decimal | Limite de crédito disponível. |
| `closing_day` | integer | Dia padrão de fechamento da fatura (Ex: 7). |
| `due_day` | integer | Dia padrão de vencimento da fatura (Ex: 2). |
| `archived_at` | timestamp | Data de arquivamento do cartão (oculto de seletores de novas compras, preservando faturas e histórico). |
| `deleted_at` | timestamp | Soft deletes (Lixeira). |

### `financial_credit_card_invoices`

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `id` | bigint | Chave primária. |
| `financial_credit_card_id` | foreignId | Vínculo com o cartão originador. |
| `reference_month` | date | Mês/Ano base da fatura (dia é sempre 01). |
| `closing_date` | date | Data *ajustada* real de fechamento (respeita personalizações e feriados). |
| `due_date` | date | Data *ajustada* real de vencimento (respeita dias úteis). |
| `amount_paid` | decimal | Valor já pago nesta fatura. |
| `paid_at` | date | Data em que a fatura foi totalmente quitada. |
| `interest_transaction_id`| foreignId | Vínculo com a despesa de juros, caso haja pagamento em atraso. |

## Diagrama Relacional (ER)

{{diagram:cards-model}}

## Regras de Negócio e Comportamento

### Ciclo de Vida e Status da Fatura (`InvoiceStatus`)

O estado da fatura é computado dinamicamente através do Enum `App\Enums\InvoiceStatus`:

| Status | Case | Cor | Descrição |
| --- | --- | --- | --- |
| **Paga** | `InvoiceStatus::Paid` | Verde | Fatura totalmente quitada (`amount_paid >= total`). |
| **Parcialmente Paga** | `InvoiceStatus::PartiallyPaid` | Amarelo | Houve pagamento parcial antes do fechamento/vencimento. |
| **Aberta** | `InvoiceStatus::Open` | Azul | Fatura corrente ainda recebendo novas compras (antes do fechamento). |
| **Fechada** | `InvoiceStatus::Closed` | Neutro / Cinza | Fatura fechada aguardando pagamento (após o fechamento e antes do vencimento). |
| **Atrasada** | `InvoiceStatus::Overdue` | Vermelho | Fatura fechada com vencimento ultrapassado e saldo em aberto. |

### Centralização da Fatura Corrente (`setCurrentInvoice`)

O modelo `FinancialCreditCard` centraliza a lógica de resolução da fatura ativa no método `setCurrentInvoice()`. Essa abstração calcula dinamicamente o total da fatura aberta, a quantidade de lançamentos e o status de liquidez sem onerar o banco de dados com queries redundantes em loops de listagem.

### Lógica de Feriados e Dias Úteis

O sistema integra com a `BrasilAPI` (via `BusinessDayHelper`) para buscar os feriados nacionais anuais, mantendo-os em cache:
- O **Fechamento** é antecipado para o *dia útil anterior* caso caia em feriado/final de semana.
- O **Vencimento** é postergado para o *próximo dia útil* caso caia em feriado/final de semana.
- **Fechamento Personalizado:** O sistema respeita fechamentos com data customizada (`closing_date`) definida pelo usuário ou ajustada no banco ao vincular novas transações.

### Rolagem e Vinculação de Compras

Ao lançar uma nova compra, o método `FinancialCreditCardInvoice::resolveForDate` compara a data da transação com a data real (ajustada) de fechamento daquele mês. Se a transação for feita no dia ou antes do fechamento, entra na fatura atual. Se for posterior, rola automaticamente para a fatura do mês subsequente.

### Automação (Cron)

O comando `php artisan finance:rollover-invoices` executa diariamente à meia-noite via Laravel Scheduler. Ele percorre todos os cartões ativos e garante que a fatura do mês de referência exista no banco de dados.

### Pagamento da Fatura

Quando o pagamento total é confirmado:
1. Uma despesa é gerada na Conta Bancária vinculada ao cartão.
2. Caso informado valor de **Juros**, uma transação extra de juros é gerada aplicando a tag protegida `Juros`.
3. Todas as transações atreladas à fatura têm seu status alterado para `TransactionStatus::Posted` (`posted`), consolidando o fluxo financeiro.

### Exportação da Fatura em PDF

Cada fatura pode ser exportada em um demonstrativo PDF formatado e pronto para compartilhamento através da rota `GET /financial/cards/{card}/invoices/{invoice}/export` (botão **Exportar PDF** na tela da fatura), gerado via `barryvdh/laravel-dompdf` em papel A4 retrato com o padrão de nome `fatura-{slug-do-cartao}-{YYYY-MM}.pdf`.

O documento segue um layout claro e minimalista, incluindo:
- Cabeçalho limpo com o logo do James, data/hora de geração, competência da fatura, nome do cartão, datas de fechamento/vencimento e situação (`InvoiceStatus`).
- Resumo financeiro em linha (total da fatura ou saldo a favor, valor pago, restante a pagar e quantidade de lançamentos) e observações da fatura quando preenchidas.
- Listagem cronológica dos lançamentos efetivos (excluindo rascunhos) com data, descrição, indicador de parcela (`atual/total`) e valores destacados por cor (despesas e créditos/estornos).
- Resumo de totais no rodapé da listagem e paginação fixa.

### Arquivamento e Exclusão (Soft Deletes)

Cartões encerrados podem ser arquivados (`PATCH /financial/cards/{card}/archive`) e reativados (`PATCH /financial/cards/{card}/unarchive`). Antes de arquivar, um modal exibe avisos caso existam faturas em aberto ou recorrências vinculadas. Cartões arquivados saem da listagem ativa e dos seletores de novas compras, mas continuam acessíveis pelo filtro de arquivados preservando faturas e histórico.

Cartões não podem ser excluídos permanentemente (`forceDelete`) se possuírem faturas ou transações ativas, garantindo a rastreabilidade contábil.
