---
name: sf-apex-test-fixer
description: Diagnostica e corrige classes de teste Apex que falham ou tem baixa cobertura em um Sandbox Salesforce, mantendo boas praticas e assertions validas. Use quando o usuario pedir para corrigir uma classe de teste Apex, aumentar cobertura de uma classe/trigger especifica ou resolver erros como MIXED_DML_OPERATION, UNABLE_TO_LOCK_ROW, NullPointerException e AssertException.
---

# sf-apex-test-fixer

Diagnostica causas raiz de falhas e linhas descobertas em classes Apex e aplica correcoes minimas, isoladas e verificaveis nas classes de teste.

## When to Use

- Para corrigir ou expandir uma classe de teste selecionada na auditoria diaria.
- Quando um teste falhar por `AssertException`, `MIXED_DML_OPERATION`, `UNABLE_TO_LOCK_ROW`, `LimitException` ou `NullPointerException`.
- Quando precisar mapear exatamente quais linhas de uma classe ou trigger ainda nao foram cobertas.

## Steps

1. Verificar o arquivo `AGENTS.md` ou `AGENT.md` do repositorio (se existir) e as Test Data Factories disponiveis antes de escrever qualquer linha de teste. Reutilizar builders/factories existentes em vez de duplicar criacao de registros.

2. Sincronizar localmente a classe de producao e a classe de teste (se estiverem ausentes ou divergentes do Sandbox).
   Executar: `sf project retrieve start --target-org <alias> --metadata ApexClass:<ClasseAlvo> ApexClass:<ClasseTeste>`

3. Inspecionar as linhas descobertas da classe alvo via Tooling API.
   Executar: `sf data query --use-tooling-api --target-org <alias> --query "SELECT ApexClassOrTrigger.Name, NumLinesCovered, NumLinesUncovered, Coverage FROM ApexCodeCoverageAggregate WHERE ApexClassOrTrigger.Name = '<ClasseAlvo>'" --json`

4. Diagnosticar a causa antes de editar:
   - `MIXED_DML_OPERATION`: separar DML de objetos de setup (`User`, `PermissionSetAssignment`, `Group`) e objetos comuns usando `System.runAs(usuario)` ou `@TestSetup` + execucao isolada.
   - `UNABLE_TO_LOCK_ROW`: evitar dependencias de registros compartilhados, usar dados isolados criados no proprio teste e evitar locks em dados de configuracao globais.
   - `NullPointerException` ou erros de picklist/validation rule: verificar campos obrigatorios, RecordTypes e regras de validacao ativas antes de ajustar o setup do teste.
   - Linhas em blocos `catch`, ramos `else` e cenarios de erro: criar metodos de teste especificos que forcem esses caminhos de forma legitima (ex.: mock de `HttpCalloutMock`, excecao de entrada invalida, retorno vazio).

5. Editar apenas a classe de teste (e factories/mocks reutilizaveis quando fizer sentido):
   - Nunca usar `@isTest(SeeAllData=true)`.
   - Usar `Test.startTest()` e `Test.stopTest()` para isolar limites de governador e forcar execucao de assincronos.
   - Usar a classe `Assert` (`Assert.areEqual`, `Assert.isTrue`, `Assert.isFalse`, `Assert.isNotNull`) com mensagens claras validando resultado de negocio, nao apenas execucao sem erro.
   - Respeitar permissoes e sharing (`with sharing` / `inherited sharing` / `WITH USER_MODE`) ao testar cenarios com perfis restritos via `System.runAs`.
   - Cobrir cenario positivo, cenario negativo/excecao e volume (bulk, quando houver trigger ou loop).
   - Nao alterar codigo de producao para facilitar o teste ou esconder bugs. Se encontrar bug real na classe de producao, documentar no relatorio e pedir aprovacao antes de mexer.

6. Fazer deploy apenas dos arquivos de teste alterados no Sandbox e executar o teste com cobertura.
   Executar deploy: `sf project deploy start --target-org <alias> --source-dir force-app/main/default/classes/<ClasseTeste>.cls`
   Executar teste: `sf apex run test --target-org <alias> --class-names <ClasseTeste> --code-coverage --result-format human --wait 15`
   Criterio de sucesso: todos os metodos da classe passam sem erro e a cobertura da classe alvo sobe de forma verificavel (reconsultar `ApexCodeCoverageAggregate` se necessario).

7. Se o erro persistir e a mensagem nao bastar, solicitar ou capturar o debug log da execucao:
   `sf apex list log --target-org <alias> --json` e `sf apex get log --target-org <alias> --log-id <LogId>`.

## Gotchas

- Nunca crie "testes fantasma" apenas chamando metodos sem `Assert` ou adicionando codigo morto na classe de producao para bater meta percentual.
- Se um teste passar isolado mas falhar na suite paralela, sinalizar possivel contencao (`UNABLE_TO_LOCK_ROW`) ou estado compartilhado e sugerir reteste sem paralelismo apenas para confirmar o diagnostico.
- Ao executar multiplas classes em `sf apex run test --class-names`, confira a sintaxe aceita na versao instalada (`sf apex run test --help`) para evitar erros de concatenacao de nomes em scripts PowerShell.