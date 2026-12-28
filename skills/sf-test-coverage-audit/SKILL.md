---
name: sf-test-coverage-audit
description: >-
 Audita cobertura e falhas Apex em Sandbox Salesforce, executa os testes selecionados e compara a cobertura medida com a consulta inicial da Tooling API. Use para revisao diaria, diagnostico de testes Apex, ranking de classes sem cobertura ou resumo de falhas na org.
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

7. Executar obrigatoriamente todas as classes de teste selecionadas no mesmo Sandbox antes de concluir a auditoria, mesmo quando os dados iniciais parecerem coerentes.
   - Incluir os testes selecionados por falha e mapear cada alvo do lote aos testes associados via `ApexCodeCoverage` (`ApexClassOrTriggerId`, `ApexTestClass.Name`) ou pelo codigo local. Preservar a selecao explicita do usuario e remover duplicatas. Marcar alvos sem teste identificado como pendentes. Nunca iniciar uma execucao com lista vazia.
   - Substituir os exemplos pelos nomes reais, repetindo `--class-names` uma vez por classe de teste. Executar `sf apex run test --target-org alias --class-names TesteA --class-names TesteB --code-coverage --detailed-coverage --wait 10 --json`.
   - Se a execucao continuar em andamento, acompanhar o mesmo ID com `sf apex get test --target-org alias --test-run-id ID --code-coverage --detailed-coverage --json` ate terminar. Conferir se todas as classes selecionadas aparecem nos resultados e registrar falhas, inclusive quando a CLI retornar erro.

8. Comparar a cobertura por classe ou trigger.
   - Para cada alvo, calcular `100 * cobertas / (cobertas + descobertas)` antes e depois, repetindo a consulta da etapa 3 apos a execucao. Comparar contagens e diferenca em pontos percentuais antes de arredondar.
   - Comparar tambem a referencia inicial com a cobertura exclusiva do lote. Usar os detalhes dos metodos desta execucao, contando cada linha coberta uma unica vez por alvo. Outros testes podem contribuir para o agregado. Nao atribuir o agregado da org nem `testRunCoverage` a um alvo individual.
   - Indicar se os valores coincidem ou divergem e destacar mudancas no total de linhas executaveis. Se faltar referencia, detalhe por alvo ou denominador valido, marcar a respectiva comparacao como inconclusiva. Se houver falha, teste omitido ou execucao incompleta, sinalizar os resultados afetados como parciais e nao confirmar a cobertura.

9. Comparar com o relatorio anterior em `test-reports` (se existir) e salvar o novo relatorio em `test-reports/YYYY-MM-DD.md` contendo
   - Data, alias do Sandbox e `PercentCovered` atual (com delta em relacao ao ultimo relatorio).
   - Tabela com Top 10 classes por `NumLinesUncovered`.
   - Lista de falhas encontradas com mensagem resumida.
   - Lote recomendado do dia (ate 3 classes) com justificativa.
   - ID da execucao, testes selecionados, resultados atuais e pendencias, separados das falhas historicas.
   - Tabela por alvo com agregado inicial, cobertura do lote, agregado atualizado, diferencas em pontos percentuais e conclusao de cada comparacao.

## Gotchas

- Nao ampliar automaticamente o lote para `RunLocalTests` nem limpar o historico para resolver divergencias.
- Em PowerShell, use comandos em linha unica ou escape correto de aspas ao passar queries SOQL.
