# Apex PMD no VS Code

O [PMD](https://pmd.github.io/) é uma ferramenta de análise estática de código. Com a extensão Apex PMD, ele avalia suas classes e triggers dentro do Visual Studio Code e mostra os problemas antes do _commit_.

Este guia vai da instalação até um conjunto de regras (_ruleset_) compartilhado com o time. Para entender o papel dessa prática no ciclo de desenvolvimento, veja [Análise estática de código](../padroes-e-boas-praticas/analise-estatica-de-codigo.md).

## Pré-requisitos

* [Visual Studio Code](https://code.visualstudio.com/);
* Java (JRE ou JDK) 8 ou superior, disponível no `PATH`; e
* Projeto Salesforce (SFDX) aberto no VS Code.

Para conferir o Java, execute no terminal:

```bash
java -version
```

Não é necessário instalar o PMD separadamente, ele já vem com a extensão.

## 1. Instale a extensão

No VS Code, abra a aba de extensões, busque por "Apex PMD" e instale a [extensão de Charles Jonas](https://marketplace.visualstudio.com/items?itemName=chuckjonas.apex-pmd). Se preferir, use o terminal:

```bash
code --install-extension chuckjonas.apex-pmd
```

## 2. Execute a primeira análise

Por padrão, a análise roda sempre que um arquivo é salvo. Para executar manualmente, abra a paleta de comandos (`Ctrl+Shift+P`, ou `Cmd+Shift+P` no macOS) e escolha:

| Comando | O que faz |
| --- | --- |
| `Apex Static Analysis: On File` | Analisa o arquivo aberto |
| `Apex Static Analysis: On Workspace` | Analisa o projeto inteiro |
| `Apex Static Analysis: Clear Problems` | Limpa os apontamentos |

Os resultados aparecem sublinhados no código e na aba **Problems** (Problemas).

## 3. Entenda e corrija os apontamentos

Considere esta classe:

```apex
public with sharing class CasoService {
    public static void atribuirFila(List<Id> ids) {
        for (Id casoId : ids) {
            Case caso = [SELECT Id, OwnerId FROM Case WHERE Id = :casoId LIMIT 1];
            caso.OwnerId = '00G5g000004XyZQEA0';
            update caso;
        }
        System.debug('Fila atribuída');
    }
}
```

Com o _ruleset_ do próximo passo, o PMD aponta:

| Linha | Regra | Problema |
| :-: | --- | --- |
| 4 | `OperationWithLimitsInLoop` | SOQL dentro de loop |
| 5 | `AvoidHardcodingId` | ID fixo, que muda entre os ambientes |
| 6 | `OperationWithLimitsInLoop` | DML dentro de loop |
| 8 | `AvoidDebugStatements` | `System.debug` esquecido, que afeta a performance |

A versão corrigida não gera nenhum apontamento:

```apex
public with sharing class CasoService {
    public static void atribuirFila(List<Id> ids) {
        Id filaId = [SELECT Id FROM Group WHERE Type = 'Queue' AND DeveloperName = 'Atendimento' LIMIT 1].Id;

        List<Case> casos = [SELECT Id, OwnerId FROM Case WHERE Id IN :ids];
        for (Case caso : casos) {
            caso.OwnerId = filaId;
        }
        update casos;
    }
}
```

## 4. Crie o ruleset do time

A extensão traz um conjunto padrão de regras. Para que todos sigam os mesmos critérios, crie um arquivo `ruleset.xml` na raiz do projeto:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ruleset name="Regras Apex do time"
    xmlns="http://pmd.sourceforge.net/ruleset/2.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://pmd.sourceforge.net/ruleset/2.0.0 https://pmd.sourceforge.io/ruleset_2_0_0.xsd">

    <description>Regras de análise estática para Apex</description>

    <!-- Classes geradas pelas ferramentas da Salesforce -->
    <exclude-pattern>.*/.sfdx/.*</exclude-pattern>
    <exclude-pattern>.*/.sf/.*</exclude-pattern>

    <!-- Críticas: aparecem como erro -->
    <rule ref="category/apex/performance.xml/OperationWithLimitsInLoop">
        <priority>1</priority>
    </rule>
    <rule ref="category/apex/errorprone.xml/AvoidHardcodingId">
        <priority>1</priority>
    </rule>
    <rule ref="category/apex/security.xml/ApexSOQLInjection">
        <priority>1</priority>
    </rule>

    <!-- Demais regras: aparecem como aviso -->
    <rule ref="category/apex/bestpractices.xml/ApexUnitTestShouldNotUseSeeAllDataTrue">
        <priority>3</priority>
    </rule>
    <rule ref="category/apex/bestpractices.xml/AvoidLogicInTrigger">
        <priority>3</priority>
    </rule>
    <rule ref="category/apex/errorprone.xml/EmptyCatchBlock">
        <priority>3</priority>
    </rule>
    <rule ref="category/apex/performance.xml/AvoidDebugStatements">
        <priority>3</priority>
    </rule>
</ruleset>
```

Comece com poucas regras e aumente aos poucos. A lista completa está em [Apex Rules](https://docs.pmd-code.org/latest/pmd_rules_apex.html).

{% hint style="info" %}
Mantenha as duas linhas `exclude-pattern`. Sem elas, a análise inclui classes geradas automaticamente nas pastas `.sfdx` e `.sf`.
{% endhint %}

## 5. Compartilhe a configuração

Crie ou complete o arquivo `.vscode/settings.json` do projeto:

```json
{
  "apexPMD.rulesets": ["ruleset.xml"],
  "apexPMD.runOnFileSave": true,
  "apexPMD.runOnFileOpen": false,
  "apexPMD.priorityErrorThreshold": 1,
  "apexPMD.priorityWarnThreshold": 3
}
```

Os dois últimos itens definem como cada prioridade aparece no editor. Com esses valores, a prioridade 1 é erro, 2 e 3 são avisos, e 4 e 5 são dicas.

Para sugerir a extensão a quem abrir o projeto, adicione em `.vscode/extensions.json`:

```json
{
  "recommendations": ["chuckjonas.apex-pmd"]
}
```

Versione os três arquivos no git. O mesmo `ruleset.xml` pode ser usado no pipeline, assim a avaliação local e a remota seguem as mesmas regras.

## Exceções

Quando um apontamento não se aplica, registre a exceção no código, com o motivo:

```apex
public with sharing class LogService {
    // Log de erro mantido por decisão do time
    @SuppressWarnings('PMD.AvoidDebugStatements')
    public static void registrarErro(Exception e) {
        System.debug(LoggingLevel.ERROR, e.getMessage());
    }
}
```

Use `@SuppressWarnings` no método, e não na classe inteira, para não esconder problemas futuros.

## Problemas comuns

| Sintoma | O que verificar |
| --- | --- |
| Nenhum resultado, ou erro ao executar | Confira `java -version`. Se o Java não estiver no `PATH`, informe a pasta que contém `bin/java` em `apexPMD.jrePath` |
| Erro após atualizar a extensão | Limpe `apexPMD.pmdBinPath`, pois versões 6 do PMD não são mais suportadas |
| Regras do time ignoradas | Confira o caminho em `apexPMD.rulesets`, relativo à raiz do projeto aberto |
| Análise lenta | Ative `apexPMD.enableCache` e inclua `.pmdCache` no `.gitignore` |

Para ver a mensagem original do erro, abra a aba **Output** (Saída) e selecione "Apex PMD".

## Referências

1. [Extensão Apex PMD - Código-fonte e configurações](https://github.com/ChuckJonas/vscode-apex-pmd)
2. [PMD - Regras para Apex](https://docs.pmd-code.org/latest/pmd_rules_apex.html)
3. [PMD - Como suprimir apontamentos](https://docs.pmd-code.org/latest/pmd_userdocs_suppressing_warnings.html)
