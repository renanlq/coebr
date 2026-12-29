# Danger JS

O [Danger JS](https://danger.systems/js/) roda no CI a cada _Pull/Merge Request_ (PR), lê o que mudou e comenta no próprio PR. O time escreve as regras de revisão em um `dangerfile.ts` e elas passam a valer para todos.

Este guia começa com uma regra simples e chega à validação completa de um repositório Salesforce, com metadados em `force-app/main/default` e DataPacks do OmniStudio em `datapacks`. Para entender onde a ferramenta entra no processo de revisão, veja [Code Review](../padroes-e-boas-praticas/code-review.md).

| Se você quer | Vá para |
| --- | --- |
| Entender a ferramenta | Como funciona |
| Criar as primeiras regras | Níveis 1 a 3 |
| Validar Apex, LWC, Flows e DataPacks | Nível 4 |
| Colocar no pipeline | Nível 5 |
| Organizar muitas regras | Exemplo de projeto modular |
| Consultar funções, comandos e variáveis | Referência rápida |

## Como funciona

O Danger não é um linter nem um bot hospedado. É um pacote npm executado pelo seu pipeline:

1. O PR é aberto ou atualizado e dispara o pipeline;
2. O comando `npx danger ci` detecta o provedor de CI e busca os dados do PR pela API;
3. O `dangerfile.ts` é avaliado, com acesso a arquivos, diffs, título e autor pelo objeto `danger`; e
4. O resultado vira um comentário no PR, atualizado a cada push. Com algum `fail()`, o status do PR fica vermelho.

São quatro as funções de relatório:

| Função | Efeito no PR | Use para |
| --- | --- | --- |
| `fail(msg, arquivo?, linha?)` | Entra na tabela de falhas e reprova o check | O que não pode ir para produção: ID fixo, JSON inválido |
| `warn(msg, arquivo?, linha?)` | Aviso visível, o check continua verde | O que pede atenção: classe sem teste, Profile alterado |
| `message(msg, arquivo?, linha?)` | Nota informativa | Lembretes: ativar Flow, ordem de deploy |
| `markdown(md)` | Bloco livre no fim do comentário | Resumos e check-lists |

{% hint style="info" %}
Ao informar arquivo e linha, a mensagem é publicada como comentário na linha exata do diff. Sem eles, vai para a tabela do comentário principal.
{% endhint %}

## Nível 1: primeiro dangerfile

Instale o pacote como dependência de desenvolvimento e crie um `dangerfile.ts` na raiz do repositório. O Danger transpila TypeScript sozinho, sem configuração extra.

```bash
# na raiz do projeto SFDX
npm install --save-dev danger
touch dangerfile.ts
```

Um primeiro conteúdo para o `dangerfile.ts`:

```typescript
import { danger, warn, message } from "danger";

const pr = danger.github.pr;

message(`Olá @${pr.user.login}, obrigado pelo PR!`);

if (!pr.body || pr.body.length < 10) {
  warn("Este PR não tem descrição. Conte o que muda e por quê.");
}
```

Para testar contra um PR real sem configurar o CI, gere um token pessoal do GitHub e execute `danger pr`. O resultado aparece no terminal, sem comentar no PR.

```bash
export DANGER_GITHUB_API_TOKEN=ghp_seu_token
npx danger pr https://github.com/sua-org/crm/pull/42
```

## Nível 2: regras com os arquivos alterados

O objeto `danger.git` traz as listas `created_files`, `modified_files` e `deleted_files`. Já o `fileMatch` aceita globs e responde o que aconteceu com os arquivos encontrados:

| Propriedade de `fileMatch(...)` | Resultado |
| --- | --- |
| `.created` | Verdadeiro se algum arquivo foi criado |
| `.modified` | Verdadeiro se algum arquivo foi modificado |
| `.deleted` | Verdadeiro se algum arquivo foi removido |
| `.edited` | Verdadeiro se algum arquivo foi criado ou modificado |
| `.getKeyedPaths()` | Listas de caminhos em `{ created, modified, deleted, edited }` |

```typescript
import { danger, warn, fail, message } from "danger";

const { additions, deletions } = danger.github.pr;

// 1. PRs grandes são difíceis de revisar
if (additions + deletions > 500) {
  warn(`PR com ${additions + deletions} linhas. Considere dividir.`);
}

// 2. package.json mudou sem o lockfile
const pkg = danger.git.fileMatch("package.json");
const lock = danger.git.fileMatch("package-lock.json");
if (pkg.modified && !lock.modified) {
  warn("`package.json` mudou, mas `package-lock.json` não.");
}

// 3. Contagem de classes Apex tocadas
const apex = danger.git.fileMatch("force-app/**/classes/*.cls");
if (apex.edited) {
  const { edited } = apex.getKeyedPaths();
  message(`Este PR altera ${edited.length} classe(s) Apex.`);
}

// 4. Ninguém edita a pasta gerada pelo retrieve à mão
if (danger.git.fileMatch(".sfdx/**", ".sf/**").edited) {
  fail("Arquivos de `.sf`/`.sfdx` não devem ser versionados.");
}
```

## Nível 3: diffs e conteúdo dos arquivos

Quando a regra é sobre o código, o nome do arquivo não basta. Existem três formas de ler o conteúdo:

* `diffForFile(f)`: devolve em texto `before`, `after`, `diff`, `added` e `removed`;
* `structuredDiffForFile(f)`: devolve o diff em blocos com número de linha, o que permite comentar na linha; e
* `fs.readFileSync`: lê o estado final de qualquer arquivo, pois o CI faz checkout do PR.

As funções de diff são assíncronas. Coloque o trabalho dentro de `schedule()`, para que o Danger espere o término antes de publicar o comentário.

```typescript
import { danger, warn, fail, markdown, schedule } from "danger";
import * as fs from "fs";

// diffForFile: texto das linhas adicionadas
schedule(async () => {
  const specs = danger.git
    .fileMatch("force-app/**/lwc/**/__tests__/*.test.js")
    .getKeyedPaths().edited;

  for (const file of specs) {
    const diff = await danger.git.diffForFile(file);
    if (diff && /\b(it|describe|test)\.only\(/.test(diff.added)) {
      fail("`.only` esquecido: os outros testes não vão rodar.", file);
    }
  }
});

// structuredDiffForFile: número da linha para comentário inline
schedule(async () => {
  const js = danger.git
    .fileMatch("force-app/**/lwc/**/*.js")
    .getKeyedPaths().edited;

  for (const file of js) {
    const diff = await danger.git.structuredDiffForFile(file);
    if (!diff) continue;
    for (const change of diff.chunks.flatMap((c) => c.changes) as any[]) {
      if (change.type === "add" && change.content.includes("console.log")) {
        warn("Remova o `console.log`.", file, change.ln);
      }
    }
  }
});

// Conteúdo completo do arquivo na branch do PR
const sfdx = JSON.parse(fs.readFileSync("sfdx-project.json", "utf8"));
if (parseFloat(sfdx.sourceApiVersion) < 60) {
  warn(`sourceApiVersion ${sfdx.sourceApiVersion} está desatualizada.`);
}

// markdown(): tabela livre no fim do comentário
const rows = danger.git.created_files.map((f) => `| \`${f}\` | novo |`);
if (rows.length) {
  markdown(["| Arquivo | Status |", "|---|---|", ...rows].join("\n"));
}
```

## Nível 4: validando um repositório Salesforce

O exemplo assume um projeto SFDX com DataPacks do OmniStudio (Vlocity Build Tool). Cada DataPack fica em `datapacks/<Tipo>/<Nome>/` e precisa de um arquivo principal `<Nome>_DataPack.json`.

```
.
├── dangerfile.ts
├── manifest/
│   └── destructiveChanges.xml
├── force-app/main/default/
│   ├── classes/       *.cls + *.cls-meta.xml
│   ├── flows/         *.flow-meta.xml
│   ├── lwc/<nome>/    js, html, __tests__/
│   ├── objects/<Obj>/fields/
│   └── profiles/
└── datapacks/
    ├── IntegrationProcedure/
    │   └── crm_GetAccount/
    │       ├── crm_GetAccount_DataPack.json
    │       └── crm_GetAccount_Element_*.json
    ├── OmniScript/
    └── DataRaptor/
