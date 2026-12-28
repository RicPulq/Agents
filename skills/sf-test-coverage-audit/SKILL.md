---
name: sf-test-coverage-audit
description: >-
 Audita a cobertura de testes Apex e falhas em um Sandbox Salesforce via Tooling API e gera um relatorio diario priorizado por linhas descobertas. Use sempre que o usuario pedir revisao diaria de cobertura, diagnostico de testes Apex, ranking de classes sem cobertura ou resumo de falhas na org.
---

# sf-test-coverage-audit

Audita o estado atual da cobertura Apex e dos testes em um Sandbox, priorizando as classes que mais impactam o percentual global da org.

## When to Use

- Inicio da rotina diaria de revisao de classes de teste e cobertura.
- Quando o usuario pedir para descobrir quais classes mais puxam a cobertura geral para baixo.
- Quando precisar listar falhas recentes de `ApexTestResult` ou comparar a evolucao da cobertura entre dois dias.

## Steps

1. Confirmar que o projeto contem `sfdx-project.json` e que a org alvo e um Sandbox (nunca producao).
   Executar `sf org display --target-org alias --json`
   Criterio de sucesso o retorno confirma o alias esperado e a URLinstancia corresponde a um Sandbox (`test.salesforce.com` ou dominio `.sandbox.my.salesforce.com`). Se for producao ou nao houver certeza, interromper e perguntar ao usuario.

2. Coletar a cobertura geral atual da org via Tooling API.
   Executar `sf data query --use-tooling-api --target-org alias --query "SELECT PercentCovered FROM ApexOrgWideCoverage" --json`

3. Coletar as classes e triggers ordenados pelo maior numero de linhas descobertas.
   Executar `sf data query --use-tooling-api --target-org alias --query "SELECT ApexClassOrTriggerId, ApexClassOrTrigger.Name, NumLinesCovered, NumLinesUncovered FROM ApexCodeCoverageAggregate ORDER BY NumLinesUncovered DESC" --json`
   Guardar o resultado completo como referencia inicial. Filtrar `NumLinesUncovered > 0` apenas para o ranking.

4. Coletar falhas recentes de execucao de testes.
   Executar `sf data query --use-tooling-api --target-org alias --query "SELECT ApexClass.Name, MethodName, Outcome, Message, StackTrace, TestTimestamp FROM ApexTestResult WHERE Outcome IN ('Fail', 'CompileFail') ORDER BY TestTimestamp DESC LIMIT 50" --json`

5. Identificar classes de producao ativas fora do `ApexCodeCoverageAggregate` (sem medicao, nao presumir 0%).
   - Consultar `sf data query --use-tooling-api --target-org alias --query "SELECT Name, LengthWithoutComments FROM ApexClass WHERE NamespacePrefix = null AND Status = 'Active' ORDER BY Name" --json`.
   - Cruzar com os arquivos locais em `force-app/main/default/classes` (descartando classes com `@isTest`) para apontar classes sem nenhum registro de cobertura.

6. Calcular a fila de prioridade do dia
   - Explicar o motivo da ordem a cobertura global da Salesforce e ponderada pelo total de linhas executaveis (`soma cobertas  soma total`), nao pela media simples dos percentuais.
   - Prioridade 1 testes falhando (`Fail`  `CompileFail`), pois bloqueiam validacoes e geram lacunas de cobertura.
   - Prioridade 2 classes com maior `NumLinesUncovered` que ja possuem classe de teste associada (retorno mais rapido).
   - Prioridade 3 classes criticas sem cobertura alguma (0%).
   - Selecionar no maximo 3 classes para o lote diario, evitando PRsMRs grandes demais.

7. Comparar com o relatorio anterior em `test-reports` (se existir) e salvar o novo relatorio em `test-reportsYYYY-MM-DD.md` contendo
   - Data, alias do Sandbox e `PercentCovered` atual (com delta em relacao ao ultimo relatorio).
   - Tabela com Top 10 classes por `NumLinesUncovered`.
   - Lista de falhas encontradas com mensagem resumida.
   - Lote recomendado do dia (ate 3 classes) com justificativa.
   - ID da execucao, testes selecionados, resultados atuais e pendencias, separados das falhas historicas.
   - Tabela por alvo com agregado inicial, cobertura do lote, agregado atualizado, diferencas em pontos percentuais e conclusao de cada comparacao.

## Gotchas

- Nao ampliar automaticamente o lote para `RunLocalTests` nem limpar o historico para resolver divergencias.
- Registros antigos de `ApexCodeCoverageAggregate` podem ficar desatualizados apos refatoracoes ou execucoes parciais. Se os numeros parecerem incoerentes, recomendar ao usuario rodar `RunLocalTests` ou limpar o historico de testes no Setup do Sandbox antes de recalcular.
- Nao execute `sf apex run test --test-level RunLocalTests` automaticamente nesta etapa sem necessidade, pois pode demorar dezenas de minutos. Prefira as queries da Tooling API para a auditoria inicial.
- Em PowerShell, use comandos em linha unica ou escape correto de aspas ao passar queries SOQL.
