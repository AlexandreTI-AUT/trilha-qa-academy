![Banner Trilha QA Academy](../../assets/images/banner-site.jpg)

# 🚀 Sprint 10: CI/CD com GitHub Actions e Quality Gates

**Projeto Base:** Repositório da **Sprint 09** (`sprint-09-cypress-api` — Automação de API)  
_(Opcional: você também pode aplicar exatamente a mesma estrutura no seu repositório da **Sprint 08** — `sprint-08-cypress-e2e` — para rodar sua suíte de Automação Web na nuvem!)_

**Objetivo Geral:** Evoluir a suíte de **Automação com Cypress + Allure Report** para rodar automaticamente na nuvem a cada `push` e `pull_request`, gerar evidências, publicar o dashboard online via **GitHub Pages** e proteger a branch principal com **Quality Gates**.

---

### 📋 Visão Geral dos Módulos

| Módulo        | Tema                                          | Foco Prático                                                           |
| :------------ | :-------------------------------------------- | :--------------------------------------------------------------------- |
| **Módulo 01** | Fundamentos de CI/CD e Anatomia do YAML       | Conceitos de CI/CD e primeiro workflow `hello-world.yml`               |
| **Módulo 02** | Primeiro Workflow Cypress na Nuvem            | Executar `npm run cy:run` no `push` e `pull_request`                   |
| **Módulo 03** | Execução Manual, `env` e Cache                | `workflow_dispatch`, variáveis de ambiente e cache do `npm`/Cypress    |
| **Módulo 04** | Allure Report no Pipeline e Artifacts         | Gerar relatório no runner Linux e salvar evidências com `if: always()` |
| **Módulo 05** | Publicação no GitHub Pages (CD de Evidências) | Permissões do repositório e deploy automático do dashboard Allure      |
| **Módulo 06** | Quality Gates e Badge no `README.md`          | Branch Protection Rules na `main` + badge de status no repositório     |
| **Módulo 07** | Projeto Final e Entrega Oficial               | Consolidação do pipeline, documentação e envio via aba **Issues**      |

---

## 📓 Módulo 01: Fundamentos de CI/CD e Anatomia do YAML (Hello World)

### 🎯 Objetivo

Entender na prática o que é **CI/CD**, como o **GitHub Actions** funciona por baixo dos panos, aprender a ler e escrever arquivos **YAML** sem medo e criar o seu **primeiro workflow ("Hello World")** rodando em uma máquina Linux na nuvem — antes de conectarmos o Cypress.

### 📖 O que é CI/CD? (Sem complicação)

| Sigla  | Nome                                           | O que significa no dia a dia do QA?                                                                                                                                         |
| :----- | :--------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CI** | _Continuous Integration_ (Integração Contínua) | Toda vez que alguém envia código (`push`) ou abre um Pull Request (`pull_request`), os testes rodam **automaticamente na nuvem** para garantir que nada quebrou.            |
| **CD** | _Continuous Delivery_ (Entrega Contínua)       | Depois que os testes passam, o próprio pipeline pode gerar e **publicar entregas automaticamente** — no nosso caso, o **Allure Report** em uma URL pública no GitHub Pages. |

> **Dica de carreira:** No mercado, empresas não rodam testes só na máquina do QA. Elas usam ferramentas de CI/CD como **GitHub Actions**, GitLab CI, Jenkins ou Bitbucket Pipelines. Saber configurar um workflow do zero é um dos maiores diferenciais para vagas de QA Júnior e Pleno!

### ⚙️ Anatomia do GitHub Actions

O GitHub Actions lê arquivos `.yml` (ou `.yaml`) colocados obrigatoriamente dentro da pasta `.github/workflows/`.

| Palavra-chave  | Significado                                                      | Exemplo                                          |
| :------------- | :--------------------------------------------------------------- | :----------------------------------------------- |
| `name`         | Nome amigável exibido na aba **Actions**                         | `name: Meu Primeiro Workflow`                    |
| `on`           | **Gatilho (Trigger):** quando o pipeline deve rodar?             | `push`, `pull_request`, `workflow_dispatch`      |
| `jobs`         | Conjunto de tarefas que o pipeline vai executar                  | `jobs:` → `saudacao:`                            |
| `runs-on`      | Sistema operacional do runner (máquina virtual)                  | `ubuntu-latest`                                  |
| `steps`        | Lista ordenada de passos executados dentro do job                | `- name: ...`                                    |
| `run` / `uses` | `run` executa comandos de terminal; `uses` usa uma Action pronta | `run: echo "Olá!"` / `uses: actions/checkout@v4` |

> **Regra de ouro do YAML:** use sempre **2 espaços** por nível de indentação (nunca use `TAB`).

### 💻 Passo a Passo: `hello-world.yml`

Crie o arquivo `.github/workflows/hello-world.yml` na raiz do seu repositório:

```yaml
name: Hello World - GitHub Actions

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  saudacao:
    runs-on: ubuntu-latest

    steps:
      - name: Exibir mensagem de boas-vindas
        run: echo "🚀 Olá, Trilha QA Academy! Meu primeiro workflow está no ar!"

      - name: Verificar sistema operacional e data do runner
        run: |
          uname -a
          date
```

Envie para o GitHub:

```bash
git add .github/workflows/hello-world.yml
git commit -m "ci: adiciona primeiro workflow hello world no github actions"
git push origin main
```

### 🛠️ Atividades Práticas

1. Criar a pasta `.github/workflows/` e o arquivo `hello-world.yml`.
2. Conferir a indentação de **2 espaços**.
3. Fazer `commit` e `push` para a `main`.
4. Validar o **check verde (✅)** na aba **Actions** do GitHub.
5. Testar o botão **`Run workflow`** (`workflow_dispatch`).