```

As regras pegam problemas que costumam passar na revisão manual e só aparecem no deploy, como IDs copiados de uma sandbox, namespace fixo em DataPack e exclusão de metadado sem `destructiveChanges.xml`.

### Catálogo de regras

| Regra | Escopo | Nível |
| --- | --- | --- |
| Descrição do PR com menos de 30 caracteres | PR | `fail` |
| Título sem ID da história (`CRM-1234`) | PR | `warn` |
| Mais de 800 linhas alteradas | PR | `warn` |
| Classe Apex nova sem `.cls-meta.xml` | `classes/` | `fail` |
| Classe alterada sem o teste correspondente no PR | `classes/` | `warn` |
| ID de registro fixo em string Apex | `classes/` | `fail` |
| `@IsTest(SeeAllData=true)` | `classes/` | `fail` |
| `System.debug` e `without sharing` em linhas novas | `classes/` | `warn` |
| `apiVersion` abaixo de 60.0 | `*-meta.xml` | `warn` |
| Profile alterado | `profiles/` | `warn` |
| Campo novo sem `<description>` | `objects/*/fields/` | `warn` |
| Componente LWC novo sem `__tests__/` | `lwc/` | `warn` |
| Flow alterado | `flows/` | `message` |
| Arquivo removido sem `destructiveChanges.xml` | `force-app` | `fail` |
| JSON inválido | `datapacks/` | `fail` |
| Pasta de DataPack sem `<Nome>_DataPack.json` | `datapacks/` | `fail` |
| ID de registro fixo em valor JSON | `datapacks/` | `fail` |
| Namespace fixo (`vlocity_cmt__`) em vez de `%vlocity_namespace%` | `datapacks/` | `warn` |
| URL de org específica (`*.my.salesforce.com`) | `datapacks/` | `warn` |
| OmniScript ou Integration Procedure inativo | `datapacks/` | `warn` |
| Resumo por área e ordem de deploy | Ambos | `markdown` |

### O dangerfile, parte por parte

Os blocos abaixo formam um único `dangerfile.ts`. Copie todos, na ordem apresentada.

**Configuração**: caminhos, limites e funções de apoio.

```typescript
// dangerfile.ts — validação de repositório Salesforce (SFDX + OmniStudio)
import { danger, fail, warn, message, markdown, schedule } from "danger";
import * as fs from "fs";
import * as path from "path";

const SRC = "force-app/main/default";
const DATAPACKS = "datapacks";
const MIN_API_VERSION = 60.0;
const MAX_PR_LINES = 800;

const { created_files, modified_files, deleted_files } = danger.git;
const touched = [...created_files, ...modified_files];

const inSrc = (f: string) => f.startsWith(`${SRC}/`);
const inDatapacks = (f: string) => f.startsWith(`${DATAPACKS}/`);
const exists = (f: string) => fs.existsSync(f);
const read = (f: string) => (exists(f) ? fs.readFileSync(f, "utf8") : "");

// ID de registro: 15 ou 18 caracteres, prefixo 0xx/axx, ao menos um dígito
function looksLikeId(s: string): boolean {
  return /^(?:0[0-9A-Za-z]{2}|a[0-9A-Za-z]{2})[0-9A-Za-z]{12}(?:[0-9A-Za-z]{3})?$/.test(s)
    && /\d/.test(s);
}

// Linhas adicionadas no PR, com número de linha
async function addedLines(file: string) {
  const diff = await danger.git.structuredDiffForFile(file);
  if (!diff) return [];
  return (diff.chunks.flatMap((c) => c.changes) as any[])
    .filter((c) => c.type === "add")
    .map((c) => ({ ln: c.ln as number, text: (c.content as string).slice(1) }));
}
```

**Higiene do PR**: descrição, título e tamanho.

```typescript
// ── 1. Higiene do PR ─────────────────────────────────────
const pr = danger.github.pr;

if ((pr.body ?? "").trim().length < 30) {
  fail("Descreva o PR: o que muda, por quê e como testar.");
}

if (!/^[A-Z][A-Z0-9]+-\d+\b/.test(pr.title)) {
  warn("Inclua o ID da história no título, ex.: `CRM-1234 Ajusta roteamento de casos`.");
}

const size = pr.additions + pr.deletions;
if (size > MAX_PR_LINES) {
  warn(`PR com ${size} linhas alteradas. Considere dividir.`);
}
```

**Apex**: par `-meta.xml`, classe de teste e verificações nas linhas adicionadas.

```typescript
// ── 2. Apex ──────────────────────────────────────────────
const isApex = (f: string) => inSrc(f) && f.endsWith(".cls");
const isTestClass = (f: string) => /_?Tests?\.cls$/.test(f);

// Toda classe nova precisa do par -meta.xml
for (const cls of created_files.filter(isApex)) {
  if (!exists(`${cls}-meta.xml`)) {
    fail(`Classe nova sem \`${path.basename(cls)}-meta.xml\`.`, cls, 1);
  }
}

// Classe de produção alterada => o teste dela também deveria mudar
for (const cls of touched.filter(isApex).filter((f) => !isTestClass(f))) {
  const name = path.basename(cls, ".cls");
  const testRe = new RegExp(`/${name}_?Tests?\\.cls$`);
  if (!touched.some((f) => testRe.test(f))) {
    warn(`\`${name}\` mudou, mas nenhum \`${name}Test.cls\` foi alterado.`, cls, 1);
  }
}

// Verificações linha a linha, só no que foi adicionado
schedule(async () => {
  for (const cls of touched.filter(isApex)) {
    for (const { ln, text } of await addedLines(cls)) {
      if (/System\.debug\s*\(/i.test(text)) {
        warn("Remova `System.debug` antes do merge.", cls, ln);
      }
      if (/without\s+sharing/i.test(text)) {
        warn("`without sharing` ignora as regras de compartilhamento. Justifique no PR.", cls, ln);
      }
      if (/SeeAllData\s*=\s*true/i.test(text)) {
        fail("Testes não devem usar `SeeAllData=true`.", cls, ln);
      }
      for (const [, literal] of text.matchAll(/'([0-9A-Za-z]{15}|[0-9A-Za-z]{18})'/g)) {
        if (looksLikeId(literal)) {
          fail(`ID fixo \`${literal}\`: use Custom Metadata ou consulta.`, cls, ln);
        }
      }
    }
  }
});
```

**Metadados**: versão de API, Profiles, campos, LWC, Flows e exclusões.

```typescript
// ── 3. Metadados em force-app/main/default ────────────────
for (const meta of touched.filter((f) => inSrc(f) && f.endsWith("-meta.xml"))) {
  const api = read(meta).match(/<apiVersion>([\d.]+)<\/apiVersion>/);
  if (api && parseFloat(api[1]) < MIN_API_VERSION) {
    warn(`apiVersion ${api[1]} abaixo do mínimo (${MIN_API_VERSION.toFixed(1)}).`, meta, 1);
  }
}

const profiles = touched.filter((f) => f.startsWith(`${SRC}/profiles/`));
if (profiles.length) {
  warn(`${profiles.length} profile(s) alterado(s). Prefira Permission Sets.`);
}

for (const field of created_files.filter((f) => /\/objects\/[^/]+\/fields\/[^/]+\.field-meta\.xml$/.test(f))) {
  if (!/<description>[\s\S]+?<\/description>/.test(read(field))) {
    warn("Campo novo sem `<description>`.", field, 1);
  }
}

// Componente LWC novo = arquivo lwc/<nome>/<nome>.js criado
for (const js of created_files.filter((f) => inSrc(f) && /\/lwc\/([^/]+)\/\1\.js$/.test(f))) {
  const dir = path.dirname(js);
  if (!exists(`${dir}/__tests__`)) {
    warn(`Componente LWC \`${path.basename(dir)}\` sem testes Jest em \`__tests__/\`.`, js, 1);
  }
}

const flows = touched.filter((f) => f.endsWith(".flow-meta.xml"));
if (flows.length) {
  message(`${flows.length} Flow(s) alterado(s): confirme a ativação da versão no destino.`);
}

const removed = deleted_files.filter(inSrc);
if (removed.length && !touched.includes("manifest/destructiveChanges.xml")) {
  fail(`${removed.length} arquivo(s) removido(s) sem \`manifest/destructiveChanges.xml\`. A exclusão não chega à org.`);
}
```

**DataPacks**: JSON válido, namespace, URLs, IDs e arquivo principal.

```typescript
// ── 4. DataPacks (OmniStudio / Vlocity Build Tool) ────────
const NS_LITERAL = /\b(vlocity_cmt|vlocity_ins|vlocity_ps)__/;
const ORG_URL = /https:\/\/[\w.-]+\.(?:my\.salesforce|lightning\.force|my\.site)\.com/;

// Percorre o JSON e devolve "caminho = valor" de cada ID encontrado
function findIds(node: unknown, trail = ""): string[] {
  if (typeof node === "string") return looksLikeId(node) ? [`${trail} = ${node}`] : [];
  if (node && typeof node === "object") {
    return Object.entries(node).flatMap(([k, v]) =>
      k === "VlocityRecordSourceKey" ? [] : findIds(v, trail ? `${trail}.${k}` : k));
  }
  return [];
}

for (const file of touched.filter((f) => inDatapacks(f) && f.endsWith(".json"))) {
  const raw = read(file);
  let json: unknown;
  try {
    json = JSON.parse(raw);
  } catch (e) {
    fail(`JSON inválido: ${(e as Error).message}`, file, 1);
    continue;
  }
  if (NS_LITERAL.test(raw)) warn("Namespace fixo no DataPack. Use `%vlocity_namespace%`.", file, 1);
  if (ORG_URL.test(raw)) warn("URL de uma org específica no DataPack.", file, 1);
  const ids = findIds(json);
  if (ids.length) fail(`ID(s) de registro fixos: \`${ids.slice(0, 3).join("`, `")}\``, file, 1);
}

// Cada pasta datapacks/<Tipo>/<Nome> precisa do arquivo principal
const packDirs = new Set(
  touched.filter(inDatapacks)
    .filter((f) => f.split("/").length >= 4)
    .map((f) => f.split("/").slice(0, 3).join("/")),
);

for (const dir of packDirs) {
  const [, type, name] = dir.split("/");
  const main = `${dir}/${name}_DataPack.json`;
  if (!exists(main)) {
    fail(`\`${dir}\` não tem \`${name}_DataPack.json\`. O DataPack fica incompleto no deploy.`);
    continue;
  }
  if (["OmniScript", "IntegrationProcedure"].includes(type)) {
    try {
      const data = JSON.parse(read(main));
      if (data["%vlocity_namespace%__IsActive__c"] === false) {
        warn(`\`${name}\` (${type}) será implantado inativo.`, main, 1);
      }
    } catch {
      // JSON inválido já reportado acima
    }
  }
}
```

**Resumo**: totais por área e ordem de deploy.

```typescript
// ── 5. Resumo e ordem de deploy ──────────────────────────
const srcCount = new Set([...touched, ...deleted_files].filter(inSrc)).size;
const dpCount = packDirs.size;

markdown(`### Resumo Salesforce
| Área | Alterações |
|---|---|
| \`${SRC}\` | ${srcCount} arquivo(s) |
| \`${DATAPACKS}\` | ${dpCount} DataPack(s) |`);

if (srcCount && dpCount) {
  markdown(`#### Ordem de deploy
1. \`sf project deploy start --source-dir ${SRC}\` (metadados primeiro)
2. \`vlocity packDeploy -job job.yaml\` (DataPacks dependem de objetos e campos)`);
}
```

{% hint style="info" %}
Ajuste às convenções do time:

* Se o pipeline gera as exclusões com sfdx-git-delta, troque o `fail` de arquivos removidos por `message`.
* A detecção de ID é uma heurística (15 ou 18 caracteres, prefixos `0xx` e `axx`, ao menos um dígito) e pode precisar de uma lista de exceções.
{% endhint %}

## Nível 5: rodando no CI

### GitHub Actions

O `GITHUB_TOKEN` do próprio workflow basta para comentar. O tipo `edited` no gatilho faz a regra de descrição ser reavaliada quando alguém edita o PR.

```yaml
# .github/workflows/danger.yml
name: Danger

on:
  pull_request:
    types: [opened, synchronize, reopened, edited]

permissions:
  contents: read
  pull-requests: write
  statuses: write

jobs:
  danger:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx danger ci
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Depois, marque o check do Danger como obrigatório na proteção da branch. É isso que transforma um `fail()` em bloqueio de merge.

### GitLab CI

Crie um token de projeto com escopo `api` e salve-o como variável mascarada de CI/CD, com o nome `DANGER_GITLAB_API_TOKEN`. O job recebe a variável automaticamente.

```yaml
# .gitlab-ci.yml
danger:
  image: node:20
  stage: test
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  script:
    - npm ci
    - npx danger ci
```

No GitLab, os dados do PR ficam em `danger.gitlab.mr`. As regras deste guia que usam `danger.github.pr` precisam dessa adaptação.

### Próximo passo

Combine o Danger com o que o pipeline já executa: PMD/Code Analyzer, testes Jest de LWC ou `sf project deploy validate`. O Danger lê os relatórios gerados e publica o resultado no PR.

## Exemplo de projeto modular

O `dangerfile.ts` único funciona bem no começo. Quando as regras crescem, divida-as em módulos:

```
.
├── .github/workflows/danger.yaml
├── danger/
│   ├── config.ts          limites e caminhos do time
│   ├── utils.ts           contexto que as regras consultam
│   ├── report.ts          reúne os resultados e monta o placar
│   └── rules/
│       ├── pr-hygiene.ts
│       ├── apex.ts
│       ├── apex.test.ts
│       ├── metadata.ts
│       ├── lwc.ts
│       └── datapacks.ts
├── dangerfile.ts
└── package.json
```

Cada módulo de `rules/` recebe o contexto e reporta o que encontrou. No final, o comentário do PR traz um placar por módulo, como neste exemplo com problemas propositais:

| Módulo | Falhas | Avisos | Mensagens |
| --- | :-: | :-: | :-: |
| ✅ Higiene do PR | 0 | 0 | 0 |
| ❌ Apex | 3 | 3 | 0 |
| ❌ Metadados | 1 | 3 | 1 |
| ❌ LWC | 1 | 2 | 0 |
| ❌ DataPacks | 3 | 3 | 1 |

O placar acima vem de uma execução local (`npm run danger:local`). Nesse modo não existe PR, por isso a higiene aparece zerada.

### Arquivos do projeto

<details>

<summary>dangerfile.ts</summary>

```typescript
import { danger, fail, markdown, message, schedule, warn } from "danger";
import { Reporter } from "./danger/report";
import { createContext } from "./danger/utils";
import { apex } from "./danger/rules/apex";
import { datapacks } from "./danger/rules/datapacks";
import { lwc } from "./danger/rules/lwc";
import { metadata } from "./danger/rules/metadata";
import { prHygiene } from "./danger/rules/pr-hygiene";

// Regra nova? Crie o arquivo em danger/rules/ e adicione aqui.
const rules = [prHygiene, apex, metadata, lwc, datapacks];

schedule(async () => {
  const ctx = createContext(danger);
  const reporter = new Reporter();

  for (const rule of rules) {
    await reporter.run(rule, ctx);
  }

  reporter.publish({ fail, warn, message, markdown });
});
```

</details>

<details>

<summary>danger/config.ts</summary>

```typescript
// Tudo o que muda de um time para outro fica aqui.
export const config = {
  src: "force-app/main/default",
  datapacks: "datapacks",
  destructiveManifest: "manifest/destructiveChanges.xml",

  minApiVersion: 60,
  maxPrLines: 800,
  minBodyLength: 30,
  ticket: /^[A-Z][A-Z0-9]+-\d+\b/, // ex.: CRM-1234
};
```

</details>

<details>

<summary>danger/utils.ts</summary>

```typescript
import type { DangerDSLType } from "danger";
import * as fs from "fs";
import { config } from "./config";

export interface AddedLine {
  ln: number;
  text: string;
}

// Tudo o que uma regra pode consultar. Nos testes, basta um objeto falso.
export interface Context {
  pr?: { title: string; body: string | null; additions: number; deletions: number };
  created: string[];
  touched: string[]; // criados + modificados
  deleted: string[];
  exists(file: string): boolean;
  read(file: string): string;
  addedLines(file: string): Promise<AddedLine[]>;
}

export function createContext(danger: DangerDSLType): Context {
  const { created_files, modified_files, deleted_files } = danger.git;
  const exists = (file: string) => fs.existsSync(file);

  return {
    pr: danger.github?.pr, // indefinido em `danger local`
    created: created_files,
    touched: [...created_files, ...modified_files],
    deleted: deleted_files,
    exists,
    read: (file) => (exists(file) ? fs.readFileSync(file, "utf8") : ""),
    async addedLines(file) {
      const diff = await danger.git.structuredDiffForFile(file);
      if (!diff) return [];
      return (diff.chunks.flatMap((c) => c.changes) as any[])
        .filter((c) => c.type === "add")
        .map((c) => ({ ln: c.ln, text: c.content.slice(1) }));
    },
  };
}

export const inSrc = (file: string) => file.startsWith(`${config.src}/`);
export const inDatapacks = (file: string) => file.startsWith(`${config.datapacks}/`);

// ID de registro: 15 ou 18 caracteres, prefixo 0xx/axx, ao menos um dígito
export function looksLikeId(value: string): boolean {
  return /^[0a][0-9A-Za-z]{14}(?:[0-9A-Za-z]{3})?$/.test(value) && /\d/.test(value);
}
```

</details>

<details>

<summary>danger/report.ts</summary>

```typescript
import type { Context } from "./utils";

type Level = "fail" | "warn" | "message";
type Send = (text: string, file?: string, line?: number) => void;

// O que cada regra recebe para reportar
export type RuleReport = Record<Level, Send>;

export interface Rule {
  name: string;
  run(ctx: Context, report: RuleReport): void | Promise<void>;
}

interface Finding {
  rule: string;
  level: Level;
  text: string;
  file?: string;
  line?: number;
}

export class Reporter {
  readonly findings: Finding[] = [];
  private readonly rules: string[] = [];

  // Executa uma regra. Se ela quebrar, as outras continuam rodando.
  async run(rule: Rule, ctx: Context): Promise<void> {
    this.rules.push(rule.name);
    const send = (level: Level): Send => (text, file, line) => {
      this.findings.push({ rule: rule.name, level, text, file, line });
    };
    const report = { fail: send("fail"), warn: send("warn"), message: send("message") };

    try {
      await rule.run(ctx, report);
    } catch (e) {
      report.fail(`A regra \`${rule.name}\` quebrou: ${(e as Error).message}`);
    }
  }

  // Tabela com uma linha por módulo
  scoreboard(): string {
    const rows = this.rules.map((rule) => {
      const count = (level: Level) =>
        this.findings.filter((f) => f.rule === rule && f.level === level).length;
      const [fails, warns, messages] = [count("fail"), count("warn"), count("message")];
      const icon = fails ? "❌" : warns ? "⚠️" : "✅";
      return `| ${icon} ${rule} | ${fails} | ${warns} | ${messages} |`;
    });

    return [
      "### Placar da revisão",
      "",
      "| Módulo | Falhas | Avisos | Mensagens |",
      "|---|:-:|:-:|:-:|",
      ...rows,
    ].join("\n");
  }

  // Único ponto que fala com o Danger
  publish(out: RuleReport & { markdown: (text: string) => void }): void {
    for (const { level, text, file, line } of this.findings) {
      out[level](text, file, line);
    }
    out.markdown(this.scoreboard());
  }
}
```

</details>

<details>

<summary>danger/rules/pr-hygiene.ts</summary>

```typescript
import { config } from "../config";
import type { Rule } from "../report";

export const prHygiene: Rule = {
  name: "Higiene do PR",

  run({ pr }, report) {
    if (!pr) return; // `danger local` não tem PR

    if ((pr.body ?? "").trim().length < config.minBodyLength) {
      report.fail("Descreva o PR: o que muda, por quê e como testar.");
    }
    if (!config.ticket.test(pr.title)) {
      report.warn("Inclua o ID da história no título, ex.: `CRM-1234 Ajusta roteamento`.");
    }

    const size = pr.additions + pr.deletions;
    if (size > config.maxPrLines) {
      report.warn(`PR com ${size} linhas alteradas. Considere dividir.`);
    }
  },
};
```

</details>

<details>

<summary>danger/rules/apex.ts</summary>

```typescript
import * as path from "path";
import type { Rule } from "../report";
import { inSrc, looksLikeId } from "../utils";

const isApex = (f: string) => inSrc(f) && f.endsWith(".cls");
const isTestClass = (f: string) => /_?Tests?\.cls$/.test(f);

export const apex: Rule = {
  name: "Apex",

  async run(ctx, report) {
    for (const cls of ctx.created.filter(isApex)) {
      if (!ctx.exists(`${cls}-meta.xml`)) {
        report.fail(`Classe nova sem \`${path.basename(cls)}-meta.xml\`.`, cls, 1);
      }
    }

    const classes = ctx.touched.filter(isApex);

    for (const cls of classes.filter((f) => !isTestClass(f))) {
      const name = path.basename(cls, ".cls");
      const test = new RegExp(`/${name}_?Tests?\\.cls$`);
      if (!ctx.touched.some((f) => test.test(f))) {
        report.warn(`\`${name}\` mudou, mas o teste dela não.`, cls, 1);
      }
    }

    // Só as linhas adicionadas: código legado não gera ruído
    for (const cls of classes) {
      for (const { ln, text } of await ctx.addedLines(cls)) {
        if (/System\.debug\s*\(/i.test(text)) {
          report.warn("Remova `System.debug` antes do merge.", cls, ln);
        }
        if (/without\s+sharing/i.test(text)) {
          report.warn("`without sharing` ignora o compartilhamento. Justifique no PR.", cls, ln);
        }
        if (/SeeAllData\s*=\s*true/i.test(text)) {
          report.fail("Testes não devem usar `SeeAllData=true`.", cls, ln);
        }
        const literals = (text.match(/'[^']*'/g) ?? []).map((s) => s.slice(1, -1));
        for (const id of literals.filter(looksLikeId)) {
          report.fail(`ID fixo \`${id}\`: use Custom Metadata ou consulta.`, cls, ln);
        }
      }
    }
  },
};
```

</details>

<details>

<summary>danger/rules/metadata.ts</summary>

```typescript
import { config } from "../config";
import type { Rule } from "../report";
import { inSrc } from "../utils";

const isField = (f: string) => /\/objects\/[^/]+\/fields\/[^/]+\.field-meta\.xml$/.test(f);

export const metadata: Rule = {
  name: "Metadados",

  run(ctx, report) {
    const touched = ctx.touched.filter(inSrc);

    for (const meta of touched.filter((f) => f.endsWith("-meta.xml"))) {
      const api = ctx.read(meta).match(/<apiVersion>([\d.]+)<\/apiVersion>/);
      if (api && parseFloat(api[1]) < config.minApiVersion) {
        report.warn(`apiVersion ${api[1]} abaixo do mínimo (${config.minApiVersion}.0).`, meta, 1);
      }
    }

    for (const field of ctx.created.filter((f) => inSrc(f) && isField(f))) {
      if (!/<description>[\s\S]+?<\/description>/.test(ctx.read(field))) {
        report.warn("Campo novo sem `<description>`.", field, 1);
      }
    }

    const profiles = touched.filter((f) => f.startsWith(`${config.src}/profiles/`));
    if (profiles.length) {
      report.warn(`${profiles.length} profile(s) alterado(s). Prefira Permission Sets.`);
    }

    const flows = touched.filter((f) => f.endsWith(".flow-meta.xml"));
    if (flows.length) {
      report.message(`${flows.length} Flow(s) alterado(s): confirme a ativação no destino.`);
    }

    const removed = ctx.deleted.filter(inSrc);
    if (removed.length && !ctx.touched.includes(config.destructiveManifest)) {
      report.fail(`${removed.length} arquivo(s) removido(s) sem \`${config.destructiveManifest}\`.`);
    }
  },
};
```

</details>

<details>

<summary>danger/rules/lwc.ts</summary>

```typescript
import * as path from "path";
import type { Rule } from "../report";
import { inSrc } from "../utils";

const isLwcJs = (f: string) => inSrc(f) && /\/lwc\/.+\.js$/.test(f);
const isJest = (f: string) => f.includes("/__tests__/");
const isComponent = (f: string) => /\/lwc\/([^/]+)\/\1\.js$/.test(f); // lwc/nome/nome.js

export const lwc: Rule = {
  name: "LWC",

  async run(ctx, report) {
    for (const js of ctx.created.filter((f) => isLwcJs(f) && isComponent(f))) {
      const dir = path.posix.dirname(js);
      if (!ctx.exists(`${dir}/__tests__`)) {
        report.warn(`\`${path.basename(dir)}\` não tem testes Jest em \`__tests__/\`.`, js, 1);
      }
    }

    for (const js of ctx.touched.filter(isLwcJs)) {
      for (const { ln, text } of await ctx.addedLines(js)) {
        if (isJest(js) && /\b(it|describe|test)\.only\(/.test(text)) {
          report.fail("`.only` esquecido: os outros testes não vão rodar.", js, ln);
        }
        if (!isJest(js) && /console\.log\(/.test(text)) {
          report.warn("Remova o `console.log`.", js, ln);
        }
      }
    }
  },
};
```

</details>

<details>

<summary>danger/rules/datapacks.ts</summary>

```typescript
import type { Rule } from "../report";
import { inDatapacks, inSrc, looksLikeId } from "../utils";

const NAMESPACE = /\bvlocity_(cmt|ins|ps)__/;
const ORG_URL = /https:\/\/[\w.-]+\.(my\.salesforce|lightning\.force|my\.site)\.com/;

// Percorre o JSON e devolve "caminho = valor" de cada ID encontrado
function findIds(node: unknown, trail = ""): string[] {
  if (typeof node === "string") return looksLikeId(node) ? [`${trail} = ${node}`] : [];
  if (!node || typeof node !== "object") return [];
  return Object.entries(node).flatMap(([key, value]) =>
    key === "VlocityRecordSourceKey" ? [] : findIds(value, trail ? `${trail}.${key}` : key));
}

function parse(raw: string): { json?: any; error?: string } {
  try {
    return { json: JSON.parse(raw) };
  } catch (e) {
    return { error: (e as Error).message };
  }
}

export const datapacks: Rule = {
  name: "DataPacks",

  run(ctx, report) {
    const touched = ctx.touched.filter(inDatapacks);

    for (const file of touched.filter((f) => f.endsWith(".json"))) {
      const raw = ctx.read(file);
      const { json, error } = parse(raw);
      if (error) {
        report.fail(`JSON inválido: ${error}`, file, 1);
        continue;
      }
      if (NAMESPACE.test(raw)) report.warn("Namespace fixo. Use `%vlocity_namespace%`.", file, 1);
      if (ORG_URL.test(raw)) report.warn("URL de uma org específica no DataPack.", file, 1);
      const ids = findIds(json);
      if (ids.length) {
        report.fail(`ID(s) de registro fixos: \`${ids.slice(0, 3).join("`, `")}\``, file, 1);
      }
    }

    // Cada pasta datapacks/<Tipo>/<Nome> é uma unidade de deploy
    const dirs = touched
      .filter((f) => f.split("/").length >= 4)
      .map((f) => f.split("/").slice(0, 3).join("/"))
      .filter((dir, i, all) => all.indexOf(dir) === i);

    for (const dir of dirs) {
      const [, type, name] = dir.split("/");
      const main = `${dir}/${name}_DataPack.json`;
      if (!ctx.exists(main)) {
        report.fail(`\`${dir}\` não tem \`${name}_DataPack.json\`: deploy incompleto.`);
        continue;
      }
      const { json } = parse(ctx.read(main));
      const activatable = ["OmniScript", "IntegrationProcedure"].includes(type);
      if (activatable && json?.["%vlocity_namespace%__IsActive__c"] === false) {
        report.warn(`\`${name}\` (${type}) será implantado inativo.`, main, 1);
      }
    }

    if (dirs.length && ctx.touched.some(inSrc)) {
      report.message("PR com metadados e DataPacks: implante `force-app` antes de `datapacks`.");
    }
  },
};
```

</details>

<details>

<summary>package.json</summary>

```json
{
  "name": "crm-salesforce",
  "private": true,
  "scripts": {
    "danger:ci": "danger ci",
    "danger:pr": "danger pr",
    "danger:local": "danger local --base main",
    "danger:test": "vitest run danger"
  },
  "devDependencies": {
    "@types/node": "^20.19.43",
    "danger": "^14.2.2",
    "typescript": "^5.9.3",
    "vitest": "^3.2.7"
  }
}
```

</details>

<details>

<summary>.github/workflows/danger.yaml</summary>

```yaml
name: Danger

on:
  pull_request:
    types: [opened, synchronize, reopened, edited]

permissions:
  contents: read
  pull-requests: write
  statuses: write

jobs:
  danger:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - name: Testa as regras
        run: npm run danger:test
      - name: Revisa o PR
        run: npm run danger:ci
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

</details>

### Testando uma regra

O teste não precisa de GitHub, token nem PR. Monte um `Context` falso, execute a regra e confira `reporter.findings`. Para rodar, use `npm run danger:test`.

```typescript
import { expect, test } from "vitest";
import { Reporter } from "../report";
import type { Context } from "../utils";
import { apex } from "./apex";

const cls = "force-app/main/default/classes/CaseRouter.cls";

const fakeContext = (over: Partial<Context> = {}): Context => ({
  created: [],
  touched: [],
  deleted: [],
  exists: () => true,
  read: () => "",
  addedLines: async () => [],
  ...over,
});

test("reprova ID de registro fixo", async () => {
  const reporter = new Reporter();

  await reporter.run(apex, fakeContext({
    touched: [cls, cls.replace(".cls", "Test.cls")],
    addedLines: async (file) =>
      file === cls ? [{ ln: 6, text: "c.OwnerId = '00G5g000004XyZQEA0';" }] : [],
  }));

  expect(reporter.findings).toMatchObject([{ level: "fail", file: cls, line: 6 }]);
});
```

### Criando uma regra

1. Adicione em `danger/rules/` um arquivo que exporte um `Rule`, com `name` e `run`; e
2. Inclua a regra na lista do `dangerfile.ts`. O placar ganha a nova linha sozinho.

## Boas práticas

### Adoção

* **Comece com `warn` e promova para `fail`.** Mantenha cada regra nova como aviso por uma ou duas sprints. Uma regra que bloqueia merges no primeiro dia vira pedido para desligar o Danger.
* **Ofereça uma saída explícita.** Hotfixes às vezes precisam furar uma regra. Uma label pode rebaixar a falha para aviso, e a exceção fica registrada no PR:

```typescript
const labels = danger.github.issue.labels.map((l) => l.name);
const report = labels.includes("hotfix") ? warn : fail;

report("`CaseRouter` mudou sem teste correspondente.");
```

### Precisão e clareza

* **Avalie só o que o PR adicionou.** Use `structuredDiffForFile` e filtre `type === "add"`. Um `System.debug` antigo não deve reprovar quem mexeu na linha ao lado.
* **Diga o que fazer, não só o que está errado.** "ID fixo 00G…: use Custom Metadata" resolve o problema, "Código inválido" gera uma pergunta. Em padrões internos, inclua o link da documentação.
* **Aponte arquivo e linha.** Deixe a tabela principal para regras sobre o PR inteiro, como descrição e tamanho.
* **Coloque todo trabalho assíncrono em `schedule()`.** Fora dele, a promessa pode terminar depois da publicação do comentário, e a regra deixa de funcionar sem nenhum erro.

### Manutenção

* **Separe as regras em funções testáveis** quando o `dangerfile.ts` passar de 200 linhas, como no projeto modular.
* **Meça o ruído antes de ativar.** Execute `npx danger pr <url>` em 10 ou 20 PRs já mergeados. Se uma regra dispara em quase todos, ajuste antes de publicar.
* **Deixe a análise de código para o linter.** Salesforce Code Analyzer (PMD), ESLint e Prettier já entendem Apex e JavaScript. Use o Danger para publicar os relatórios deles, em vez de reescrever as regras com regex. Veja [Análise estática de código](../padroes-e-boas-praticas/analise-estatica-de-codigo.md).

### Segurança

{% hint style="warning" %}
Não execute código de fork com segredos. O gatilho `pull_request_target` roda com segredos e permissão de escrita: ao fazer checkout do código do PR nele, um fork pode alterar o dangerfile e usar o seu token. Prefira `pull_request` com permissões mínimas. Em forks, o token é só leitura e o Danger não comenta.
{% endhint %}

## Referência rápida

Aqui estão as partes mais úteis em projetos Salesforce. A lista completa está na [referência oficial](https://danger.systems/js/reference.html).

### `danger.git`

| Membro | Descrição |
| --- | --- |
| `created_files`, `modified_files`, `deleted_files` | Caminhos dos arquivos criados, modificados e removidos |
| `commits` | Commits do PR, com `sha`, `message`, `author` e `committer` |
| `fileMatch(...globs)` | Situação dos arquivos que casam com os globs |
| `diffForFile(file)` | Diff em texto |
| `structuredDiffForFile(file)` | Diff em blocos, cada mudança com `type`, `content` e `ln` |
| `JSONDiffForFile(file)` | Diferença por chave em arquivos JSON, como o `sfdx-project.json` |
| `JSONPatchForFile(file)` | Operações JSON Patch (RFC 6902) entre as duas versões |
| `linesOfCode()` | Total de linhas adicionadas e removidas |

### `danger.github`

| Membro | Descrição |
| --- | --- |
| `pr` | Dados do PR: `title`, `body`, `user.login`, `draft`, `additions`, `deletions`, `base.ref`, `head.ref` |
| `issue.labels` | Labels do PR |
| `commits` | Commits com os dados da API do GitHub |
| `reviews`, `requested_reviewers` | Revisões enviadas e revisores solicitados |
| `thisPR` | Identificação do PR (`owner`, `repo`, `pull_number`), pronta para chamadas à API |
| `api` | Cliente Octokit autenticado |
| `utils.fileContents(path)` | Conteúdo de um arquivo na branch do PR |
| `utils.fileLinks(paths)` | Links em markdown para os arquivos |
| `utils.createOrAddLabel(label)` | Cria a label, se não existir, e aplica ao PR |

### `danger.gitlab`

| Membro | Descrição |
| --- | --- |
| `mr` | Dados do MR: `title`, `description`, `author.username`, `labels`, `source_branch`, `target_branch` |
| `utils.fileContents(path)` | Conteúdo de um arquivo pela API |
| `api` | Cliente Gitbeaker autenticado |

### Linha de comando

| Comando ou opção | Descrição |
| --- | --- |
| `danger ci` | No CI: avalia o dangerfile e publica o comentário |
| `danger pr <url>` | Local: avalia um PR existente e imprime no terminal, sem comentar |
| `danger local --base main` | Local: usa só o git, sem `danger.github`, então regras de PR não rodam |
| `danger init` | Local: assistente que cria o dangerfile e explica o token |
| `--dangerfile <path>` | Usa outro arquivo no lugar de `dangerfile.ts` |
| `--id <nome>` | Mantém comentários separados, para rodar dois dangerfiles no mesmo PR |
| `--failOnErrors` | Reprova o job do CI quando há `fail` |
| `--use-github-checks` | Publica o resultado como GitHub Check |

### Variáveis de ambiente

| Variável | Uso |
| --- | --- |
| `GITHUB_TOKEN` | GitHub Actions: token do workflow, com `pull-requests: write` |
| `DANGER_GITHUB_API_TOKEN` | GitHub: token pessoal ou de bot, para `danger pr` e CIs fora do Actions |
| `DANGER_GITHUB_API_BASE_URL` | GitHub Enterprise: URL da API, ex.: `https://github.empresa.com/api/v3` |
| `DANGER_GITLAB_API_TOKEN` | GitLab: token com escopo `api` |
| `DANGER_GITLAB_HOST` | GitLab próprio: endereço da instância, ex.: `https://gitlab.empresa.com` |

## Referências

1. [Danger JS - Documentação oficial](https://danger.systems/js/)
2. [Danger JS - Código-fonte](https://github.com/danger/danger-js)
3. [Vlocity Build Tool - Formato e deploy de DataPacks](https://github.com/vlocityinc/vlocity_build)
