# Ferramentas

Algumas indicações de ferramentas para atuar no desenvolvimento e promoção de soluções Salesforce:

## **ALM**

* [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
* [Github](https://github.com/)
* [Jira](https://www.atlassian.com/software/jira)

## **Desenvolvimento**

* [Cursor](https://cursor.com/) (agêntico)
* [Visual Studio Code](https://code.visualstudio.com/)

## **Dados**

* [Data Loader](https://developer.salesforce.com/docs/atlas.en-us.232.0.dataLoader.meta/dataLoader/data_loader.htm)
* [Inspector](https://chrome.google.com/webstore/detail/salesforce-inspector/aodjmnfhjibkcdimpodiifdjnnncaafh?hl=en) (não oficial)
* [Workbench](https://workbench.developerforce.com/login.php) (não oficial)

## **Versionamento**

* [git](https://git-scm.com/)

## **Gestão de repositórios git**

* [AWS Code Commit](https://aws.amazon.com/codecommit/)
* [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
* [Bitbucket](https://bitbucket.com/)
* [GCP Cloud Code](https://cloud.google.com/code)
* [GitHub](https://github.com/)
* [GitLab](https://about.gitlab.com/)

## **Automação de Pull/Merge Request**

* [Danger JS](https://danger.systems/js/) ([código-fonte](https://github.com/danger/danger-js))

Ferramenta de código aberto, distribuída como pacote npm, que roda no pipeline de CI e comenta no _Pull/Merge Request_ com base em regras escritas pelo time em JavaScript ou TypeScript. Funciona com GitHub, GitLab e Bitbucket.

Exemplos de uso em projetos Salesforce:

* Avisar quando uma classe Apex for alterada sem a respectiva classe de teste;
* Reprovar a remoção de metadados sem o `destructiveChanges.xml`; e
* Sinalizar alterações em _Profiles_, para avaliar o uso de _Permission Sets_.

Para começar, instale o pacote com `npm install --save-dev danger` e crie um `dangerfile.ts` na raiz do repositório. Veja como aplicar no processo de revisão em [Code Review](code-review.md).

Verja mais no guia: [Guia Danger JS](../../padroes-e-boas-praticas/guias/dangerjs.md)

## **Gestão de metadados**

* [Ant](https://developer.salesforce.com/docs/atlas.en-us.daas.meta/daas/meta_development.htm) (metadata model)
* [Salesforce CLI](https://developer.salesforce.com/tools/sfdxcli) (DX model)

## **Soluções de DevOps (pipeline tools)**

* [AutoRabit](https://www.autorabit.com/)
* [AWS Code Deploy](https://aws.amazon.com/codedeploy)
* [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
* [Bitbucket](https://bitbucket.com/)
* [Copado](https://www.copado.com/)
* [GearSet](https://gearset.com/)
* [GitHub](https://github.com/)
* [GitLab](https://about.gitlab.com/)
* [Google Cloud Build](https://cloud.google.com/build)
* [Jenkins](https://www.jenkins.io/)
