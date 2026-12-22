---
id: casa
title: Casa
description: Tela própria sobre Patrimônio para múltiplos imóveis, cômodos em árvore, notas datadas e tarefas.
type: domain-plan
status: proposed
visibility: public
tags: james/2.0, planejamento, domínio
related: planejamento-2-0, patrimonio, garantias-emprestei, agenda-tarefas, documentos-arquivos, migration-16-tasks, migration-18-assets, migration-28-asset-extensions, modulos-e-integracoes
source_refs:
updated: 2026-12-21
---

## Contrato

Por adendo de 21/12/2026, Casa é uma **tela própria sobre [Patrimônio](doc:patrimonio)**, sem duplicar modelo. O foco é navegar pelo dia a dia dos imóveis sem separar bens e histórico em um módulo isolado.

- **Múltiplas propriedades:** lista todos os imóveis cadastrados como bens em Patrimônio (suporta mais de uma casa).
- **Cômodos em árvore:** navega pelos espaços internos via `parent_id` (ex.: Casa > Escritório > Gaveta 2), compartilhando a hierarquia de localização física de [Garantias e "emprestei"](doc:garantias-emprestei).
- **Notas datadas:** registra acontecimentos, ajustes e observações ligadas ao imóvel ou ao cômodo pela mesma primitiva polimórfica usada no diário de [Veículos](doc:veiculos).
- **Tarefas por cômodo ou imóvel:** lista e cria pendências ligadas ao registro do imóvel ou do cômodo em [Agenda e tarefas](doc:agenda-tarefas), incluindo recorrência pós-execução quando fizer sentido.

## Banco de dados

Nenhuma tabela própria do módulo Casa. A tela lê e grava sobre `assets` ([Migration 18](doc:migration-18-assets)), `asset_locations` ([Migration 28](doc:migration-28-asset-extensions)), `tasks` ([Migration 16](doc:migration-16-tasks)) e a primitiva polimórfica de notas datadas.

## Regras e limites

- Custo de compra, manutenção ou reforma continua registrado na transação de origem em [Finanças](doc:financas); a nota ou tarefa do cômodo só aponta para o registro.
- Concluir uma tarefa de casa não cria despesa nem declara manutenção executada fora do que foi registrado.
- Comprovantes, plantas, contratos e apólices ficam em [Documentos e arquivos](doc:documentos-arquivos), ligados ao imóvel ou ao bem.
- Um imóvel arquivado sai dos seletores ativos e mantém seu histórico, notas e vínculos.