📹 **Assista à aula prática e demonstração do Módulo 1:**
<br>
[![Sprint 10 | Módulo 01: Fundamentos de CI/CD e Anatomia do YAML (Hello World no GitHub Actions)](https://img.youtube.com/vi/BnnyPOWRklE/maxresdefault.jpg)](https://youtu.be/BnnyPOWRklE)

---

## 📓 Módulo 02: Primeiro Workflow de Testes Cypress na Nuvem

### 🎯 Objetivo

Sair do _Hello World_ e colocar a sua suíte **Cypress** para rodar **automaticamente na nuvem** em um runner Linux (`ubuntu-latest`) sempre que houver um `push` na branch `main` ou um `pull_request` direcionado a ela — garantindo feedback rápido antes que qualquer código chegue em produção.

---

### 🧠 Como o CI Funciona na Prática? (Visão do QA)

No Módulo 01, o runner apenas exibiu uma mensagem no terminal. Agora, o **GitHub Actions** vai simular a máquina de um desenvolvedor/QA do zero toda vez que o pipeline disparar:

1. **Liga uma máquina Linux limpa** na nuvem (`ubuntu-latest`) — sem nada instalado do seu projeto.
2. **Baixa o seu código** do GitHub para dentro dessa máquina (`actions/checkout`).
3. **Instala o Node.js** na versão definida (`actions/setup-node`).
4. **Instala as dependências** (`node_modules` e o binário do Cypress) usando `npm ci`.
5. **Executa os testes em modo Headless** (`npm run cy:run`) — sem abrir interface gráfica.
6. **Informa o resultado:** verde (**✅**) se todos os testes passaram ou vermelho (**❌**) se algum falhou.

---

### 🔀 `push` vs. `pull_request`: Por que usamos os dois?

| Gatilho                     | Quando dispara?                                                             | Papel no dia a dia do time                                                                          |
| :-------------------------- | :-------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **`push` (`main`)**         | Quando o código é enviado ou mergeado diretamente na branch `main`.         | Garante que a branch principal continue saudável após cada entrega.                                 |
| **`pull_request` (`main`)** | Quando alguém abre ou atualiza um PR querendo mesclar uma branch na `main`. | **Feedback antecipado:** testa as alterações _antes_ do merge, evitando quebrar o código principal. |

---

### 💻 Passo a Passo: Criando o `ci-cypress.yml`

#### 1. Pré-requisito no `package.json`

Antes de criar o workflow, confira se o seu `package.json` possui o script `cy:run` para rodar o Cypress em modo headless (e se o arquivo `package-lock.json` está versionado no Git):

```json
"scripts": {
  "cy:open": "cypress open",
  "cy:run": "cypress run"
}
```

### 💻 Passo a Passo: Criando o `ci-cypress.yml`

#### 1. Pré-requisito no `package.json`

Antes de criar o workflow, confira se o seu `package.json` possui o script `cy:run` para rodar o Cypress em modo headless (e se o arquivo `package-lock.json` está versionado no Git):

```json
"scripts": {
  "cy:open": "cypress open",
  "cy:run": "cypress run"
}
```

#### 2. Crie o arquivo `.github/workflows/ci-cypress.yml`

Na mesma pasta `.github/workflows/` criada no Módulo 01, adicione o arquivo `ci-cypress.yml` com o conteúdo abaixo:

```yaml
# Nome exibido na aba "Actions" do GitHub
name: CI - Testes Cypress

# Gatilhos que disparam a execução automática
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  # Identificador do job (usaremos este nome no Quality Gate do Módulo 06)
  testes-cypress:
    runs-on: ubuntu-latest

    steps:
      # 1. Baixa o código do repositório para o runner
      - name: Baixar o código do repositório
        uses: actions/checkout@v7

      # 2. Configura o ambiente Node.js na máquina virtual
      - name: Configurar Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24 # ou 'lts/*'

      # 3. Instala exatamente as versões do package-lock.json
      - name: Instalar dependências (build reproduzível)
        run: npm ci

      # 4. Executa a suíte Cypress sem interface gráfica
      - name: Executar testes Cypress em modo Headless
        run: npm run cy:run
```

---

### 🔍 Entendendo Cada Bloco do Workflow

- **`uses: actions/checkout@v4`**  
  Sem este step, o runner Linux começa completamente vazio. Essa Action oficial do GitHub clona o seu repositório para que os próximos passos enxerguem seus testes, `package.json` e `cypress.config.js`.
- **`uses: actions/setup-node@v4` com `node-version: 20`**  
  Garante que o runner use uma versão LTS previsível do Node.js, evitando diferenças entre a sua máquina local e a nuvem.
- **`run: npm ci`** _(em vez de `npm install`)_  
  O `npm ci` (_Clean Install_) lê diretamente o `package-lock.json`: ele instala exatamente as mesmas versões de dependências usadas no seu projeto, apaga qualquer `node_modules` anterior e costuma ser mais rápido e seguro em ambientes de CI/CD.
- **`run: npm run cy:run`**  
  Dispara o Cypress em modo _headless_ no Linux. Na **Sprint 09 (API)** ou na **Sprint 08 (Web)**, o mesmo comando funciona porque lê a configuração do seu `package.json`.

---

### ⚠️ Erros Comuns (e Como Resolver Rápido)

| Erro no log do GitHub Actions                    | Causa mais comum                                                                | Como resolver                                                                     |
| :----------------------------------------------- | :------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------- |
| **`npm ci` falhou: _package-lock.json_ ausente** | O `package-lock.json` não foi enviado para o GitHub.                            | Rode `npm install` localmente, adicione o `package-lock.json` no Git e faça push. |
| **`Missing script: "cy:run"`**                   | O script não existe ou está com outro nome no `package.json`.                   | Adicione `"cy:run": "cypress run"` dentro de `"scripts"` no `package.json`.       |
| **Testes passam local, mas falham na nuvem**     | Variável local, dado fixo ou dependência de arquivo ignorado pelo `.gitignore`. | Confira se a massa é dinâmica (Faker) e se todas as fixtures foram commitadas.    |

---

### 🛠️ Atividades Práticas (Checklist do Módulo 02)

1. Confirmar que `"cy:run": "cypress run"` está no `package.json` e que o `package-lock.json` está versionado no repositório.
2. Criar o arquivo `.github/workflows/ci-cypress.yml` respeitando a indentação de **2 espaços**.
3. **Praticar o fluxo real de Git** — crie uma nova branch para enviar o workflow:
   ```bash
   git switch -c ci/primeiro-workflow-cypress
   git add .github/workflows/ci-cypress.yml
   git commit -m "ci: adiciona workflow inicial para testes cypress no github actions"
   git push -u origin ci/primeiro-workflow-cypress
   ```
4. Abrir um **Pull Request** dessa branch para a `main` no GitHub.
5. Observar o check **`CI - Testes Cypress / testes-cypress`** rodando automaticamente dentro do próprio PR e confirmar o resultado **verde (✅)**.
6. Fazer o **Merge** do PR na `main` e verificar na aba **Actions** que o workflow também disparou pelo gatilho `push`.

📹 **Assista à aula prática e demonstração do Módulo 2:**
<br>
[![Sprint 10 | Módulo 02: Primeiro Workflow de Testes Cypress na Nuvem (GitHub Actions CI)](https://img.youtube.com/vi/t9NGfwjQiqo/maxresdefault.jpg)](https://youtu.be/t9NGfwjQiqo)

---

## 📓 Módulo 03: Execução Manual, Variáveis de Ambiente (`env`) e Cache

### 🎯 Objetivo

Tornar o pipeline de CI mais **rápido**, **flexível** e próximo da realidade de mercado: você vai aprender a disparar os testes manualmente pelo navegador (`workflow_dispatch`), centralizar configurações com variáveis de ambiente (`env`), diferenciar **Variáveis** de **Secrets** e acelerar drasticamente o tempo de execução usando **cache** do `npm` e do binário do Cypress.

---

### 🧠 Por que otimizar o pipeline? (Visão do QA)

No Módulo 02, toda vez que o pipeline rodava, o runner Linux precisava **baixar todas as dependências e o binário do Cypress do zero** — o que consome tempo e minutos de execução na nuvem.

Neste módulo, resolvemos três dores reais de quem trabalha com CI/CD no dia a dia:

| Recurso                           | Qual problema resolve?                                                   | Benefício prático para o QA                                                                                 |
| :-------------------------------- | :----------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **`workflow_dispatch`**           | Ter que fazer um commit vazio só para reexecutar os testes.              | Permite disparar a suíte com 1 clique na aba **Actions** (ótimo para _smoke tests_ e retestes pós-deploy).  |
| **`env` (Variáveis de Ambiente)** | URLs e parâmetros fixos espalhados pelo código.                          | Facilita rodar a mesma suíte em múltiplos ambientes (`dev`, `qa`, `homolog`, `prod`) sem alterar os testes. |
| **Cache (`npm` + Cypress)**       | Reinstalar `node_modules` e baixar o binário do Cypress a cada execução. | **Reduz o tempo do pipeline** na segunda execução em diante, economizando minutos do GitHub Actions.        |

---

### 🔐 `env` vs. `Variables` vs. `Secrets`: Qual a diferença?

No mercado, saber **onde** guardar cada informação é obrigatório em entrevistas e no dia a dia:

- **`env:` direto no YAML** — Valores públicos e não sensíveis que fazem sentido versionar no Git (ex.: `CYPRESS_BASE_URL`, timeouts ou flags de execução).
- **Variables (`Settings > Secrets and variables > Actions > Variables`)** — Valores não sensíveis que variam por ambiente ou que você quer editar sem fazer commit. Acessados via `${{ vars.NOME_DA_VARIAVEL }}`.
- **Secrets (`Settings > Secrets and variables > Actions > Secrets`)** — Dados **sensíveis** (tokens, senhas, chaves de API). **Nunca** devem ficar escritos no YAML nem no código! Eles ficam criptografados no GitHub e são acessados via `${{ secrets.NOME_DO_SECRET }}`.

---

### 💻 Passo a Passo: Atualizando o `.github/workflows/ci-cypress.yml`

Substitua o conteúdo do seu arquivo `.github/workflows/ci-cypress.yml` pela versão otimizada abaixo:

```yaml
# Nome exibido na aba "Actions" do GitHub
name: CI - Testes Cypress

# Gatilhos de execução (automáticos + manual)
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  workflow_dispatch: # Habilita o botão "Run workflow" na aba Actions

# Variáveis de ambiente globais do workflow
env:
  # Para Sprint 09 (API) use [https://serverest.dev](https://serverest.dev)
  # Para Sprint 08 (Web) troque para [https://front.serverest.dev](https://front.serverest.dev) (ou [https://www.saucedemo.com](https://www.saucedemo.com))
  CYPRESS_BASE_URL: [https://serverest.dev](https://serverest.dev)

jobs:
  testes-cypress:
    runs-on: ubuntu-latest

    steps:
      # 1. Baixa o código do repositório para o runner
      - name: Baixar o código do repositório
        uses: actions/checkout@v7

      # 2. Configura Node.js + cache automático do npm
      - name: Configurar Node.js com cache do npm
        uses: actions/setup-node@v7
        with:
          node-version: 24 # ou 'lts/*'
          cache: 'npm'

      # 3. Salva e restaura o binário do Cypress entre execuções
      - name: Cache do binário do Cypress
        uses: actions/cache@v4
        with:
          path: ~/.cache/Cypress
          key: cypress-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            cypress-${{ runner.os }}-

      # 4. Instala as dependências (muito mais rápido com cache ativo)
      - name: Instalar dependências (build reproduzível)
        run: npm ci

      # 5. Executa a suíte Cypress em modo Headless
      - name: Executar testes Cypress em modo Headless
        run: npm run cy:run
```

---

### 🔍 Entendendo Cada Novidade no YAML

- **`workflow_dispatch:`**  
  Ao adicionar esse gatilho sob `on:`, o GitHub libera o botão **`Run workflow`** na aba **Actions**. Você pode escolher a branch e rodar os testes manualmente quando quiser.
- **`CYPRESS_BASE_URL` dentro de `env:`**  
  O Cypress reconhece automaticamente qualquer variável de ambiente que comece com o prefixo **`CYPRESS_`**. Assim, `CYPRESS_BASE_URL` sobrescreve o `baseUrl` do seu `cypress.config.js` sem você precisar mexer no código dos testes!
- **`cache: 'npm'` no `setup-node@v7`**  
  Faz o cache automático dos pacotes baixados pelo `npm`, deixando o passo `npm ci` muito mais rápido a partir da segunda execução.
- **`actions/cache@v4` no `~/.cache/Cypress`**  
  No Linux, o binário do Cypress fica salvo na pasta `~/.cache/Cypress`.
  - **`key:`** gera uma chave única combinando o sistema operacional (`${{ runner.os }}`) e um hash do `package-lock.json` (`${{ hashFiles('**/package-lock.json') }}`). Se você não mudar as versões das dependências, o cache é reutilizado!
  - **`restore-keys:`** caso o `package-lock.json` mude, o GitHub tenta restaurar o cache anterior mais recente do mesmo sistema operacional antes de baixar tudo do zero.

---

### ⚠️ Dica de Boas Práticas (Segurança)

Se um dia o seu projeto precisar de um token ou senha no CI, passe assim no step de execução:

```yaml
- name: Executar testes Cypress em modo Headless
  run: npm run cy:run
  env:
    CYPRESS_TOKEN_API: ${{ secrets.TOKEN_API }}
```

> **Regra de ouro:** antes de usar `${{ secrets.TOKEN_API }}`, cadastre o valor em **Settings > Secrets and variables > Actions > New repository secret**.

---

### 🛠️ Atividades Práticas (Checklist do Módulo 03)

1. Atualizar o arquivo `.github/workflows/ci-cypress.yml` com `workflow_dispatch`, `env`, `cache: 'npm'` e `actions/cache@v4`.
2. **Criar uma nova branch** para enviar a melhoria (seguindo o fluxo profissional):
   ```bash
   git switch -c ci/execucao-manual-env-cache
   git add .github/workflows/ci-cypress.yml
   git commit -m "ci: adiciona workflow_dispatch, env e cache do npm e cypress"
   git push -u origin ci/execucao-manual-env-cache
   ```
3. Abrir o **Pull Request** para a `main`, aguardar o check **verde (✅)** e fazer o **Merge**.
4. **Comparar a performance do Cache (muito legal para o portfólio!):**
   - Na **1ª execução**, o step `Cache do binário do Cypress` vai mostrar _cache not found_ (normal — ele está salvando o cache pela primeira vez).
   - Clique em **Actions > CI - Testes Cypress > Run workflow** para testar o **disparo manual** (`workflow_dispatch`).
   - Na **2ª execução**, abra o log e confira a mensagem **`Cache restored from key`** e compare o tempo gasto no step de instalação!

📹 **Assista à aula prática e demonstração do Módulo 3:**
<br>
[![Sprint 10 | Módulo 03: Execução Manual, Variáveis de Ambiente (env) e Cache no GitHub Actions](https://img.youtube.com/vi/491DFrL_kII/maxresdefault.jpg)](https://youtu.be/491DFrL_kII)

---

## 📓 Módulo 04: Allure Report no Pipeline e Salvamento de Evidências (Artifacts)

### 🎯 Objetivo

Gerar o dashboard interativo do **Allure Report** diretamente dentro do pipeline na nuvem e salvá-lo como **Artifact** no GitHub Actions para download e análise — **inclusive quando algum teste falhar**, garantindo que o QA sempre tenha evidências visuais e logs estruturados para investigar bugs.

---

### 🧠 Por que salvar Evidências (Artifacts) no CI? (Visão do QA)

No Módulo 03, deixamos o pipeline mais rápido e flexível. Porém, quando um runner Linux termina a execução na nuvem, **tudo o que estava dentro daquela máquina virtual é destruído**.

Sem Artifacts, o QA só enxerga o texto puro do terminal. Com o **Allure Report** salvo como Artifact, o time ganha:

- **Dashboard visual completo:** gráficos de status (_passed_, _failed_, _broken_), tempo de execução e histórico dos cenários.
- **Investigação rápida de bugs:** acesso aos passos executados, logs de requisição/resposta (API) ou screenshots de erro (Web).
- **Evidência auditável:** qualquer pessoa do time pode baixar o `allure-report.zip` direto no resumo da execução na aba **Actions**, sem precisar rodar os testes na própria máquina.

---

### ⚠️ Conceito-Chave: `if: always()` vs. `if: failure()` vs. padrão (`success()`)

Por padrão no GitHub Actions, **se um step falhar** (como um teste quebrando no `npm run cy:run`), **todos os steps seguintes são cancelados automaticamente**.

É aqui que entram as condicionais de execução nos steps:

| Condicional                | Quando o step é executado?                        | Uso ideal para o QA                                                                                           |
| :------------------------- | :------------------------------------------------ | :------------------------------------------------------------------------------------------------------------ |
| **`success()`** _(padrão)_ | Apenas se **todos** os steps anteriores passaram. | Ações pós-aprovação (ex.: notificar deploy liberado).                                                         |
| **`if: always()`**         | **Sempre**, tendo passado ou falhado.             | **Gerar e salvar o Allure Report** — principalmente quando há falha, que é quando mais precisamos investigar! |
| **`if: failure()`**        | Apenas se algum step anterior **falhou**.         | Salvar evidências exclusivas de erro, como **`cypress/screenshots/`** ou vídeos de testes Web E2E.            |

---

### 💻 Passo a Passo: Adicionando Allure e Artifacts ao Workflow

#### 1. Pré-requisito no `package.json`

Confira se o seu `package.json` possui o script `allure:generate` configurado (herdado da **Sprint 09**):

```json
"scripts": {
  "cy:open": "cypress open",
  "cy:run": "cypress run",
  "allure:generate": "allure generate allure-results --clean -o allure-report"
}
```

#### 2. Atualize o `.github/workflows/ci-cypress.yml`

Acrescente os steps de geração e upload do Artifact ao final do job `testes-cypress` (logo após o `npm run cy:run`):

```yaml
# 5. Executa a suíte Cypress em modo Headless
- name: Executar testes Cypress em modo Headless
  run: npm run cy:run

# 6. Gera o dashboard HTML do Allure (mesmo se algum teste falhar)
- name: Gerar relatório Allure
  if: always()
  run: npm run allure:generate

# 7. Salva o Allure Report para download na aba Actions
- name: Salvar Allure Report como Artifact
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: allure-report
    path: allure-report/
    retention-days: 7
```

#### 3. (Opcional — Sprint 08 Web E2E) Salvar Screenshots de Erro

Se você estiver rodando testes **Web E2E** (onde o Cypress tira prints automáticos da tela quando um teste falha), adicione este step logo abaixo para capturar somente quando houver erro:

```yaml
# 8. (Opcional) Salva screenshots apenas se algum teste falhar
- name: Salvar screenshots de falha como Artifact
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: cypress-screenshots
    path: cypress/screenshots/
    retention-days: 7
```

---

### 🔍 Entendendo Cada Parâmetro do `upload-artifact`

- **`uses: actions/upload-artifact@v4`**  
  Action oficial do GitHub que compacta uma pasta ou arquivo do runner Linux e disponibiliza um `.zip` para download no resumo da execução.
- **`name: allure-report`**  
  Nome que aparecerá na seção **Artifacts** no GitHub (o arquivo baixado será `allure-report.zip`).
- **`path: allure-report/`**  
  Caminho da pasta gerada pelo comando `npm run allure:generate`.
- **`retention-days: 7`**  
  Define por quantos dias o GitHub manterá o arquivo salvo antes de apagá-lo automaticamente — boa prática para não lotar o armazenamento gratuito da sua conta.

---

### ⚠️ Erros Comuns (e Como Resolver Rápido)

| Erro / Comportamento no log                                      | Causa mais comum                                                     | Como resolver                                                                                                         |
| :--------------------------------------------------------------- | :------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| **`Missing script: "allure:generate"`**                          | O script não existe no `package.json`.                               | Adicione `"allure:generate": "allure generate allure-results --clean -o allure-report"` em `"scripts"`.               |
| **O Artifact não aparece após falha no teste**                   | Faltou `if: always()` no step de geração **ou** no step de upload.   | Confirme que **ambos** os steps (`Gerar relatório Allure` e `Salvar Allure Report como Artifact`) têm `if: always()`. |
| **`No files were found with the provided path: allure-report/`** | A pasta `allure-results/` não foi gerada antes do `allure:generate`. | Verifique se o plugin do Allure está ativo no `cypress.config.js` e no `cypress/support/e2e.js`.                      |

---

### 🛠️ Atividades Práticas (Checklist do Módulo 04)

1. Confirmar que o script **`"allure:generate"`** existe no `package.json`.
2. Atualizar o `.github/workflows/ci-cypress.yml` adicionando os steps de geração do Allure e upload do Artifact com **`if: always()`**.
3. **Praticar o fluxo profissional de Git** em uma nova branch:
   ```bash
   git switch -c ci/allure-report-artifacts
   git add .github/workflows/ci-cypress.yml
   git commit -m "ci: adiciona geracao e upload do allure report como artifact"
   git push -u origin ci/allure-report-artifacts
   ```
4. Abrir o **Pull Request** para a `main`, aguardar o check **verde (✅)** e fazer o **Merge**.
5. Acessar o resumo da execução na aba **Actions**, descer até a seção **Artifacts**, baixar o **`allure-report.zip`**, extrair e abrir o dashboard do Allure no navegador para conferir os resultados!
6. _(Desafio opcional de QA)_: force uma falha simples em um teste em uma branch de teste para comprovar na prática que o `if: always()` continua gerando e salvando o Artifact mesmo com o pipeline vermelho!

📹 **Assista à aula prática e demonstração do Módulo 4:**
<br>
[![Sprint 10 | Módulo 04: Allure Report no GitHub Actions, Artifacts e if: always() (com --single-file)](https://img.youtube.com/vi/grFaIOo4d1s/maxresdefault.jpg)](https://youtu.be/grFaIOo4d1s)

---

## 📓 Módulo 05: Publicação Automática do Allure Report no GitHub Pages (CD)

### 🎯 Objetivo

Dar o próximo passo em **CD (Entrega Contínua)**: publicar automaticamente o dashboard interativo do **Allure Report** em uma **URL pública do GitHub Pages**, acessível com um único clique no navegador — sem precisar baixar arquivos `.zip` ou subir servidor local.

---

### 🧠 Por que publicar o Allure Report no GitHub Pages? (Visão do QA)

No Módulo 04, aprendemos a salvar o relatório como **Artifact** (`allure-report.zip`). Isso já resolve a investigação de bugs, mas exige baixar e descompactar o arquivo a cada execução.

Com o **GitHub Pages**, o relatório ganha uma **URL fixa e online**, trazendo vantagens reais para o dia a dia do time:

- **Acesso com 1 clique:** qualquer QA, Dev, PO ou recrutador consegue abrir o dashboard direto no navegador.
- **Portfólio vivo:** excelente diferencial em entrevistas e no LinkedIn para demonstrar pipelines completos de CI/CD.
- **Publicação controlada:** usando `github.ref == 'refs/heads/main'`, garantimos que apenas execuções da branch principal (`main`) atualizem o relatório publicado.

---

### 🔧 Passo 1: Configurar Permissões no GitHub (Obrigatório!)

Antes de rodar o workflow pela primeira vez, ajuste a permissão de escrita no seu repositório:

1. No GitHub, acesse **`Settings > Actions > General`**.
2. Role até a seção **`Workflow permissions`**.
3. Marque a opção **`Read and write permissions`**.
4. Clique em **`Save`**.

_(O segundo ajuste — ativar o **GitHub Pages** na branch `gh-pages` — faremos logo após a primeira execução do pipeline, quando a branch for criada automaticamente!)_

---

### 💻 Passo 2: Adicionar `permissions` e Deploy no `ci-cypress.yml`

No seu arquivo **`.github/workflows/ci-cypress.yml`**:

1. No topo do job `testes-cypress`, adicione o bloco **`permissions: contents: write`** (dá permissão para o workflow criar e atualizar a branch `gh-pages`).
2. Ao final dos `steps` (logo após o upload do Artifact), adicione o step de publicação usando **`peaceiris/actions-gh-pages@v4`**:

```yaml
jobs:
  testes-cypress:
    runs-on: ubuntu-latest
    permissions:
      contents: write # Permite criar e atualizar a branch gh-pages

    steps:
      # ... (passos anteriores de checkout, setup-node, cache, npm ci, cy:run, allure:generate e upload-artifact)

      # 8. Publica o Allure Report no GitHub Pages (apenas na branch main)
      - name: Publicar Allure Report no GitHub Pages
        if: always() && github.ref == 'refs/heads/main'
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./allure-report
```

---

### 🔍 Entendendo Cada Linha do Novo Step

- **`permissions: contents: write`**  
  Concede ao token automático do GitHub Actions (`GITHUB_TOKEN`) permissão para criar e fazer push na branch `gh-pages`.
- **`if: always() && github.ref == 'refs/heads/main'`**  
  Garante **duas regras ao mesmo tempo**:
  - **`always()`:** publica o relatório mesmo se algum teste falhar (ótimo para o time ver exatamente o que quebrou!).
  - **`github.ref == 'refs/heads/main'`:** evita que Pull Requests ou branches de teste sobrescrevam o relatório oficial da `main`.
- **`uses: peaceiris/actions-gh-pages@v4`**  
  Action consolidada da comunidade que pega os arquivos de uma pasta e publica em uma branch separada (`gh-pages`).
- **`github_token: ${{ secrets.GITHUB_TOKEN }}`**  
  Token temporário criado automaticamente pelo próprio GitHub — **você não precisa criar nenhum Secret manual**!
- **`publish_dir: ./allure-report`**  
  Pasta que contém o dashboard HTML gerado pelo `npm run allure:generate`.

---

### 🌐 Passo 3: Ativar o GitHub Pages (Após a 1ª Execução na `main`)

Assim que o workflow finalizar com sucesso na branch `main` e criar a branch **`gh-pages`**:

1. Vá em **`Settings > Pages`**.
2. Em **`Build and deployment > Branch`**, selecione **`gh-pages`** e deixe a pasta como **`/ (root)`**.
3. Clique em **`Save`**.
4. Aguarde cerca de 1 a 2 minutos e acesse a **URL pública do seu relatório**:
   ```text
   [https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/](https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/)
   ```
   _(Exemplo neste projeto: `https://alexandreti-aut.github.io/sprint10-qa-ci/`)_

---

### ⚠️ Erros Comuns (e Como Resolver Rápido)

| Erro / Comportamento no log                                 | Causa mais comum                                                  | Como resolver                                                                                                            |
| :---------------------------------------------------------- | :---------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------- |
| **`Permission to ... denied to github-actions[bot]` (403)** | Faltou liberar permissão de escrita no repositório ou no YAML.    | Confirme **`Read and write permissions`** em `Settings > Actions > General` **e** `permissions: contents: write` no job. |
| **A branch `gh-pages` não aparece em `Settings > Pages`**   | O workflow ainda rodou apenas em um Pull Request (não na `main`). | Faça o **Merge na `main`**, pois a condição `github.ref == 'refs/heads/main'` bloqueia o deploy em outras branches.      |
| **Erro `404` ao abrir a URL do GitHub Pages**               | A branch `gh-pages` ainda está sendo publicada pelo GitHub.       | Aguarde 1–2 minutos e verifique o status do deploy na aba **Actions** (`pages build and deployment`).                    |

---

### 🛠️ Atividades Práticas (Checklist do Módulo 05)

1. Ativar **`Read and write permissions`** em **`Settings > Actions > General`**.
2. Adicionar **`permissions: contents: write`** e o step **`peaceiris/actions-gh-pages@v4`** (com `github_token: ${{ secrets.GITHUB_TOKEN }}`) no `.github/workflows/ci-cypress.yml`.
3. **Praticar o fluxo profissional de Git** em uma nova branch:
   ```bash
   git switch -c ci/deploy-allure-github-pages
   git add .github/workflows/ci-cypress.yml
   git commit -m "ci: publica allure report automaticamente no github pages"
   git push -u origin ci/deploy-allure-github-pages
   ```
4. Abrir o **Pull Request** para a `main`, aguardar o workflow passar, fazer o **Merge na `main`** e confirmar que a nova execução criou a branch **`gh-pages`**.
5. Ativar o **GitHub Pages** em **`Settings > Pages`** apontando para **`gh-pages` (`/ (root)`)** e abrir a URL pública do seu **Allure Report** no navegador!

📹 **Assista à aula prática e demonstração do Módulo 5:**
<br>
[![Sprint 10 | Módulo 05: Publicando o Allure Report no GitHub Pages Automaticamente (CD)](https://img.youtube.com/vi/SoFJ1v3B2rc/maxresdefault.jpg)](https://youtu.be/SoFJ1v3B2rc)

---

## 📓 Módulo 06: Quality Gates, Branch Protection Rules e Badge no `README.md`

### 🎯 Objetivo

Impedir que código com testes quebrados seja integrado na branch principal (`main`) usando **Branch Protection Rules (Quality Gate)** e exibir o status real do pipeline diretamente no **`README.md`** com um **Badge dinâmico**.

---

### 🧠 Por que usar Quality Gates no CI/CD? (Visão do QA)

Até o Módulo 05, construímos um pipeline completo que roda os testes, gera evidências e publica o Allure Report no GitHub Pages. Porém, **sem uma regra de proteção na `main`**, nada impede alguém de ignorar um teste vermelho e clicar no botão **Merge** mesmo assim.

Ao ativar o **Quality Gate** com **Branch Protection Rules**, o próprio GitHub vira o guardião da qualidade:

- **Segurança real na `main`:** se qualquer teste falhar no GitHub Actions, o botão de **Merge** é bloqueado automaticamente.
- **Cultura Shift-Left na prática:** erros são corrigidos **antes** de entrarem na branch principal, protegendo o time e o usuário final.
- **Credibilidade imediata no portfólio:** o **Badge dinâmico** no topo do `README.md` mostra em tempo real para recrutadores e líderes técnicos que o seu projeto está verde (`passing`) e automatizado.

---

### 🛡️ Passo 1: Configurando o Quality Gate na Branch `main` (Branch Rulesets)

1. No seu repositório no GitHub, acesse **`Settings > Rules > Rulesets`**.
2. Clique em **`New ruleset`** → **`New branch ruleset`**.
3. Configure a identificação e a ativação da regra:
   - **`Ruleset Name`:** digite **`main`** _(ou `Proteger branch main`)_.
   - **`Enforcement status`:** mude para **`Active`** _(se ficar em `Disabled`, a regra não vale)_.
   - **`Bypass list`:** deixe **vazia** _(assim até o dono do repositório vê o botão de **Merge bloqueado** na prática)_.
4. Em **`Target branches`**, clique em **`Add target`** → **`Include default branch`** _(ou **`Include by pattern`** e digite `main`)_.
5. Na seção **`Rules`**, marque as opções essenciais de um Quality Gate de QA:
   - **Branch lifecycle:**
     - ☑️ **`Restrict deletions`** — impede que alguém apague a branch `main`.
     - ☑️ **`Block force pushes`** — impede que alguém reescreva o histórico da `main`.
   - **Peer review:**
     - ☑️ **`Require a pull request before merging`** — impede commits e pushes diretos na `main`. _(Em **`Required approvals`**, pode deixar **`0`** se estiver praticando sozinho, para conseguir dar Merge sem precisar de outra conta aprovando.)_
   - **Automated verification:**
     - ☑️ **`Require status checks to pass`** — clique em **`+ Add checks`**, pesquise e selecione o nome do job: **`testes-cypress`**.
6. Role até o final e clique em **`Create`** _(ou **`Save changes`**)_.

> **Importante:** se o job `testes-cypress` não aparecer na busca, certifique-se de que o workflow já rodou pelo menos uma vez nos últimos dias. A partir dessa configuração, qualquer Pull Request com falha nos testes terá o **Merge bloqueado automaticamente**!

---

### 🏷️ Passo 2: Adicionando o Badge de Status e o Link do Allure no `README.md`

1. No GitHub, acesse a aba **`Actions`** e clique no workflow **`CI - Testes Cypress`**.
2. No canto superior direito, clique nos três pontinhos (**`...`**) → **`Create status badge`** → **`Copy status badge Markdown`**.
3. Cole o código no topo do **`README.md`** do seu projeto, logo abaixo do título principal:

```markdown
![CI - Testes Cypress](https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO/actions/workflows/ci-cypress.yml/badge.svg)
```

4. Aproveite para deixar também o link direto do seu **Allure Report online (GitHub Pages)** logo abaixo do badge:

```markdown
📊 **[Acesse o Allure Report Online (GitHub Pages)](https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/)**
```

---

### ⚠️ Erros Comuns (e Como Resolver Rápido)

| Comportamento / Dúvida                                | Causa mais comum                                                     | Como resolver                                                                                                    |
| :---------------------------------------------------- | :------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| **O check `testes-cypress` não aparece na busca**     | O workflow ainda não rodou recentemente na `main`.                   | Execute o workflow manualmente pela aba **Actions** (`Run workflow`) e tente buscar novamente.                   |
| **O botão de Merge continua liberado mesmo com erro** | O administrador do repositório tem permissão de _bypass_ por padrão. | Evite forçar o merge em testes reais — ou marque a opção _Do not allow bypassing the above settings_ nas regras. |
| **O Badge mostra `no status` ou imagem quebrada**     | O nome do arquivo `.yml` na URL não bate com o do repositório.       | Copie o Markdown diretamente em **`Actions > CI - Testes Cypress > ... > Create status badge`**.                 |

---

### 🛠️ Atividades Práticas (Checklist do Módulo 06)

1. Ativar a regra de proteção da branch **`main`** exigindo Pull Request e o status check **`testes-cypress`**.
2. **(Teste real de bloqueio)** Criar uma nova branch e abrir um Pull Request **quebrando propositalmente** uma validação de teste:
   ```bash
   git switch -c test/valida-quality-gate
   # Altere um assertion em um arquivo .cy.js para forçar a falha
   git add .
   git commit -m "test: valida bloqueio do quality gate"
   git push -u origin test/valida-quality-gate
   ```
   Confirme no Pull Request que o pipeline fica vermelho (❌) e o botão **Merge** fica bloqueado.
3. **Corrigir o teste no mesmo PR**, fazer `git commit` e `git push`, e ver o check ficar verde (✅) liberando o **Merge**.
4. Adicionar o **Badge de status** e o link público do **Allure Report (GitHub Pages)** no topo do seu **`README.md`**.

📹 **Assista à aula prática e demonstração do Módulo 6:**
<br>
[![Sprint 10 | Módulo 06: Quality Gates, Branch Rulesets e Badge no README.md (Merge Bloqueado na Prática)](https://img.youtube.com/vi/pbYBQ1ZZ6TY/maxresdefault.jpg)](https://youtu.be/pbYBQ1ZZ6TY)

---

## 📓 Módulo 07: Projeto Final — Pipeline CI/CD Completo e Entrega

### 🎯 Objetivo

Aplicar na prática tudo o que você aprendeu ao longo da **Sprint 10** em um dos seus projetos reais (**`sprint-08-cypress-e2e`** ou **`sprint-09-cypress-api`**), consolidando um pipeline completo de CI/CD com GitHub Actions, documentando com padrão profissional no **`README.md`** e realizando a entrega oficial na **Trilha QA Academy**.

---

### 💼 Por que este projeto é um diferencial real no seu portfólio?

No mercado de Quality Assurance, muitos candidatos colocam no GitHub apenas testes que _"rodam na própria máquina"_. Quando um recrutador, Tech Lead ou entrevistador abre um repositório com este nível de entrega, ele enxerga imediatamente maturidade técnica e visão de engenharia:

- **Prova prática de ponta a ponta:** você não só escreve testes em Cypress — você automatiza a execução na nuvem, gerencia evidências com Allure, publica relatórios online e protege a branch principal com Quality Gates.
- **Evidência visual com 1 clique:** o **Badge verde (`passing`)** no topo do `README.md` e o link público do **Allure Report no GitHub Pages** permitem que qualquer avaliador valide seu trabalho sem precisar clonar o repositório ou instalar nada.
- **Repertório direto para entrevistas:** você ganha casos reais para contar no dia a dia — como configurou cache para acelerar o pipeline, por que usou `--single-file` e `if: always()`, como travou o botão de Merge com Branch Rulesets e como seguiu o fluxo de Pull Request antes da `main`.

---

📹 **Assista à aula de apresentação do Projeto Final (Módulo 7):**
<br>
[![Sprint 10 | Módulo 07: Projeto Final — Pipeline CI/CD Completo no GitHub Actions e Entrega de Portfólio](https://img.youtube.com/vi/1lQPVveuMoQ/maxresdefault.jpg)](https://youtu.be/1lQPVveuMoQ)

---

### 📂 Estrutura Final do Repositório

Escolha o seu projeto da **Sprint 08** (E2E Web) ou da **Sprint 09** (API) e garanta que ele siga esta organização:

```text
sprint-09-cypress-api/   (ou sprint-08-cypress-e2e/)
├── .github/
│   └── workflows/
│       └── ci-cypress.yml        # Pipeline completo (CI, Cache, Allure, Artifacts e Pages)
├── cypress/                      # Suíte de testes da Sprint 09 (ou Sprint 08)
├── .gitignore
├── cypress.config.js
├── package.json                  # Com script allure:generate usando --single-file
└── README.md                     # Com Badge de status + link do Allure Report no GitHub Pages
```

> **Dica de ouro:** se você escolheu o projeto **`sprint-08-cypress-e2e`**, aproveite para deixar ativo no `ci-cypress.yml` o step opcional de upload das **screenshots de falha** (`cypress/screenshots/`) com `if: failure()`.

---

### ✅ Checklist de Entrega Final

Antes de registrar sua entrega, confira cada item abaixo no seu repositório:

- [ ] **Pipeline completo (`ci-cypress.yml`):** rodando em `push`, `pull_request` e `workflow_dispatch`.
- [ ] **Performance e estabilidade:** cache do `npm` e do binário do Cypress configurados com `npm ci`.
- [ ] **Evidências garantidas:** geração do Allure Report (`--single-file`) e upload de **Artifacts** com `if: always()`.
- [ ] **Publicação contínua (CD):** GitHub Pages ativado na branch `gh-pages` exibindo o dashboard do Allure online.
- [ ] **Quality Gate ativo:** **Branch Ruleset** configurado na branch `main` exigindo Pull Request e o status check `testes-cypress`.
- [ ] **Documentação de portfólio (`README.md`):** atualizada com o **Badge dinâmico**, resumo do pipeline, comandos de execução e o **link público do Allure Report**.

---

### 🚀 Como Enviar seu Projeto para Aprovação

Após concluir o **Merge** do seu Pull Request na branch `main`, registre a entrega oficial do seu projeto:

1. Acesse a aba **Issues** do repositório oficial da Trilha QA Academy:
   👉 **[Enviar Projeto na Aba Issues](https://github.com/AlexandreTI-AUT/trilha-qa-academy/issues)**
2. Clique no botão **`New issue`**.
3. Preencha o título seguindo exatamente o padrão:
   ```text
   [Entrega Sprint 10] CI/CD GitHub Actions - Seu Nome Completo
   ```
4. Na descrição da Issue, informe:
   - **Link do seu repositório público** (`sprint-08-cypress-e2e` ou `sprint-09-cypress-api`);
   - **Link do Pull Request mergeado na `main`**;
   - **Link público do Allure Report no GitHub Pages**;
   - _(Opcional)_ **Print do Badge verde no `README.md`** ou da aba **Actions** com o pipeline concluído.
5. Clique em **`Submit new issue`**.

---
