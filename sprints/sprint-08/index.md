![Banner Trilha QA Academy](../../assets/images/banner-site.jpg)

# 🚀 Sprint 08: Automação Web E2E com Cypress (`front.serverest.dev`)

📚 **Documentação Oficial do Cypress:** [https://docs.cypress.io/](https://docs.cypress.io/)

---

### 📖 Módulo 1: Por que Cypress? Arquitetura, Instalação via NPM e Estrutura de Projeto

#### 1. Por que escolher o Cypress na Automação Moderna?

Diferente de ferramentas tradicionais baseadas em WebDriver (como o Selenium), que enviam comandos externos via rede para controlar o navegador, o **Cypress roda diretamente dentro do mesmo loop de execução do navegador**. Isso traz vantagens decisivas para QAs:

- **Auto-Waiting (Espera Automática):** O Cypress aguarda automaticamente os elementos ficarem visíveis, habilitados e prontos antes de interagir, eliminando `sleep()` fixos e testes instáveis (_flaky tests_).
- **Time-Travel Debugging:** A interface visual (Test Runner) tira _snapshots_ do DOM a cada comando, permitindo voltar no tempo e inspecionar o estado exato da tela antes e depois de cada clique.
- **Feedback Instantâneo e Vídeos/Screenshots nativos:** Ao rodar em modo _headless_ (`npx cypress run`), gera evidências de falha automaticamente sem precisar configurar bibliotecas externas.

#### 2. Instalação via NPM e Estrutura Padrão de Projeto

O Cypress é distribuído como um pacote **Node.js** instalado via `npm`. Ao abrir o Cypress pela primeira vez, ele cria a estrutura oficial de pastas e arquivos de configuração.

**Passo a Passo de Inicialização (Terminal):**

```bash
# 1. Criar pasta e iniciar o projeto Node.js
mkdir cypress-serverest-e2e && cd cypress-serverest-e2e
npm init -y

# 2. Instalar o Cypress como dependência de desenvolvimento
npm install cypress --save-dev

# 3. Abrir a interface visual do Cypress (cria as pastas automaticamente)
npx cypress open
```

**Estrutura Padrão Gerada:**

```text
cypress-serverest-e2e/
├── cypress/
│   ├── e2e/               # Arquivos de testes (*.cy.js)
│   ├── fixtures/          # Massas de dados estáticas em JSON (ex: usuario.json)
│   └── support/
│       ├── commands.js    # Custom Commands reutilizáveis (ex: cy.login())
│       └── e2e.js         # Configurações globais carregadas antes dos testes
├── cypress.config.js      # Arquivo central de configuração (baseUrl, viewport, etc.)
└── package.json           # Dependências e scripts NPM
```

**Exemplo 1.1: Configurando a `baseUrl` no `cypress.config.js`**

```javascript
const { defineConfig } = require("cypress");

module.exports = defineConfig({
  e2e: {
    baseUrl: "[https://front.serverest.dev](https://front.serverest.dev)",
    viewportWidth: 1280,
    viewportHeight: 720,
    setupNodeEvents(on, config) {
      // implement node event listeners here
    },
  },
});
```

#### 📝 Atividades Práticas — Módulo 1

**Atividade 1 — Setup e Configuração da `baseUrl`:**

1. Crie uma pasta local chamada `pratica-cypress-sprint08`, inicie o `package.json` (`npm init -y`) e instale o Cypress via NPM.
2. Execute `npx cypress open`, escolha **E2E Testing** e configure o Chrome ou Electron.
3. Configure a `baseUrl: "https://front.serverest.dev"` no arquivo `cypress.config.js`.

**Atividade 2 — Scripts NPM e Execução Headless:**

1. No arquivo `package.json`, dentro da seção `"scripts"`, adicione dois atalhos: `"cy:open": "cypress open"` e `"cy:run": "cypress run"`.
2. Execute `npm run cy:run` no terminal e observe o relatório de execução em modo _headless_ e as pastas geradas.

📹 **Assista à aula prática e demonstração do Módulo 1:**
<br>
[![Sprint 08 | Módulo 01: Por que Cypress? Arquitetura, Instalação via NPM (v16.5.0) e Primeiro Exemplo](https://img.youtube.com/vi/yrPqYsMSGJ8/maxresdefault.jpg)](https://youtu.be/yrPqYsMSGJ8)

---

### 📖 Módulo 2: Estrutura do Cypress, Seletores Resilientes e Comandos Principais

#### 1. Estrutura Básica de um Teste no Cypress (`describe`, `it` e Hooks)

O Cypress utiliza a sintaxe do framework **Mocha** para organizar as suítes e casos de teste. Entender essa hierarquia mantém os arquivos `.cy.js` limpos e legíveis:

- **`describe("Nome da Funcionalidade", () => { ... })`**: Agrupa um conjunto de cenários relacionados a uma mesma funcionalidade ou tela (ex.: _Login_, _Cadastro de Usuários_, _Produtos_).
- **`beforeEach(() => { ... })`**: Hook executado automaticamente **antes de cada bloco `it`**, ideal para evitar repetição de código (como visitar `/login` em todos os testes da suíte).
- **`it("Deve realizar determinada ação...", () => { ... })`**: Representa um **caso de teste individual** (um cenário específico, positivo ou negativo).

```javascript
describe("Funcionalidade: Nome da Funcionalidade", () => {
  beforeEach(() => {
    // Pré-condição executada antes de cada caso de teste (it)
    cy.visit("/rota");
  });

  it("Cenário 01: Deve validar o fluxo principal (positivo)", () => {
    // Passos de interação e validação
  });

  it("Cenário 02: Deve validar mensagem de erro (negativo)", () => {
    // Passos de interação e validação
  });
});
```

#### 2. Seletores Resilientes (`data-cy` e `data-testid`)

Testes E2E quebram quando dependem de seletores frágeis atrelados ao visual ou à estrutura HTML (como classes CSS `.btn-primary-lg` ou XPaths longos `//div[2]/form/button`). A boa prática recomendada pela documentação oficial do Cypress é usar atributos exclusivos para testes: **`data-cy`** ou **`data-testid`**.

Veja como o HTML do **Front ServeRest** (`https://front.serverest.dev/login`) expõe esses atributos na prática:

```html
<!-- Exemplo simplificado do HTML real da tela de Login do Front ServeRest -->
<form>
  <input data-testid="email" type="email" placeholder="Digite seu email" />
  <input data-testid="senha" type="password" placeholder="Digite sua senha" />
  <button data-testid="entrar" type="submit" class="btn btn-primary">
    Entrar
  </button>
</form>
```

- Mesmo que o desenvolvedor altere a classe `btn-primary` ou a ordem das tags, o seletor **`[data-testid="email"]`** permanece intacto e o teste não quebra.
- Além de inspecionar manualmente pelo **DevTools (`F12`)**, você pode usar o **Selector Playground** nativo do Cypress (ícone de mira no topo do Test Runner) para capturar qualquer `data-testid` com um clique.

#### 3. Comandos Essenciais de Interação

- `cy.visit('/rota')`: Navega para uma página (utilizando a `baseUrl` configurada).
- `cy.get('seletor')`: Busca um ou mais elementos no DOM usando atributos resilientes (`[data-testid="..."]`) ou seletores CSS.
- `cy.contains('texto')`: Localiza um elemento que contenha um texto visível específico.
- `cy.type('texto')`: Digita um valor dentro de um campo de formulário (`<input>` ou `<textarea>`).
- `cy.click()`: Executa um clique no elemento selecionado.
- `cy.check()`: Marca uma caixa de seleção (_checkbox_).

---

**Exemplo 2.1: Tentativa de Login sem Cadastro (`cypress/e2e/login.cy.js`)**
Como o usuário ainda não está cadastrado no banco do ServeRest, o sistema exibe o alerta **`"Email e/ou senha inválidos"`**[cite: 6]. Validamos esse comportamento com `.should()`:

```javascript
describe("Funcionalidade: Login no Front ServeRest", () => {
  it("Deve exibir mensagem de erro ao tentar logar sem cadastro", () => {
    // Acessa [https://front.serverest.dev/login](https://front.serverest.dev/login)
    cy.visit("/login");

    // Preenche e-mail e senha usando seletores resilientes (data-testid)
    cy.get('[data-testid="email"]').type("fulano.inexistente@qa.com");
    cy.get('[data-testid="senha"]').type("teste123");

    // Clica no botão Entrar
    cy.get('[data-testid="entrar"]').click();

    // Valida o alerta de erro retornado pela aplicação
    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Email e/ou senha inválidos");
  });
});
```

**Exemplo 2.2: Fluxo Completo de Cadastro como Administrador (`cypress/e2e/cadastro.cy.js`)**
Para acessar a área logada, clicamos em **"Cadastre-se"**, preenchemos os dados (note que no cadastro o campo de senha usa `data-testid="password"`), marcamos o checkbox de administrador e validamos o redirecionamento para o painel **`Bem Vindo`**[cite: 7, 8]:

```javascript
describe("Funcionalidade: Cadastro de Administrador", () => {
  it("Deve cadastrar um novo administrador e acessar o painel", () => {
    cy.visit("/login");

    // Clica no link "Cadastre-se" pelo texto visível
    cy.contains("Cadastre-se").click();

    // Preenche o formulário de cadastro (/cadastrarusuarios)
    cy.get('[data-testid="nome"]').type("Alexandre da Silva");
    cy.get('[data-testid="email"]').type(`qa.${Date.now()}@gmail.com`);
    cy.get('[data-testid="password"]').type("123456");

    // Marca a opção "Cadastrar como administrador?"
    cy.get('[data-testid="checkbox"]').check();

    // Clica no botão Cadastrar
    cy.get('[data-testid="cadastrar"]').click();

    // Valida o redirecionamento e a saudação na Home Administrativa
    cy.url().should("include", "/admin/home");
    cy.contains("Bem Vindo Alexandre da Silva").should("be.visible");
  });
});
```

_(Dica: usamos `Date.now()` no e-mail para gerar um endereço único a cada execução e evitar o erro de e-mail já cadastrado!)_

---

#### 📝 Atividades Práticas — Módulo 2

Utilize o **Template Base** abaixo para estruturar seus arquivos de teste e implemente cada cenário proposto inspecionando os seletores `data-testid` no **Front ServeRest** (`https://front.serverest.dev`):

```javascript
// Template Base para as Atividades Práticas
describe("Funcionalidade: [Nome da Funcionalidade]", () => {
  beforeEach(() => {
    // 1. Acessar a rota inicial do cenário
  });

  it("Deve [descrever o comportamento esperado]", () => {
    // 2. Mapear e interagir com os elementos ([data-testid="..."])
    // 3. Validar o resultado esperado (.should / cy.contains / cy.url)
  });
});
```

- **Atividade 1 — Login com Credenciais Inválidas (`cypress/e2e/login-invalido.cy.js`):**
  - Acesse `/login`, preencha e-mail e senha não cadastrados, clique em Entrar e valide o alerta `"Email e/ou senha inválidos"`[cite: 6].
- **Atividade 2 — Cadastro de Usuário Comum / Não Administrador (`cypress/e2e/cadastro-comum.cy.js`):**
  - Acesse `/login`, navegue até `/cadastrarusuarios` via `cy.contains("Cadastre-se")`, preencha Nome, Email único (`Date.now()`) e Senha **sem marcar** o checkbox de administrador e valide se a URL redireciona para `/home` (área de compras).
- **Atividade 3 — Validação de Campos Obrigatórios no Cadastro (`cypress/e2e/cadastro-campos-obrigatorios.cy.js`):**
  - Acesse `/cadastrarusuarios`, clique diretamente no botão **Cadastrar** sem preencher nenhum campo e valide as mensagens de alerta obrigatórias exibidas na tela (`Nome é obrigatório`, `Email é obrigatório`, `Password é obrigatório`).
- **Atividade 4 — Navegação e Cadastro de Produto no Painel Admin (`cypress/e2e/cadastro-produto.cy.js`):**
  - Após cadastrar um administrador e acessar `/admin/home`, inspecione o botão **Cadastrar Produtos** (`[data-testid="cadastrarProdutos"]`), preencha **Nome**, **Preço**, **Descrição** e **Quantidade** (usando `Date.now()` no nome do produto para não duplicar) e valide se o produto aparece na listagem.

📹 **Assista às aulas práticas e demonstrações do Módulo 2:**

- **Parte 1 — Seletores Resilientes (`data-testid`), `baseUrl` e Login sem Cadastro:**
  <br>
  [![Sprint 08 | Módulo 02 (Parte 1): Seletores Resilientes (data-testid), baseUrl e Login no Cypress](https://img.youtube.com/vi/0YHoyMwdPXI/maxresdefault.jpg)](https://youtu.be/0YHoyMwdPXI)

- **Parte 2 — Fluxo Positivo de Cadastro de Administrador (`cadastro.cy.js`):**
  <br>
  [![Sprint 08 | Módulo 02 (Parte 2): Estrutura do Cypress (describe, beforeEach, it) e Cadastro no ServeRest](https://img.youtube.com/vi/Kki1BykkSU0/maxresdefault.jpg)](https://youtu.be/Kki1BykkSU0)

---

### 📖 Módulo 3: Assertions Implícitas e Explícitas (`should` e `expect`)

#### 1. Por que todo Teste Automatizado PRECISA de uma Assertion?

Um erro muito comum de quem começa na automação é escrever scripts que apenas abrem páginas, preenchem formulários e clicam em botões, **sem validar o resultado final**.

- **Sem assertion = Apenas automação de navegador (RPA):** Se você apenas executa `cy.visit()`, `cy.type()` e `cy.click()`, o Cypress vai marcar o teste como **verde (passed)** desde que os elementos existam na tela — **mesmo que o sistema exiba um erro 500, não salve os dados ou trave na mesma página**.
- **O perigo do Falso Positivo:** Um teste sem asserção gera uma falsa sensação de segurança. Em Engenharia de Qualidade, **não existe teste sem verificação entre Resultado Esperado e Resultado Obtido** (o _Then / Então_ do BDD).
- **O papel da Assertion:** É ela quem atua como o "juiz" do teste, garantindo que o comportamento real da aplicação corresponde exatamente à regra de negócio.

---

#### 2. Como o Cypress Valida Resultados?

O Cypress oferece duas formas principais de asserção (ambas baseadas na biblioteca **Chai**):

- **Assertions Implícitas (`.should()` e `.and()`):** São encadeadas diretamente após comandos como `cy.get()`, `cy.contains()` ou `cy.url()`. Elas possuem **retentativa automática (_retry-ability_)** até o tempo limite (_timeout_ padrão de 4 segundos) caso a tela ou uma requisição de API ainda esteja carregando.
  - _Exemplos:_ `.should("be.visible")`, `.should("contain", "Bem Vindo")`, `.should("have.value", "qa@teste.com")`, `.and("have.class", "alert-danger")`.
- **Assertions Explícitas (`expect()`):** Estilo BDD usado quando já temos um valor, atributo ou texto extraído dentro de uma função/variável JavaScript (via `.then()`) e queremos compará-lo diretamente.
  - _Exemplos:_ `expect(texto).to.equal("Email e/ou senha inválidos")`, `expect(status).to.eq(200)`.

---

#### 3. Boas Práticas vs. Más Práticas nas Assertions

| Critério                                | ❌ Má Prática (Evitar)                                                                                                  | ✅ Boa Prática (Aplicar)                                                                                                     |
| :-------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **Existência de validação**             | Deixar o `it` terminar apenas com `.click()`, sem nenhum `.should()` ou `expect()`.                                     | Finalizar todo cenário validando o impacto visual, textual ou de URL da ação.                                                |
| **Asserções genéricas demais**          | Validar apenas `cy.get(".alert").should("exist")` (o elemento pode existir oculto ou com outro texto).                  | Validar visibilidade e conteúdo exato: `cy.get(".alert").should("be.visible").and("contain", "Email e/ou senha inválidos")`. |
| **Dependência de tag HTML**             | Prender a asserção a tags estruturais que o Front-end pode trocar (ex.: `cy.get("h1").should("contain", "Bem Vindo")`). | Validar pelo texto visível ou `data-testid`: `cy.contains("Bem Vindo").should("be.visible")`.                                |
| **Uso de `expect()` fora do `.then()`** | Tentar extrair texto de forma síncrona (`const txt = cy.get(...)`) antes do comando rodar na fila.                      | Usar `expect()` dentro de `.then(($el) => { ... })` ou preferir `.should()`, que já tem _retry_ nativo.                      |

**Exemplo Comparativo na Prática:**

```javascript
// ❌ MÁ PRÁTICA: Teste sem assertion (falso positivo garantido!)
it("Login inválido - JEITO ERRADO", () => {
  cy.visit("/login");
  cy.get('[data-testid="email"]').type("invalido@qa.com");
  cy.get('[data-testid="senha"]').type("senhaErrada");
  cy.get('[data-testid="entrar"]').click();
  // Se o sistema quebrar ou não fizer nada, o Cypress dirá que PASSOU!
});

// ✅ BOA PRÁTICA: Validando comportamento, visibilidade e mensagem exata
it("Login inválido - JEITO CERTO", () => {
  cy.visit("/login");
  cy.get('[data-testid="email"]').type("invalido@qa.com");
  cy.get('[data-testid="senha"]').type("senhaErrada");
  cy.get('[data-testid="entrar"]').click();

  cy.get(".alert")
    .should("be.visible")
    .and("contain", "Email e/ou senha inválidos");
});
```

---

#### 4. Exemplo Prático Completo (`cypress/e2e/assertions-login.cy.js`)

```javascript
describe("Validações (Assertions) no Login — Front ServeRest", () => {
  beforeEach(() => {
    cy.visit("/login");
  });

  it("Deve exibir alerta de erro ao informar senha inválida (Assertion Implícita)", () => {
    cy.get('[data-testid="email"]').type("invalido@qa.com");
    cy.get('[data-testid="senha"]').type("senhaErrada");
    cy.get('[data-testid="entrar"]').click();

    // Assertion implícita com .should() e .and() (com retry automático)
    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Email e/ou senha inválidos");
  });

  it("Deve validar o texto exato do título da tela de Login (Assertion Explícita)", () => {
    cy.get("h1").then(($titulo) => {
      const textoTitulo = $titulo.text().trim();

      // Assertion explícita com expect() (estilo BDD Chai)
      expect(textoTitulo).to.equal("Login");
    });
  });
});
```

---

#### 📝 Atividades Práticas — Módulo 3

**Atividade 1 — Validação de Campos Obrigatórios no Login:**

1. Crie o arquivo `cypress/e2e/assertions-campos-obrigatorios.cy.js`.
2. Acesse `/login` e tente enviar o formulário com os campos em branco (clicando direto em `[data-testid="entrar"]`).
3. Utilize `.should("be.visible")` e `.and("contain", "Email é obrigatório")` (e também para `"Password é obrigatório"`) para validar as mensagens exibidas na tela.

**Atividade 2 — Validação de URL, Atributos de Input e Assertion Explícita:**

1. Na tela `/login`, digite um e-mail no campo `[data-testid="email"]` e valide com `.should("have.value", "seuemail@qa.com")` que o valor foi preenchido corretamente.
2. Clique em `"Cadastre-se"` e valide com `cy.url().should("include", "/cadastrarusuarios")` que o redirecionamento ocorreu com sucesso.
3. Na tela de cadastro, capture o título `"Cadastro"` usando `.then(($el) => { ... })` e valide com `expect($el.text().trim()).to.equal("Cadastro")`.

📹 **Assista à aula prática e demonstração do Módulo 3:**

- **Módulo 03 — Assertions Implícitas e Explícitas (`should` e `expect`):**
  <br>
  [![Sprint 08 | Módulo 03: Assertions Implícitas e Explícitas (should e expect) no Cypress](https://img.youtube.com/vi/ryOJlBby14s/maxresdefault.jpg)](https://youtu.be/ryOJlBby14s)

---

### 📖 Módulo 4: Organização, Clean Code e Reuso com Custom Commands

#### 1. Por que Reaproveitar Código é uma Boa Prática de Desenvolvimento?

Na engenharia de software e na automação de testes, **código de teste também é código de produção** e precisa seguir boas práticas de desenvolvimento. Um dos pilares fundamentais do **Clean Code** (Código Limpo) é o princípio **DRY (_Don't Repeat Yourself_ — "Não se repita")**:

- **O problema da repetição ("Ctrl+C / Ctrl+V"):** Imagine ter 20 cenários de teste (cadastrar produto, listar usuários, excluir item, editar perfil) e repetir as mesmas linhas de preenchimento de e-mail, senha e clique no botão Entrar em todos eles. Se amanhã o seletor `[data-testid="senha"]` mudar no Front-end, você terá que caçar e alterar **20 arquivos diferentes** — aumentando o risco de esquecer algum e gerar manutenção cara.
- **Manutenibilidade em ponto único:** Quando centralizamos um fluxo repetitivo em um único lugar, qualquer alteração de tela exige ajuste em **apenas 1 arquivo**, refletindo instantaneamente em toda a suíte.
- **Legibilidade e Foco na Regra de Negócio:** Testes limpos não devem poluir o bloco `it()` com detalhes técnicos de preenchimento de formulário repetitivo. Com comandos bem nomeados (como `cy.login(email, senha)`), qualquer pessoa — técnica ou de negócios — lê o teste e entende imediatamente o que está sendo validado.

---

#### 2. Como o Cypress Resolve Isso? (`Cypress.Commands.add`)

Para aplicar **Clean Code** e **DRY** na prática, o Cypress oferece nativamente os **Custom Commands** (Comandos Customizados), centralizados no arquivo **`cypress/support/commands.js`** (que é carregado automaticamente antes de qualquer arquivo `.cy.js`).

- **O que é:** Uma extensão da própria API do `cy` criada por você usando `Cypress.Commands.add("nomeDoComando", (parametros) => { ... })`.
- **Regra de Ouro (Single Responsibility):** O Custom Command executa apenas a **ação reutilizável** (ex.: preencher e enviar o login). As **assertions** (`should` / `expect`) continuam dentro de cada `it()`, porque cada teste valida um resultado esperado diferente (sucesso, senha inválida, campos obrigatórios, etc.).

---

#### 3. Exemplos Práticos: Antes vs. Depois

**Exemplo 4.1: Como Fazíamos Antes — Sem Custom Command (`cypress/e2e/login-sem-command.cy.js`)**
Veja como ficavam os testes usando o padrão `beforeEach(() => { cy.visit("/login"); })` que vimos nos módulos anteriores. Repare que, para cada cenário novo, precisamos repetir os mesmos comandos `cy.get(...)`:

```javascript
// Linha 1: Agrupa a suíte de testes de Login no Front ServeRest
describe("Funcionalidade: Login (Sem Custom Command)", () => {
  // Linha 2: Hook executado antes de cada cenário (it) para abrir a tela inicial
  beforeEach(() => {
    // Linha 3: Acessa a rota /login utilizando a baseUrl configurada
    cy.visit("/login");
  });

  // Linha 5: Cenário 1 — precisa digitar email, senha e clicar em entrar
  it("Deve exibir erro ao informar credenciais inválidas", () => {
    cy.get('[data-testid="email"]').type("invalido@qa.com");
    cy.get('[data-testid="senha"]').type("senhaErrada");
    cy.get('[data-testid="entrar"]').click();

    // Assertion validando a mensagem de erro
    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Email e/ou senha inválidos");
  });

  // Linha 15: Cenário 2 — repete EXATAMENTE os mesmos 3 comandos de interação!
  it("Deve exibir erro ao informar outro usuário inexistente", () => {
    cy.get('[data-testid="email"]').type("outro.usuario@qa.com");
    cy.get('[data-testid="senha"]').type("123456");
    cy.get('[data-testid="entrar"]').click();

    // Assertion validando a mensagem de erro
    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Email e/ou senha inválidos");
  });
});
```

---

**Exemplo 4.2: Criando o Custom Command `cy.login()` com Proteção `if` (`cypress/support/commands.js`)**

> 💡 **Por que usar `if (email)` e `if (senha)` dentro do Custom Command?**  
> No Cypress, o comando `.type("")` (com string vazia) **lança um erro nativo** (`cy.type() cannot accept an empty string`), pois o Cypress não permite digitar texto vazio em um input.  
> Ao envolver cada `.type()` em uma condicional **`if`**, garantimos que o comando `cy.login(email, senha)` continue recebendo sempre **2 parâmetros**, mas pule a digitação quando você precisar testar **campos obrigatórios em branco** (ex.: `cy.login("", "123456")` ou `cy.login("", "")`).

Abra o arquivo **`cypress/support/commands.js`** e crie o comando personalizado **`cy.login(email, senha)`**:

```javascript
// Linha 1: Registra o comando "login" no objeto global "cy",
//          recebendo dois parâmetros dinâmicos: "email" e "senha"
Cypress.Commands.add("login", (email, senha) => {
  // Linha 2: Só digita no campo de e-mail SE o parâmetro "email" não estiver vazio (evita erro no cy.type(""))
  if (email) {
    cy.get('[data-testid="email"]').type(email);
  }

  // Linha 7: Só digita no campo de senha SE o parâmetro "senha" não estiver vazio
  if (senha) {
    cy.get('[data-testid="senha"]').type(senha);
  }

  // Linha 12: Localiza o botão "Entrar" e dispara o clique independentemente dos campos preenchidos
  cy.get('[data-testid="entrar"]').click();
});
```

---

**Exemplo 4.3: Chamando o Custom Command no Teste e Validando as Assertions (`cypress/e2e/login-com-command.cy.js`)**
Agora veja como o arquivo de teste fica limpo, legível (**Clean Code**) e cobre tanto credenciais inválidas quanto **campos obrigatórios sem preencher** passando string vazia `""`:

```javascript
// Linha 1: Agrupa a suíte de testes de Login refatorada com Custom Command
describe("Funcionalidade: Login (Com Custom Command)", () => {
  // Linha 2: Hook executado automaticamente antes de cada caso de teste (it)
  beforeEach(() => {
    // Linha 3: Garante que todo cenário comece limpo na página /login
    cy.visit("/login");
  });

  // Linha 5: Cenário 1 — credenciais inválidas (ambos os parâmetros preenchidos)
  it("Deve exibir alerta de erro ao informar credenciais inválidas", () => {
    // Linha 6: Reutiliza o fluxo encapsulado em commands.js passando os dados por parâmetro
    cy.login("invalido@qa.com", "senhaErrada");

    // Linha 8: Assertion implícita validando que o alerta apareceu visível e com o texto esperado
    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Email e/ou senha inválidos");
  });

  // Linha 13: Cenário 2 — campo e-mail sem preencher (passando "" no 1º parâmetro)
  it("Deve exibir erro quando o campo E-mail não for preenchido", () => {
    // Linha 14: Passa string vazia "" no email (o "if" pula o .type()) e preenche apenas a senha
    cy.login("", "123456");

    // Linha 16: Assertion validando a mensagem de campo obrigatório
    cy.get(".alert").should("be.visible").and("contain", "Email é obrigatório");
  });

  // Linha 21: Cenário 3 — campo senha sem preencher (passando "" no 2º parâmetro)
  it("Deve exibir erro quando o campo Senha não for preenchido", () => {
    // Linha 22: Preenche apenas o email e passa string vazia "" na senha
    cy.login("qa@teste.com", "");

    // Linha 24: Assertion validando a mensagem de senha obrigatória
    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Password é obrigatório");
  });

  // Linha 29: Cenário 4 — ambos os campos em branco (passando "" nos 2 parâmetros)
  it("Deve exibir erros de obrigatoriedade ao clicar em Entrar com campos vazios", () => {
    // Linha 30: Não preenche nenhum dos dois campos e dispara o clique em Entrar
    cy.login("", "");

    // Linha 32: Valida as duas mensagens de obrigatoriedade na tela
    cy.get(".alert").should("be.visible").and("contain", "Email é obrigatório");

    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Password é obrigatório");
  });
});
```

---

#### 📝 Atividades Práticas — Módulo 4

**Atividade 1 — Custom Command de Cadastro de Usuário (`cy.cadastrarUsuario`):**

1. Abra o arquivo `cypress/support/commands.js` e crie um Custom Command chamado **`cy.cadastrarUsuario(nome, email, senha, isAdmin)`** utilizando **`if`** para cada campo (permitindo também cenários negativos com campos vazios!):
   - Acesse `/cadastrarusuarios` (ou clique em `cy.contains("Cadastre-se")`);
   - Use `if (nome)`, `if (email)` e `if (senha)` antes dos respectivos `.type(...)` em `[data-testid="nome"]`, `[data-testid="email"]` e `[data-testid="password"]`;
   - Verifique com `if (isAdmin)` se deve marcar o checkbox `[data-testid="checkbox"]` com `.check()`;
   - Clique em `[data-testid="cadastrar"]`.
2. Crie o arquivo **`cypress/e2e/cadastro-command.cy.js`** utilizando `beforeEach(() => { cy.visit("/login"); })`:
   - **Cenário 1 (Positivo):** chame `cy.cadastrarUsuario("Alexandre da Silva", \`qa.${Date.now()}@gmail.com\`, "123456", true)`e valide com`.should("be.visible")`a saudação`"Bem Vindo Alexandre da Silva"`e a URL`/admin/home`.
   - **Cenário 2 (Negativo — Nome em branco):** chame `cy.cadastrarUsuario("", \`qa.${Date.now()}@gmail.com\`, "123456", false)`e valide a mensagem`"Nome é obrigatório"`.

**Atividade 2 — Custom Command de Cadastro de Produto (`cy.cadastrarProduto`):**

1. No arquivo `cypress/support/commands.js`, crie um Custom Command chamado **`cy.cadastrarProduto(nome, preco, descricao, quantidade)`** (também protegendo os `.type(...)` com `if`) que clique em `[data-testid="cadastrarProdutos"]`, preencha os 4 campos da tela e clique no botão de salvar (`[data-testid="cadastarProdutos"]` — atenção à grafia do `data-testid` no HTML do Front ServeRest!).
2. Crie o arquivo **`cypress/e2e/produto-command.cy.js`** utilizando `beforeEach(() => { cy.visit("/login"); })`.
3. Dentro do `it(...)`, encadeie **`cy.cadastrarUsuario(...)`** (como administrador) e **`cy.cadastrarProduto(...)`** usando `Date.now()` no nome do produto, e valide com assertion que o produto cadastrado está visível na tabela de listagem (`cy.contains(nomeProduto).should("be.visible")`).

📹 **Assista à aula prática e demonstração do Módulo 4:**

- **Módulo 04 — Organização, Clean Code e Reuso com Custom Commands:**
  <br>
  [![Sprint 08 | Módulo 04: Clean Code e Reuso no Cypress com Custom Commands (Cypress.Commands.add)](https://img.youtube.com/vi/ef0gE--vGjA/maxresdefault.jpg)](https://youtu.be/ef0gE--vGjA)

---

### 📖 Módulo 5: Massa de Dados Estática com Fixtures e Dinâmica com `@faker-js/faker`

#### 1. Fundamentos de Gestão de Massa de Dados (_Test Data Management_)

Na engenharia de qualidade e automação de testes, **a qualidade da massa de dados determina a confiabilidade da suíte**. Um dos erros mais comuns em projetos iniciantes é misturar dados fixos (_hardcoded_) diretamente dentro dos scripts de teste, o que gera fragilidade, acoplamento e falhas intermitentes (_flaky tests_).

Para construir uma automação escalável e profissional, dividimos nossa estratégia de dados em duas abordagens complementares:

##### A) Dados Estáticos e Previsíveis — Fixtures (`cypress/fixtures/*.json`)

- **O que são:** Arquivos estruturados em formato **JSON** (_JavaScript Object Notation_) armazenados na pasta nativa `cypress/fixtures/`. Eles funcionam como uma fonte única da verdade (_Single Source of Truth_) para informações que **não mudam** entre as execuções.
- **Quando utilizar:**
  - Credenciais de usuários previamente cadastrados ou inválidos padrão;
  - Cenários negativos com campos vazios (`""`) ou formatos incorretos;
  - Textos de mensagens de sucesso, alerta ou validação esperadas pela regra de negócio (evitando _strings_ espalhadas pelos testes).
- **Como o Cypress carrega:** Através do comando assíncrono **`cy.fixture("nomeDoArquivo")`** (sem necessidade da extensão `.json`), que lê o arquivo e entrega o objeto JavaScript dentro de um bloco `.then((dados) => { ... })`.

##### B) Dados Dinâmicos e Únicos — Biblioteca `@faker-js/faker`

- **O que é:** Uma biblioteca JavaScript amplamente adotada no mercado para gerar dados sintéticos realistas (nomes completos, e-mails, senhas, preços, descrições, endereços, CPFs, etc.) a cada execução.
- **O Princípio da Idempotência na Automação:** Um teste automatizado deve ser **idempotente** — ou seja, capaz de ser executado 1, 10 ou 1.000 vezes seguidas em esteiras de CI/CD produzindo sempre o mesmo resultado, sem depender de limpeza manual de banco de dados. No **Front ServeRest**, tentar cadastrar o mesmo e-mail duas vezes gera o erro de regra de negócio `"Este email já está sendo usado"`. Com o `@faker-js/faker`, cada execução cria uma identidade única, eliminando colisões de dados.
- **Localização (_Locale_):** Ao importar `fakerPT_BR`, garantimos que nomes, sobrenomes e dados sigam o padrão brasileiro.

##### C) Encapsulamento e Clean Code nos Custom Commands

- **Separação de Responsabilidades:** Em vez de importar o Faker e declarar variáveis de massa dentro de cada arquivo `.cy.js`, centralizamos a geração de dados dentro dos **Custom Commands** (`cypress/support/commands.js`).
- **Flexibilidade com Objeto de Sobrescrita (`dados = {}`) e Operador `??` (_Nullish Coalescing_):**
  - Ao definir parâmetros como `dados = {}` e usar `dados.nome ?? faker.person.fullName()`, o comando gera valores aleatórios automaticamente quando chamado sem argumentos (`cy.cadastrarUsuario()`), mas **respeita exatamente o valor passado** quando precisamos testar uma exceção — inclusive strings vazias (`{ nome: "" }`), pois o operador `??` só substitui valores `null` ou `undefined` (diferente do operador `||`, que trataria `""` como falso).

**Instalação do `@faker-js/faker` como dependência de desenvolvimento:**

```bash
npm install @faker-js/faker --save-dev
```

---

#### 2. Exemplos Práticos Comentados Linha a Linha

**Exemplo 5.1: Criando a Fixture de Usuários (`cypress/fixtures/usuarios.json`)**
Centralize as massas estáticas e mensagens esperadas fora dos arquivos de teste:

```json
{
  "invalido": {
    "email": "invalido@qa.com",
    "senha": "senhaErrada",
    "mensagemErro": "Email e/ou senha inválidos"
  },
  "emailVazio": {
    "email": "",
    "senha": "123456",
    "mensagemErro": "Email é obrigatório"
  }
}
```

---

**Exemplo 5.2: Evoluindo `cypress/support/commands.js` com Proteção `if` e `@faker-js/faker`**

> 💡 **Por que utilizar `if` antes de `.type()`?**  
> No Cypress, executar `.type("")` com uma string vazia lança um erro nativo (`cy.type() cannot accept an empty string`). Ao proteger cada `.type()` com `if`, permitimos testar campos obrigatórios em branco (`""`) sem quebrar o comando.

```javascript
// Linha 1: Importa o Faker em Português do Brasil uma única vez no commands.js
import { fakerPT_BR as faker } from "@faker-js/faker";

// Linha 4: Custom Command de Login evoluído com proteção "if" para campos vazios
Cypress.Commands.add("login", (email, senha) => {
  if (email) {
    cy.get('[data-testid="email"]').type(email);
  }
  if (senha) {
    cy.get('[data-testid="senha"]').type(senha);
  }
  cy.get('[data-testid="entrar"]').click();
});

// Linha 16: Custom Command de Cadastro com massa dinâmica via Faker e opção de sobrescrita
Cypress.Commands.add("cadastrarUsuario", (dados = {}) => {
  // Gera valores únicos via Faker por padrão, mas permite sobrescrever qualquer campo
  const nome = dados.nome ?? faker.person.fullName();
  const email = dados.email ?? faker.internet.email();
  const senha = dados.senha ?? faker.internet.password({ length: 8 });
  const isAdmin = dados.isAdmin ?? true;

  cy.contains("Cadastre-se").click();

  if (nome) {
    cy.get('[data-testid="nome"]').type(nome);
  }
  if (email) {
    cy.get('[data-testid="email"]').type(email);
  }
  if (senha) {
    cy.get('[data-testid="password"]').type(senha);
  }
  if (isAdmin) {
    cy.get('[data-testid="checkbox"]').check();
  }

  cy.get('[data-testid="cadastrar"]').click();
});
```

---

**Exemplo 5.3: Utilizando Fixtures e `cy.login()` no Teste (`cypress/e2e/login-fixture.cy.js`)**

```javascript
// Linha 1: Suíte de testes de Login utilizando Fixture e Custom Command
describe("Funcionalidade: Login com Fixtures — Front ServeRest", () => {
  beforeEach(() => {
    cy.visit("/login");
  });

  it("Deve exibir erro ao informar credenciais inválidas da Fixture", () => {
    cy.fixture("usuarios").then((dados) => {
      cy.login(dados.invalido.email, dados.invalido.senha);

      cy.get(".alert")
        .should("be.visible")
        .and("contain", dados.invalido.mensagemErro);
    });
  });

  it("Deve exibir erro quando o campo E-mail não for preenchido", () => {
    cy.fixture("usuarios").then((dados) => {
      cy.login(dados.emailVazio.email, dados.emailVazio.senha);

      cy.get(".alert")
        .should("be.visible")
        .and("contain", dados.emailVazio.mensagemErro);
    });
  });
});
```

---

**Exemplo 5.4: Cadastro Dinâmico Chamando o Custom Command com Faker (`cypress/e2e/cadastro-faker.cy.js`)**

```javascript
// Linha 1: Suíte de testes de Cadastro com massa dinâmica encapsulada no Custom Command
describe("Funcionalidade: Cadastro Dinâmico com Faker — Front ServeRest", () => {
  beforeEach(() => {
    cy.visit("/login");
  });

  it("Deve cadastrar um novo usuário administrador com massa gerada pelo Faker", () => {
    // Gera nome, e-mail e senha únicos automaticamente nos bastidores
    cy.cadastrarUsuario();

    cy.get(".alert")
      .should("be.visible")
      .and("contain", "Cadastro realizado com sucesso");

    cy.url().should("include", "/admin/home");
  });

  it("Deve exibir erro ao tentar cadastrar usuário sem preencher o Nome", () => {
    // Sobrescreve apenas o nome como vazio "" e mantém e-mail e senha dinâmicos via Faker
    cy.cadastrarUsuario({ nome: "" });

    cy.get(".alert").should("be.visible").and("contain", "Nome é obrigatório");
  });
});
```

---

#### 📝 Atividades Práticas — Módulo 5

**Atividade 1 — Cenário de Senha Vazia com Fixture (`usuarios.json` + `cy.login`):**

1. Abra o arquivo **`cypress/fixtures/usuarios.json`** e adicione um terceiro bloco chamado **`"senhaVazia"`**, contendo `"email": "qa@teste.com"`, `"senha": ""` e `"mensagemErro": "Password é obrigatório"`.
2. No arquivo **`cypress/e2e/login-fixture.cy.js`**, crie um terceiro cenário **`it(...)`** que carregue a fixture com `cy.fixture("usuarios")`, chame **`cy.login(dados.senhaVazia.email, dados.senhaVazia.senha)`** e valide a mensagem de erro utilizando **`dados.senhaVazia.mensagemErro`**.

**Atividade 2 — Cadastro Dinâmico de Usuário Comum e Produto Encadeados:**

1. No arquivo **`cypress/e2e/cadastro-faker.cy.js`**, crie um cenário chamando **`cy.cadastrarUsuario({ isAdmin: false })`** (para cadastrar como usuário comum) e valide a mensagem `"Cadastro realizado com sucesso"` e o redirecionamento para `/home`.
2. No arquivo **`cypress/support/commands.js`**, crie o comando **`cy.cadastrarProduto(dados = {})`** utilizando `faker.commerce.productName()`, `faker.commerce.price({ min: 50, max: 500, dec: 0 })`, `faker.commerce.productDescription()` e `faker.number.int({ min: 1, max: 50 }).toString()` (lembrando do seletor `[data-testid="cadastarProdutos"]` no botão salvar). Crie um teste encadeando `cy.cadastrarUsuario()` e `cy.cadastrarProduto()` validando o redirecionamento para `/admin/listarprodutos`.

📹 **Assista às aulas práticas e demonstrações do Módulo 5:**

- **Módulo 05 (Parte 1) — Massa de Dados Estática com Fixtures (`cy.fixture`) e Evolução do `cy.login()`:**
  <br>
  [![Sprint 08 | Módulo 05 (Parte 1): Massa de Dados Estática com Fixtures (cy.fixture) e Evolução do cy.login()](https://img.youtube.com/vi/eToPO3Kl_zc/maxresdefault.jpg)](https://youtu.be/eToPO3Kl_zc)

- **Módulo 05 (Parte 2) — Massa de Dados Dinâmica com `@faker-js/faker` nos Custom Commands:**
  <br>
  [![Sprint 08 | Módulo 05 (Parte 2): Massa de Dados Dinâmica com @faker-js/faker nos Custom Commands (Clean Code)](https://img.youtube.com/vi/h634aO2JNgA/maxresdefault.jpg)](https://youtu.be/h634aO2JNgA)

---

### 📖 Módulo 6: Execução Headless e Relatórios Profissionais com Allure Report

#### 1. A Importância de um Relatório de Testes e Por que o Allure é Referência no Mercado?

Na engenharia de qualidade moderna, **um teste automatizado que roda apenas na máquina do QA não gera visibilidade para o time**. Quando uma suíte cresce para dezenas ou centenas de cenários executados em esteiras de **CI/CD** (GitHub Actions, Jenkins, Azure DevOps, GitLab CI), os logs de texto puro no terminal se tornam difíceis de interpretar — especialmente para Product Owners, Tech Leads e desenvolvedores.

É nesse cenário que um relatório estruturado se torna indispensável:

- **Visibilidade e Rastreabilidade:** Traduz execuções técnicas em métricas claras de negócio (taxa de aprovação, falhas por funcionalidade, tempo médio de execução e histórico de regressão).
- **Diagnóstico Rápido de Falhas (Triagem):** Permite identificar em segundos se uma quebra ocorreu por bug real na aplicação, instabilidade de ambiente ou falha no próprio script — exibindo _stack trace_ detalhado, passos executados e **screenshots/vídeos automáticos** no exato momento do erro.
- **Por que escolher o Allure Report?**
  - É **open-source**, gratuito e amplamente adotado pelas principais empresas de tecnologia do mundo;
  - Possui interface web interativa e moderna, organizando os testes por **Suítes (`describe`)**, **Comportamentos** e **Gráficos de Tendência**;
  - Integra-se nativamente com o Cypress moderno através do adaptador oficial **`allure-cypress`**, sem depender de plugins legados abandonados.

---

#### 2. Execução em Modo Headless (`npx cypress run`) vs. Modo Interativo (`npx cypress open`)

Até o Módulo 5, utilizamos o comando `npx cypress open` para abrir a interface gráfica do Test Runner e acompanhar os testes visualmente durante o desenvolvimento. Porém, em servidores de integração contínua (CI/CD) ou na geração de relatórios em lote, utilizamos o **Modo Headless**:

- **O que é o Modo Headless?** É a execução completa dos testes pelo terminal **sem abrir a janela visual do navegador** (o navegador roda em segundo plano).
- **Principais Vantagens:**
  - **Velocidade:** Consome muito menos memória RAM e CPU, executando toda a suíte significativamente mais rápido;
  - **Automação em Esteiras (CI/CD):** Permite rodar os testes automaticamente a cada _Pull Request_ ou _deploy_ em servidores Linux sem interface gráfica;
  - **Evidências Automáticas:** Ao rodar via `npx cypress run`, o Cypress captura automaticamente **screenshots** de qualquer teste que falhar (`cypress/screenshots/`) — evidências que o Allure anexa diretamente dentro do relatório!

---

#### 3. Instalação e Configuração Passo a Passo do Allure Report

> ⚠️ **Pré-requisito obrigatório:** O gerador visual do Allure exige o **Java (JDK 8 ou superior)** instalado na máquina para compilar o relatório HTML. Você pode verificar no terminal digitando `java -version`.  
> 📄 **Material de Apoio:** [Baixar Guia de Instalação do Java (JDK) para Allure Report (PDF)](<./Guia%20de%20Instala%C3%A7%C3%A3o%20do%20Java%20(JDK)%20para%20Allure%20Report.pdf>)

**Passo 1 — Instalar os pacotes do Allure no projeto:**
No terminal integrado do VS Code, instale o adaptador oficial do Cypress (`allure-cypress`) e a ferramenta de linha de comando (`allure-commandline`) como dependências de desenvolvimento:

```bash
npm install allure-cypress allure-commandline --save-dev
```

---

**Passo 2 — Configurar o `cypress.config.js` (Eventos de Node):**
Abra o arquivo **`cypress.config.js`** na raiz do projeto, importe o `allureCypress` e registre-o dentro da função `setupNodeEvents`:

```javascript
// Linha 1: Importa a função defineConfig nativa do Cypress
const { defineConfig } = require("cypress");
// Linha 2: Importa o plugin oficial do Allure para Cypress
const { allureCypress } = require("allure-cypress/reporter");

module.exports = defineConfig({
  e2e: {
    // Linha 7: Mantém a baseUrl do Front ServeRest configurada nos módulos anteriores
    baseUrl: "[https://front.serverest.dev](https://front.serverest.dev)",

    // Linha 10: Configura os eventos de Node para capturar os resultados de cada teste
    setupNodeEvents(on, config) {
      // Linha 12: Inicializa o Allure Report salvando os dados brutos na pasta "allure-results"
      allureCypress(on, config, {
        resultsDir: "allure-results",
      });
      return config;
    },
  },
});
```

---

**Passo 3 — Importar o Allure no `cypress/support/e2e.js`:**
Abra o arquivo **`cypress/support/e2e.js`** (que é carregado automaticamente antes de todas as suítes) e adicione a importação do Allure para que cada comando do Cypress (`cy.visit`, `cy.login`, `cy.get`, `.should`) seja registrado como um passo detalhado no relatório:

```javascript
// Linha 1: Importa os Custom Commands criados nos Módulos 4 e 5
import "./commands";

// Linha 4: Habilita a coleta de passos, logs e screenshots pelo Allure Report
import "allure-cypress";
```

---

**Passo 4 — Configurar Scripts no `package.json` e Ignorar Pastas no `.gitignore`:**

1. No arquivo **`.gitignore`**, adicione as pastas geradas automaticamente para não subir arquivos temporários ao GitHub:
   ```text
   allure-results/
   allure-report/
   cypress/screenshots/
   cypress/videos/
   ```
2. No arquivo **`package.json`**, adicione os atalhos dentro de `"scripts"` para facilitar a execução:
   ```json
   "scripts": {
     "cy:open": "cypress open",
     "cy:run": "cypress run",
     "allure:generate": "allure generate allure-results --clean -o allure-report",
     "allure:open": "allure open allure-report"
   }
   ```

---

**Passo 5 — Executar em Modo Headless e Gerar o Relatório Visual:**
Com tudo configurado, basta rodar os 3 comandos em sequência no terminal:

```bash
# 1. Executa toda a suíte em modo Headless e gera os dados brutos em allure-results/
npm run cy:run

# 2. Compila os dados brutos em um relatório HTML interativo em allure-report/
npm run allure:generate

# 3. Abre o dashboard do Allure Report automaticamente no navegador
npm run allure:open
```

---

#### 📝 Atividades Práticas — Módulo 6

**Atividade 1 — Configuração e Geração do Primeiro Relatório:**

1. Instale as dependências `allure-cypress` e `allure-commandline` no seu projeto.
2. Configure o **`cypress.config.js`**, o **`cypress/support/e2e.js`** e os scripts no **`package.json`**.
3. Execute toda a suíte em modo Headless (`npm run cy:run`), gere o relatório (`npm run allure:generate`) e abra no navegador (`npm run allure:open`), explorando as abas **Overview**, **Suites** e **Graphs**.

**Atividade 2 — Validando Evidência de Falha (Screenshot Automático no Allure):**

1. Propositalmente, altere uma mensagem esperada em um dos testes (por exemplo, trocando `"Email e/ou senha inválidos"` por `"Mensagem incorreta"`).
2. Rode `npm run cy:run` no terminal e gere novamente o relatório (`npm run allure:generate` + `npm run allure:open`).
3. Abra o teste que falhou dentro da aba **Suites** do Allure Report, verifique o **log de erro** e a **captura de tela (Screenshot)** anexada automaticamente no passo da falha, e depois corrija o teste para deixar 100% verde novamente.

📹 **Assista à aula prática e demonstração do Módulo 6:**

- **Módulo 06 — Execução Headless e Relatórios Profissionais com Allure Report:**
  <br>
  [![Sprint 08 | Módulo 06: Execução Headless (npx cypress run) e Relatórios Profissionais com Allure Report](https://img.youtube.com/vi/25lbWzFn07o/maxresdefault.jpg)](https://youtu.be/25lbWzFn07o)

  ***

### 🏆 Módulo 7: Projeto Final — Suíte E2E Automatizada do Front ServeRest com Cypress

📹 **Assista ao vídeo de explicação do Projeto Final (Módulo 7):**
<br>
[![Sprint 08 | Módulo 07 (Projeto Final): Suíte E2E Automatizada do Front ServeRest com Cypress 16.5 e Allure Report](https://img.youtube.com/vi/2envqbKs4oY/maxresdefault.jpg)](https://youtu.be/2envqbKs4oY)

---

#### 🎯 Objetivo do Projeto

Consolidar todos os pilares da **Sprint 08** criando um repositório de portfólio profissional com uma suíte completa de testes E2E automatizados em Cypress para os fluxos de **Login** e **Cadastro de Usuários** do **Front ServeRest** (`https://front.serverest.dev/login`), aplicando:

- Seletores resilientes (`data-testid`);
- _Assertions_ implícitas e explícitas (`should`, `and`, `expect`);
- Reaproveitamento de código com **Custom Commands** e proteção `if` contra `cy.type("")`;
- Massas estáticas com **Fixtures** (`cypress/fixtures/*.json`);
- Massas dinâmicas e idempotentes com **`@faker-js/faker`** (`dados = {}` e operador `??`);
- Execução **Headless** (`npx cypress run`) e relatório profissional com **Allure Report**.

---

#### 🗺️ Mapeamento de Cenários (O Que Deve Ser Automatizado)

Abaixo está o mapeamento completo dos cenários de **Login** e **Cadastro de Usuários** da tela `https://front.serverest.dev/login`. Os itens com ⭐ são os **cenários obrigatórios** da entrega; os demais ficam como desafio extra para enriquecer o portfólio:

##### 1. Fluxo de Login (`cypress/e2e/login.cy.js`)

| ID            | Cenário                                | Tipo      | Dica de Implementação                                                                                                                                         |
| :------------ | :------------------------------------- | :-------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **LOG-01** ⭐ | Login com credenciais inválidas        | Negativo  | Use `cy.fixture("usuarios")` + `cy.login(email, senha)` e valide o alerta `"Email e/ou senha inválidos"`.                                                     |
| **LOG-02** ⭐ | Login com campo E-mail vazio           | Negativo  | Use `cy.login("", "123456")` (proteção `if`) e valide `"Email é obrigatório"`.                                                                                |
| **LOG-03** ⭐ | Login com campo Senha vazio            | Negativo  | Use `cy.login("qa@teste.com", "")` e valide `"Password é obrigatório"`.                                                                                       |
| **LOG-04** ⭐ | Login com usuário Administrador válido | Positivo  | Cadastre um usuário admin via `cy.cadastrarUsuario()` (ou via API/pré-requisito), faça login com `cy.login()` e valide o redirecionamento para `/admin/home`. |
| **LOG-05**    | Login com usuário Comum válido         | Positivo  | Mesmo fluxo do LOG-04 com `{ isAdmin: false }`, validando o redirecionamento para `/home`.                                                                    |
| **LOG-06**    | Navegação para tela de Cadastro        | Navegação | Clique em `"Cadastre-se"` e valide a URL `/cadastrarusuarios`.                                                                                                |

##### 2. Fluxo de Cadastro de Usuários (`cypress/e2e/cadastro-usuarios.cy.js`)

| ID            | Cenário                                | Tipo     | Dica de Implementação                                                                                                                       |
| :------------ | :------------------------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| **CAD-01** ⭐ | Cadastro de novo usuário Administrador | Positivo | Chame `cy.cadastrarUsuario()` (Faker gera tudo nos bastidores), valide `"Cadastro realizado com sucesso"` e URL `/admin/home`.              |
| **CAD-02** ⭐ | Cadastro de novo usuário Comum         | Positivo | Chame `cy.cadastrarUsuario({ isAdmin: false })`, valide `"Cadastro realizado com sucesso"` e URL `/home`.                                   |
| **CAD-03** ⭐ | Cadastro sem preencher Nome            | Negativo | Chame `cy.cadastrarUsuario({ nome: "" })` e valide `"Nome é obrigatório"`.                                                                  |
| **CAD-04** ⭐ | Cadastro sem preencher E-mail          | Negativo | Chame `cy.cadastrarUsuario({ email: "" })` e valide `"Email é obrigatório"`.                                                                |
| **CAD-05** ⭐ | Cadastro sem preencher Senha           | Negativo | Chame `cy.cadastrarUsuario({ senha: "" })` e valide `"Password é obrigatório"`.                                                             |
| **CAD-06**    | Cadastro com e-mail já existente       | Negativo | Cadastre um usuário com e-mail salvo em variável, tente cadastrar novamente com o mesmo e-mail e valide `"Este email já está sendo usado"`. |

---

#### 📂 Estrutura Esperada do Repositório

Nome sugerido do repositório: **`sprint-08-cypress-e2e`**

```text
sprint-08-cypress-e2e/
├── .gitignore
├── README.md
├── package.json
├── cypress.config.js
└── cypress/
    ├── e2e/
    │   ├── login.cy.js
    │   └── cadastro-usuarios.cy.js
    ├── fixtures/
    │   └── usuarios.json
    └── support/
        ├── commands.js
        └── e2e.js
```

---

#### 🛠️ Passo a Passo para Construir o Projeto

##### Passo 1: Criar o Repositório e a Branch

1. No GitHub, crie um repositório público chamado **`sprint-08-cypress-e2e`**.
2. Clone o repositório localmente e crie sua branch de trabalho:
   ```bash
   git clone [https://github.com/SEU-USUARIO/sprint-08-cypress-e2e.git](https://github.com/SEU-USUARIO/sprint-08-cypress-e2e.git)
   cd sprint-08-cypress-e2e
   git checkout -b feat/suite-e2e-serverest
   ```

##### Passo 2: Inicializar o Projeto e Instalar as Dependências

No terminal integrado do VS Code, execute os comandos abaixo em sequência (todos como dependências de desenvolvimento `--save-dev`):

```bash
# 1. Inicializa o package.json
npm init -y

# 2. Instala o Cypress na versão 16.5 (a mesma utilizada em toda a Sprint 08)
npm install cypress@16.5.0 --save-dev

# 3. Instala o @faker-js/faker para geração de massas dinâmicas e idempotentes
npm install @faker-js/faker --save-dev

# 4. Instala o Allure Report (adaptador oficial do Cypress + CLI)
npm install allure-cypress allure-commandline --save-dev
```

##### Passo 3: Configurar o `.gitignore`

Crie ou edite o arquivo **`.gitignore`** na raiz do projeto para não versionar dependências pesadas nem arquivos temporários:

```text
node_modules/
allure-results/
allure-report/
cypress/screenshots/
cypress/videos/
.env
```

##### Passo 4: Configurar `cypress.config.js`, `e2e.js` e `package.json`

1. Em **`cypress.config.js`**, configure a `baseUrl` e o plugin do Allure:

   ```javascript
   const { defineConfig } = require("cypress");
   const { allureCypress } = require("allure-cypress/reporter");

   module.exports = defineConfig({
     e2e: {
       baseUrl: "[https://front.serverest.dev](https://front.serverest.dev)",
       setupNodeEvents(on, config) {
         allureCypress(on, config, { resultsDir: "allure-results" });
         return config;
       },
     },
   });
   ```

2. Em **`cypress/support/e2e.js`**, garanta as importações:
   ```javascript
   import "./commands";
   import "allure-cypress";
   ```
3. Em **`package.json`**, adicione os atalhos dentro de `"scripts"`:
   ```json
   "scripts": {
     "cy:open": "cypress open",
     "cy:run": "cypress run",
     "allure:generate": "allure generate allure-results --clean -o allure-report",
     "allure:open": "allure open allure-report"
   }
   ```

##### Passo 5: Reaproveitamento de Código (Custom Commands + Fixtures)

1. Em **`cypress/fixtures/usuarios.json`**, centralize as massas estáticas e mensagens de erro (`invalido`, `emailVazio`, `senhaVazia`).
2. Em **`cypress/support/commands.js`**, encapsule os comandos **`cy.login(email, senha)`** e **`cy.cadastrarUsuario(dados = {})`** com `fakerPT_BR`, operador `??` e proteção `if` em cada campo.
3. Implemente os cenários mapeados nos arquivos **`cypress/e2e/login.cy.js`** e **`cypress/e2e/cadastro-usuarios.cy.js`**.

##### Passo 6: Executar em Modo Headless e Gerar o Allure Report

```bash
# 1. Executa toda a suíte em modo Headless
npm run cy:run

# 2. Compila o relatório HTML do Allure
npm run allure:generate

# 3. Abre o dashboard interativo no navegador
npm run allure:open
```

##### Passo 7: Commit, Pull Request e Merge no Seu Repositório

```bash
# Verifica os arquivos alterados (confira se node_modules e allure-results NÃO aparecem!)
git status

# Adiciona, realiza o commit e envia sua branch para o GitHub
git add .
git commit -m "feat: implementa suite E2E de login e cadastro com Cypress e Allure"
git push -u origin feat/suite-e2e-serverest
```

No GitHub, abra um **Pull Request** da branch `feat/suite-e2e-serverest` para a `main`, revise suas alterações e realize o **Merge**.

---

#### 📄 Template Pronto de `README.md` para o Seu Repositório

Copie e cole o modelo abaixo no `README.md` do seu projeto **`sprint-08-cypress-e2e`**, ajustando os seus dados:

````markdown
# 🧪 Automação de Testes E2E — Front ServeRest com Cypress

Suíte de testes automatizados End-to-End (E2E) desenvolvida como Projeto Final da **Sprint 08 da Trilha QA Academy**, cobrindo os fluxos de **Login** e **Cadastro de Usuários** da aplicação [Front ServeRest](https://front.serverest.dev/).

## 🛠️ Tecnologias Utilizadas

- [Cypress](https://www.cypress.io/) — Framework de automação E2E
- [@faker-js/faker](https://fakerjs.dev/) — Geração de massa de dados dinâmica e idempotente
- [Allure Report](https://allurereport.org/) — Relatórios interativos de execução
- JavaScript / Node.js

## 📂 Estrutura do Projeto

- `cypress/e2e/` — Specs de teste (`login.cy.js` e `cadastro-usuarios.cy.js`)
- `cypress/fixtures/` — Massas de dados estáticas (`usuarios.json`)
- `cypress/support/commands.js` — Custom Commands reutilizáveis (`cy.login` e `cy.cadastrarUsuario`)

## ✅ Cenários Automatizados

- **Login:** credenciais inválidas, e-mail vazio, senha vazia e login de administrador válido.
- **Cadastro:** cadastro de administrador, usuário comum e validação de campos obrigatórios (nome, e-mail e senha).

## 🚀 Como Executar o Projeto

1. Clone o repositório e instale as dependências:
   ```bash
   git clone [https://github.com/SEU-USUARIO/sprint-08-cypress-e2e.git](https://github.com/SEU-USUARIO/sprint-08-cypress-e2e.git)
   cd sprint-08-cypress-e2e
   npm install
   ```
2. Execute os testes:
   - **Modo Interativo:** `npm run cy:open`
   - **Modo Headless:** `npm run cy:run`
3. Gere e visualize o relatório Allure (requer Java JDK 8+):
   ```bash
   npm run allure:generate
   npm run allure:open
   ```

## 👨‍💻 Autor

Desenvolvido por **[Seu Nome]** — [LinkedIn](https://www.linkedin.com/in/SEU-LINKEDIN/)
````

---

#### 🚫 Checklist Rápida Antes de Entregar (Boas Práticas)

- [ ] Nenhum `it.only` ou `cy.wait(5000)` fixo esquecido nos testes;
- [ ] Pastas `node_modules/`, `allure-results/`, `allure-report/`, `cypress/screenshots/` e `cypress/videos/` ignoradas no `.gitignore`;
- [ ] Todos os testes passando em modo Headless (`npm run cy:run`);
- [ ] `README.md` preenchido com instruções claras de execução.

---

#### 🚀 Como Enviar seu Projeto para Aprovação

Após concluir o **Merge** do seu Pull Request na branch `main`, registre a entrega oficial do seu projeto:

1. Acesse a aba **Issues** do repositório oficial da Trilha QA Academy:  
   👉 **[Enviar Projeto na Aba Issues](https://github.com/AlexandreTI-AUT/trilha-qa-academy/issues)**
2. Clique no botão **`New issue`**.
3. Preencha o título seguindo o padrão:  
   `[Entrega Sprint 08] Projeto Cypress E2E - Seu Nome Completo`
4. Na descrição, informe o link do seu repositório público (`sprint-08-cypress-e2e`) e o link do Pull Request mergeado na `main` (opcional: adicione um print do terminal com `All specs passed!` ou do dashboard do Allure Report), depois clique em **`Submit new issue`**.
