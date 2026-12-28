---
name: sf-test-review-gate
description: Revisa alteracoes em classes de teste Apex antes de commit ou Pull/Merge Request, checando qualidade de assertions, isolamento de dados, riscos de limites e cobertura real. Use ao final da rotina diaria de testes ou quando o usuario pedir code review de classes de teste Apex.
---

# sf-test-review-gate

Executa um checklist tecnico sobre o `git diff` das classes de teste alteradas para impedir testes frageis, falsos positivos ou regressoes na pipeline CI/CD.

## When to Use

- Ao final de cada ciclo diario de correcao de testes.
- Antes de abrir Merge Request / Pull Request contendo novas ou alteradas classes de teste Apex.
- Quando o usuario pedir revisao de qualidade de testes existentes.

## Steps

1. Listar arquivos alterados no repositorio local.
   Executar: `git status --short` e `git diff --name-only`

2. Revisar cada arquivo `.cls` alterado procurando os seguintes pontos:
   - Ausencia de `@isTest(SeeAllData=true)`.
   - Ausencia de IDs hardcoded (ex.: `'001...'`, `'012...'`) e URLs/credenciais fixas.
   - Presenca de assertions reais (`Assert.areEqual`, `Assert.isTrue`, `Assert.isFalse`, `Assert.isNotNull`, `Assert.fail`) verificando estado ou retorno real.
   - Sem SOQL ou DML dentro de loops no setup de dados; uso adequado de listas/bulk e `@TestSetup` quando varios metodos compartilham base.
   - Uso correto de `Test.startTest()` / `Test.stopTest()` (no maximo um par por metodo de teste).
   - Uso de `HttpCalloutMock` ou stubs para integracoes externas.
   - Ausencia de `catch (Exception e) {}` vazio engolindo erros.
   - Ausencia de `@SuppressWarnings` adicionados sem justificativa objetiva.
   - Verificacao de que nenhuma classe de producao foi alterada sem pedido explicito.

3. Se o repositorio possuir PMD/Salesforce Code Analyzer configurado localmente, executar a verificacao apenas nos arquivos alterados (ou informar claramente se a ferramenta nao estiver instalada na maquina).

4. Validar que os testes alterados passaram no Sandbox sem regressao e registrar os ganhos:
   - Comparar `NumLinesCovered` e `NumLinesUncovered` antes e depois para cada classe alvo.
   - Verificar `PercentCovered` atualizado em `ApexOrgWideCoverage` ao final do lote.
   - Alertar se alguma alteracao impacta o delta da pipeline CI/CD (ex.: testes dependentes de novas factories nao incluidas no diff).

5. Entregar o parecer final em formato curto e acionavel:
   - Status: `APROVADO PARA COMMIT` ou `REQUER AJUSTES`.
   - Tabela com Classe, Cobertura Antes, Cobertura Depois, Status dos Testes e Pendencias.
   - Lista de ajustes bloqueantes (se houver) indicando arquivo e linha.

## Gotchas

- Um teste com 100% de cobertura sem `Assert` significativo deve ser marcado como `REQUER AJUSTES`.
- Nunca faca `git commit` ou `git push` automaticamente sem confirmacao explicita do usuario.