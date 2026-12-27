![Banner Trilha QA Academy](../../assets/images/banner-site.jpg)

# 🚀 Sprint 09 — Automação de API com Cypress (ServeRest)

Bem-vindo à **Sprint 09** da **Trilha QA Academy**!  
Nesta sprint, vamos automatizar o **CRUD completo de Usuários** (`POST`, `GET`, `PUT` e `DELETE`) da API pública **ServeRest** usando **Cypress** (`cy.request`), aplicando as boas práticas da Sprint 08: **`@faker-js/faker`**, **Fixtures**, **Custom Commands**, execução **Headless**, **Allure Report** e entrega profissional via **GitHub Issues**.

---

## 🎯 Informações Gerais

- **Aplicação Alvo (API):** `https://serverest.dev`
- **Documentação Swagger:** [https://serverest.dev/swagger?lang=en](https://serverest.dev/swagger?lang=en)
- **Repositório do Projeto Final:** `sprint-09-cypress-api`
- **Tecnologias:** Cypress (`cy.request`), `@faker-js/faker`, Allure Report (`allure-cypress` + `allure-commandline`), Node.js, Git & GitHub.

---

## 📘 Módulo 01: Fundamentos de Automação de API e `cy.request()`

### 🎯 Objetivo

Entender a diferença entre testes E2E (UI) e testes de API, conhecer as opções do comando `cy.request()` conforme a documentação oficial do Cypress, explorar os endpoints de `/usuarios` no Swagger do ServeRest e realizar as primeiras requisições `GET /usuarios` com Cypress.

### 📖 Conceito Teórico

Enquanto nos testes **E2E (UI)** o Cypress interage com botões e campos da tela (`cy.visit`, `cy.get`, `cy.click`), nos testes de **API** ele envia requisições HTTP diretamente para o servidor usando **`cy.request()`** — o que torna a suíte muito mais rápida, estável e independente da interface gráfica.

Um detalhe essencial ao testar cenários negativos (como `400` ou `404`) é usar **`failOnStatusCode: false`**. Sem essa opção, o Cypress falha o teste automaticamente sempre que a API retorna qualquer status fora da faixa `2xx`/`3xx`.

---

### 🧰 Referência de API: `cy.request()` (Documentação Oficial)

#### 1. Formas de Sintaxe

- **`cy.request(url)`** — faz um `GET` simples direto na URL.
- **`cy.request(url, body)`** — envia um `POST` (por padrão quando há `body`) com o payload.
- **`cy.request(method, url, body)`** — forma resumida informando verbo HTTP, URL e corpo.
- **`cy.request(options)`** — **forma recomendada** em projetos profissionais, passando um objeto completo de configuração.

#### 2. Principais Opções (`options`) do `cy.request()`

| Opção                          | Tipo / Padrão       | Para que serve nos testes de API                                                              |
| :----------------------------- | :------------------ | :-------------------------------------------------------------------------------------------- |
| **`method`**                   | `String` (`"GET"`)  | Define o verbo HTTP: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, etc.                    |
| **`url`**                      | `String`            | Endpoint (concatenado com a `baseUrl` do `cypress.config.js`) ou URL completa.                |
| **`body`**                     | `Object` / `String` | Payload (JSON) enviado em requisições `POST`, `PUT` ou `PATCH`.                               |
| **`qs`**                       | `Object`            | _Query String Parameters_ (ex.: `qs: { administrador: "true" }` gera `?administrador=true`).  |
| **`headers`**                  | `Object`            | Cabeçalhos HTTP (ex.: `Authorization: "Bearer token"`, `Content-Type: "application/json"`).   |
| **`auth`**                     | `Object`            | Autenticação HTTP (ex.: `{ bearer: token }` ou `{ user, pass }`).                             |
| **`failOnStatusCode`**         | `Boolean` (`true`)  | Se `false`, permite validar status de erro (`4xx`/`5xx`) sem quebrar o teste automaticamente. |
| **`timeout`**                  | `Number` (`30000`)  | Tempo máximo de espera pela resposta (em milissegundos).                                      |
| **`form`**                     | `Boolean` (`false`) | Envia o `body` no formato `application/x-www-form-urlencoded` quando `true`.                  |
| **`followRedirect`**           | `Boolean` (`true`)  | Define se o Cypress deve seguir redirecionamentos (`3xx`) automaticamente.                    |
| **`retryOnStatusCodeFailure`** | `Boolean` (`false`) | Permite tentar novamente a requisição caso receba erro `4xx`/`5xx`.                           |
| **`retryOnNetworkFailure`**    | `Boolean` (`true`)  | Tenta novamente automaticamente em falhas de rede transitórias.                               |
| **`log`**                      | `Boolean` (`true`)  | Exibe ou oculta a requisição no Command Log do Cypress.                                       |

#### 3. Propriedades do Objeto `response`

| Propriedade                   | Tipo                          | O que podemos validar                                                           |
| :---------------------------- | :---------------------------- | :------------------------------------------------------------------------------ |
| **`response.status`**         | `Number`                      | Código HTTP retornado (ex.: `200`, `201`, `400`, `401`, `404`).                 |
| **`response.statusText`**     | `String`                      | Texto do status HTTP (ex.: `"OK"`, `"Created"`, `"Bad Request"`).               |
| **`response.body`**           | `Object` / `Array` / `String` | Corpo da resposta JSON devolvido pela API.                                      |
| **`response.headers`**        | `Object`                      | Cabeçalhos da resposta (ex.: `response.headers["content-type"]`).               |
| **`response.duration`**       | `Number`                      | Tempo total de resposta da requisição em milissegundos (ótimo para SLA básico). |
| **`response.isOkStatusCode`** | `Boolean`                     | `true` se o status estiver na faixa `2xx` ou `3xx`.                             |

#### 4. Asserções (Chai) mais usadas em API

- `expect(response.status).to.eq(200)` — valida o código de status exato.
- `expect(response.body.usuarios).to.be.an("array")` — valida o tipo da propriedade.
- `expect(response.body).to.have.property("_id")` — valida a existência de uma chave no JSON.
- `expect(response.body.message).to.eq("Usuário não encontrado")` — valida texto exato.
- `expect(response.duration).to.be.lessThan(2000)` — valida tempo de resposta máximo.

---

### 💻 Implementação Prática

Nesta etapa, vamos iniciar a automação de API pelos endpoints de **consulta (`GET`) de Usuários**. Antes de escrever o código, acesse a documentação oficial no [Swagger do ServeRest](https://serverest.dev/swagger?lang=en) para analisar o contrato de cada rota: os parâmetros exigidos, a estrutura do JSON de retorno e os _status codes_ esperados.

A partir dessa análise, vamos implementar dois cenários essenciais no arquivo `cypress/e2e/api/usuarios-get.cy.js`:

1. **Cenário positivo (`GET /usuarios`):** validar a listagem de usuários (`status 200`), garantir que `usuarios` é um _array_ e conferir o tempo de resposta (`duration < 2000ms`).
2. **Cenário negativo (`GET /usuarios/{_id}`):** enviar um ID inexistente respeitando a regra de contrato do ServeRest (**exatamente 16 caracteres alfanuméricos**, padrão `^[a-zA-Z0-9]{16}$`), utilizando `failOnStatusCode: false` para validar o `status 400` e a mensagem `"Usuário não encontrado"`.

```javascript
// cypress/e2e/api/usuarios-get.cy.js

// Agrupa os cenários de teste relacionados à consulta (GET) de usuários
describe("API ServeRest - Consulta de Usuários", () => {
  // Cenário positivo: listar todos os usuários cadastrados
  it("Deve listar usuários cadastrados com sucesso", () => {
    // Envia uma requisição HTTP para o servidor usando a forma options
    cy.request({
      // Define o verbo HTTP GET (usado para consultar dados)
      method: "GET",
      // Define o endpoint concatenado com a baseUrl do cypress.config.js
      url: "/usuarios",
      // Recebe o objeto de resposta (response) assim que a API responde
    }).then((response) => {
      // Valida que o código de status HTTP retornado é 200 (OK)
      expect(response.status).to.eq(200);
      // Valida que o campo "usuarios" no corpo da resposta é uma lista (array)
      expect(response.body.usuarios).to.be.an("array");
      // Valida que a resposta chegou em menos de 2000ms (2 segundos)
      expect(response.duration).to.be.lessThan(2000);
    });
  });

  // Cenário negativo: tentar buscar um usuário com ID que não existe
  it("Deve retornar erro ao buscar usuário com ID inexistente", () => {
    // Envia uma requisição HTTP GET para um ID inexistente
    cy.request({
      // Define o verbo HTTP GET
      method: "GET",
      // Passa um ID fictício com EXATAMENTE 16 caracteres alfanuméricos (regra ^[a-zA-Z0-9]{16}$ do ServeRest)
      url: "/usuarios/1234567890abcdef",
      // Impede o Cypress de quebrar o teste automaticamente ao receber erro 4xx/5xx
      failOnStatusCode: false,
      // Recebe a resposta da API para fazermos as validações do erro
    }).then((response) => {
      // Valida que o status retornado é 400 (Bad Request)
      expect(response.status).to.eq(400);
      // Valida a mensagem exata de erro devolvida pela API
      expect(response.body.message).to.eq("Usuário não encontrado");
    });
  });
});
```

1. Explorar no Swagger os endpoints de **Usuários** (`GET`, `POST`, `GET /{_id}`, `PUT /{_id}`, `DELETE /{_id}`) e anotar os _status codes_ esperados.
2. Configurar o projeto `sprint-09-cypress-api` com Cypress e definir `baseUrl: "https://serverest.dev"` no `cypress.config.js`.
3. Criar o arquivo `cypress/e2e/api/usuarios-get.cy.js` e realizar um `GET /usuarios` validando `status === 200` e que a propriedade `usuarios` é um _array_.
4. Validar um `GET /usuarios/{id}` com ID inexistente usando `failOnStatusCode: false`, conferindo `status === 400` e a mensagem `"Usuário não encontrado"`.

📹 **Assista à aula prática e demonstração do Módulo 1:**
<br>
[![Sprint 09 | Módulo 01: Fundamentos de Automação de API e cy.request() com Cypress 16.6.0](https://img.youtube.com/vi/J_RD8rzUPgA/maxresdefault.jpg)](https://youtu.be/J_RD8rzUPgA)

---

## 📗 Módulo 02: Criando Usuários (`POST`) e Boas Práticas com `failOnStatusCode`

### 🎯 Objetivo

Automatizar a criação de usuários (`POST /usuarios`), analisar o contrato do endpoint no Swagger do ServeRest, validar o `status 201`, capturar o `_id` gerado dinamicamente e cobrir cenários negativos com `failOnStatusCode: false`.

---

### 🔍 Analisando o Contrato no Swagger (`POST /usuarios`)

Antes de escrever os testes, acesse o [Swagger do ServeRest](https://serverest.dev/swagger?lang=en) e localize a rota **`POST /usuarios`**. Em projetos profissionais, essa análise prévia evita suposições e define exatamente o que será validado na automação.

#### 1. Payload de Requisição (`body` JSON)

| Campo               | Tipo     | Obrigatório | Regra de Negócio                                                      |
| :------------------ | :------- | :---------: | :-------------------------------------------------------------------- |
| **`nome`**          | `string` |     Sim     | Nome completo do usuário (não pode ser vazio).                        |
| **`email`**         | `string` |     Sim     | Deve ser um e-mail válido e **único** no banco de dados.              |
| **`password`**      | `string` |     Sim     | Senha de acesso (não pode ser vazia).                                 |
| **`administrador`** | `string` |     Sim     | Deve ser `"true"` ou `"false"` (**em formato string**, não booleano). |

#### 2. Respostas Esperadas (_Status Codes_)

| Status Code           | Cenário                                 | Corpo de Retorno Esperado                                                                               |
| :-------------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **`201 Created`**     | Usuário cadastrado com sucesso          | `{ "message": "Cadastro realizado com sucesso", "_id": "<16 caracteres>" }`                             |
| **`400 Bad Request`** | E-mail já cadastrado                    | `{ "message": "Este email já está sendo usado" }`                                                       |
| **`400 Bad Request`** | Campos obrigatórios vazios ou inválidos | Objeto contendo a mensagem específica de erro para cada campo (ex.: `"nome não pode ficar em branco"`). |

> **Dica de Engenharia:** Para validar tempo de resposta (performance básica) sem depender de ferramentas extras, utilize `expect(response.duration).to.be.lessThan(2000)`. E para evitar que o Cypress aborte cenários negativos (`400`), utilize sempre **`failOnStatusCode: false`**.

---

### 💻 Implementação Prática

Nesta etapa, vamos criar o arquivo **`cypress/e2e/api/usuarios-post.cy.js`** cobrindo tanto o fluxo feliz quanto as principais validações negativas identificadas no Swagger:

1. **Cadastro com sucesso (`201 Created`):** geração de e-mail único via `Date.now()`, validação de contrato (`message`, `_id`) e tempo de resposta (`duration < 2000ms`).
2. **E-mail duplicado (`400 Bad Request`):** envio de um e-mail já existente utilizando `failOnStatusCode: false`.
3. **Campos obrigatórios vazios (`400 Bad Request`):** validação das mensagens de erro retornadas pela API quando o payload é enviado com campos em branco.

```javascript
// cypress/e2e/api/usuarios-post.cy.js

// Agrupa os cenários de teste relacionados à criação (POST) de usuários
describe("API ServeRest - Cadastro de Usuários", () => {
  // Gera um e-mail único por execução para evitar conflito de duplicidade no cenário positivo
  const emailUnico = `maria.qa.${Date.now()}@teste.com.br`;

  // Cenário positivo: cadastrar um novo usuário válido
  it("Deve cadastrar um novo usuário com sucesso", () => {
    // Monta o objeto JSON (payload) exigido pela rota POST /usuarios
    const novoUsuario = {
      // Nome completo do usuário
      nome: "Maria QA",
      // E-mail único gerado dinamicamente
      email: emailUnico,
      // Senha de acesso
      password: "teste",
      // Flag exigida pela API como string ("true" para admin, "false" para comum)
      administrador: "true",
    };

    // Envia a requisição HTTP POST para criar o usuário
    cy.request({
      // Define o verbo HTTP POST (usado para criar recursos no servidor)
      method: "POST",
      // Define o endpoint concatenado com a baseUrl do cypress.config.js
      url: "/usuarios",
      // Envia o objeto novoUsuario no corpo (body) da requisição
      body: novoUsuario,
      // Recebe o objeto de resposta (response) assim que a API processa o cadastro
    }).then((response) => {
      // Valida que o status retornado é 201 (Created)
      expect(response.status).to.eq(201);
      // Valida a mensagem exata de confirmação de cadastro
      expect(response.body.message).to.eq("Cadastro realizado com sucesso");
      // Valida que o corpo da resposta contém a propriedade "_id" gerada pelo banco
      expect(response.body).to.have.property("_id");
      // Valida que o "_id" possui exatamente 16 caracteres alfanuméricos (regra do ServeRest)
      expect(response.body._id).to.match(/^[a-zA-Z0-9]{16}$/);
      // Valida que o tempo de resposta da API foi menor que 2000ms (2 segundos)
      expect(response.duration).to.be.lessThan(2000);
    });
  });

  // Cenário negativo: tentar cadastrar um usuário com e-mail já existente
  it("Deve retornar erro ao cadastrar usuário com e-mail duplicado", () => {
    // Reutiliza o mesmo e-mail cadastrado no teste anterior para garantir o conflito
    const usuarioDuplicado = {
      // Nome completo do usuário
      nome: "Maria QA Duplicada",
      // Mesmo e-mail já existente na base
      email: emailUnico,
      // Senha de acesso
      password: "teste",
      // Flag exigida como string
      administrador: "true",
    };

    // Envia a requisição HTTP POST esperando um status de erro (400)
    cy.request({
      // Define o verbo HTTP POST
      method: "POST",
      // Endpoint de cadastro de usuários
      url: "/usuarios",
      // Envia o payload com e-mail repetido
      body: usuarioDuplicado,
      // Impede o Cypress de falhar o teste automaticamente ao receber status 400
      failOnStatusCode: false,
      // Recebe a resposta de erro da API para validarmos o contrato
    }).then((response) => {
      // Valida que o status retornado é 400 (Bad Request)
      expect(response.status).to.eq(400);
      // Valida a mensagem exata de e-mail já em uso
      expect(response.body.message).to.eq("Este email já está sendo usado");
    });
  });

  // Cenário negativo: validar campos obrigatórios vazios no payload
  it("Deve retornar erros de validação ao enviar campos obrigatórios vazios", () => {
    // Envia um payload com todos os campos obrigatórios em branco
    cy.request({
      // Define o verbo HTTP POST
      method: "POST",
      // Endpoint de cadastro de usuários
      url: "/usuarios",
      // Corpo da requisição com strings vazias para acionar a validação da API
      body: {
        nome: "",
        email: "",
        password: "",
        administrador: "",
      },
      // Permite validar a resposta 400 sem interromper o teste
      failOnStatusCode: false,
      // Recebe o objeto de resposta contendo as mensagens por campo
    }).then((response) => {
      // Valida que o status retornado é 400 (Bad Request)
      expect(response.status).to.eq(400);
      // Valida as mensagens de obrigatoriedade devolvidas para cada campo
      expect(response.body.nome).to.eq("nome não pode ficar em branco");
      expect(response.body.email).to.eq("email não pode ficar em branco");
      expect(response.body.password).to.eq("password não pode ficar em branco");
      expect(response.body.administrador).to.eq(
        "administrador deve ser 'true' ou 'false'",
      );
    });
  });
});
```

### 🛠️ Atividades Práticas

1. Criar o arquivo `cypress/e2e/api/usuarios-post.cy.js` e cadastrar um usuário válido (`POST /usuarios`), validando `status === 201`, mensagem `"Cadastro realizado com sucesso"` e presença do campo `_id`.
2. Testar o cadastro com **e-mail já existente** (`failOnStatusCode: false`), validando `status === 400` e `"Este email já está sendo usado"`.
3. Testar o envio de payload com **campos obrigatórios vazios** (`nome`, `email`, `password` ou `administrador`), validando `status === 400` e as mensagens de erro retornadas.
4. Validar o retorno do campo `administrador` (como `"true"` ou `"false"`) e conferir que o tempo de resposta da requisição (`response.duration`) está abaixo de um limite (ex.: `2000ms`).

📹 **Assista à aula prática e demonstração do Módulo 2:**
<br>
[![Sprint 09 | Módulo 02: Criando Usuários (POST) e Boas Práticas com failOnStatusCode no Cypress 16.6.0](https://img.youtube.com/vi/9JJSRVPhL2U/maxresdefault.jpg)](https://youtu.be/9JJSRVPhL2U)

---

## 📙 Módulo 03: Ciclo CRUD Completo (`POST` → `GET` → `PUT` → `DELETE`)

### 🎯 Objetivo

Encadear requisições HTTP de forma **independente e idempotente**, criando um usuário via `POST`, consultando via `GET`, atualizando via `PUT` e removendo via `DELETE` (além de confirmar a exclusão), sem depender de dados pré-existentes no servidor.

---

### 🔍 Analisando o Contrato no Swagger (Ciclo Completo de `/usuarios`)

Antes de implementar o fluxo encadeado, revise no [Swagger do ServeRest](https://serverest.dev/swagger?lang=en) os endpoints que utilizam o parâmetro de rota **`{_id}`** (que segue a regra de **exatamente 16 caracteres alfanuméricos**, padrão `^[a-zA-Z0-9]{16}$`).

#### 1. Mapa do Ciclo CRUD

| Etapa | Método / Rota                | Objetivo no Teste                        |    Status Esperado    | Retorno Principal                                               |
| :---: | :--------------------------- | :--------------------------------------- | :-------------------: | :-------------------------------------------------------------- |
| **1** | **`POST /usuarios`**         | Criar a massa própria do teste           |   **`201 Created`**   | `message: "Cadastro realizado com sucesso"` e `_id`             |
| **2** | **`GET /usuarios/{_id}`**    | Confirmar que os dados foram persistidos |     **`200 OK`**      | Objeto com `nome`, `email`, `password`, `administrador` e `_id` |
| **3** | **`PUT /usuarios/{_id}`**    | Atualizar dados do usuário criado        |     **`200 OK`**      | `message: "Registro alterado com sucesso"`                      |
| **4** | **`DELETE /usuarios/{_id}`** | Remover o usuário e limpar o ambiente    |     **`200 OK`**      | `message: "Registro excluído com sucesso"`                      |
| **5** | **`GET /usuarios/{_id}`**    | Confirmar que o registro não existe mais | **`400 Bad Request`** | `message: "Usuário não encontrado"`                             |

#### 2. Por que encadear requisições?

Um teste automatizado profissional precisa ser **independente e idempotente**: ele deve passar quantas vezes for executado, em qualquer ambiente, sem depender de um usuário cadastrado manualmente ontem no banco. Ao criar o próprio dado no início (`POST`) e removê-lo ao final (`DELETE`), a suíte se autossustenta e mantém o ambiente limpo.

---

### 💻 Implementação Prática

Nesta etapa, vamos criar o arquivo **`cypress/e2e/api/usuarios-crud.cy.js`** utilizando o formato `options` do `cy.request()` (recomendado em projetos profissionais) e o _spread operator_ (`...payload`) no `PUT` para manter os demais campos originais alterando apenas o `nome`.

```javascript
// cypress/e2e/api/usuarios-crud.cy.js

// Agrupa os cenários do ciclo de vida completo (CRUD) de usuários
describe("API ServeRest - Ciclo CRUD Completo de Usuários", () => {
  // Testa o fluxo encadeado: POST -> GET -> PUT -> DELETE -> GET (confirmação)
  it("Deve executar o ciclo CRUD completo de usuário com sucesso", () => {
    // Define o payload inicial com e-mail único usando Date.now()
    const payload = {
      // Nome inicial do usuário
      nome: "Carlos QA",
      // E-mail único por execução para garantir idempotência
      email: `carlos.qa.${Date.now()}@teste.com.br`,
      // Senha de acesso
      password: "teste",
      // Flag exigida pela API como string ("true" ou "false")
      administrador: "true",
    };

    // Variável que armazenará o _id gerado dinamicamente pelo POST
    let userId;

    // 1. POST: cria o usuário na API antes de consultar, editar e excluir
    cy.request({
      // Define o verbo HTTP POST (criação)
      method: "POST",
      // Endpoint de cadastro de usuários
      url: "/usuarios",
      // Envia o payload no corpo da requisição
      body: payload,
    }).then((resPost) => {
      // Valida que o usuário foi criado com sucesso (201 Created)
      expect(resPost.status).to.eq(201);
      // Valida a mensagem de confirmação de cadastro
      expect(resPost.body.message).to.eq("Cadastro realizado com sucesso");
      // Valida que o _id retornado segue o padrão de 16 caracteres alfanuméricos
      expect(resPost.body._id).to.match(/^[a-zA-Z0-9]{16}$/);

      // Armazena o _id gerado para reutilizar nas próximas etapas do CRUD
      userId = resPost.body._id;

      // 2. GET: consulta o usuário recém-criado usando o ID salvo
      cy.request({
        // Define o verbo HTTP GET (consulta)
        method: "GET",
        // Passa o userId capturado na rota
        url: `/usuarios/${userId}`,
      }).then((resGet) => {
        // Valida que a consulta retornou sucesso (200 OK)
        expect(resGet.status).to.eq(200);
        // Confirma que os dados salvos no banco batem com o payload enviado
        expect(resGet.body.nome).to.eq(payload.nome);
        expect(resGet.body.email).to.eq(payload.email);
        expect(resGet.body.administrador).to.eq(payload.administrador);
      });

      // 3. PUT: atualiza o usuário mantendo os demais campos (...payload) e alterando o nome
      cy.request({
        // Define o verbo HTTP PUT (atualização)
        method: "PUT",
        // Passa o mesmo userId na rota
        url: `/usuarios/${userId}`,
        // Copia todas as propriedades de payload e sobrescreve apenas "nome"
        body: {
          ...payload,
          nome: "Carlos QA Atualizado",
        },
      }).then((resPut) => {
        // Valida que a atualização retornou sucesso (200 OK)
        expect(resPut.status).to.eq(200);
        // Valida a mensagem de confirmação de alteração
        expect(resPut.body.message).to.eq("Registro alterado com sucesso");
      });

      // 4. DELETE: remove o usuário ao final para manter o ambiente limpo
      cy.request({
        // Define o verbo HTTP DELETE (exclusão)
        method: "DELETE",
        // Passa o userId na rota
        url: `/usuarios/${userId}`,
      }).then((resDelete) => {
        // Valida que a exclusão retornou sucesso (200 OK)
        expect(resDelete.status).to.eq(200);
        // Valida a mensagem de confirmação de exclusão
        expect(resDelete.body.message).to.eq("Registro excluído com sucesso");
      });

      // 5. GET (confirmação): garante que o usuário não existe mais após o DELETE
      cy.request({
        // Define o verbo HTTP GET
        method: "GET",
        // Consulta o mesmo userId recém-excluído
        url: `/usuarios/${userId}`,
        // Evita que o Cypress aborte o teste automaticamente ao receber status 400
        failOnStatusCode: false,
      }).then((resGetPosDelete) => {
        // Valida que a API retorna 400 (Bad Request)
        expect(resGetPosDelete.status).to.eq(400);
        // Valida a mensagem de usuário não encontrado
        expect(resGetPosDelete.body.message).to.eq("Usuário não encontrado");
      });
    });
  });
});
```

### 🛠️ Atividades Práticas

1. No arquivo `cypress/e2e/api/usuarios-crud.cy.js`, criar um usuário via `POST /usuarios` e salvar o `response.body._id` em uma variável ou _alias_ (`cy.wrap(id).as('userId')`).
2. Realizar um `GET /usuarios/{_id}` usando o ID salvo e validar que `nome`, `email` e `administrador` correspondem ao que foi criado.
3. Realizar um `PUT /usuarios/{_id}` alterando o `nome` e validando `status === 200` e `"Registro alterado com sucesso"`.
4. Realizar um `DELETE /usuarios/{_id}` validando `status === 200` e `"Registro excluído com sucesso"` (e confirmar em seguida com `GET` que o usuário não existe mais).

📹 **Assista à aula prática e demonstração do Módulo 3:**
<br>
[![Sprint 09 | Módulo 03: Ciclo CRUD Completo (POST → GET → PUT → DELETE) no Cypress 16.6.0](https://img.youtube.com/vi/YYz5wuO39F8/maxresdefault.jpg)](https://youtu.be/YYz5wuO39F8)

---

## 📕 Módulo 04: Massa de Dados Dinâmica (`@faker-js/faker`) e Fixtures

### 🎯 Objetivo

Eliminar e-mails _hardcoded_ (fixos no código) utilizando **`@faker-js/faker`** com localização em Português (`fakerPT_BR`) e centralizar mensagens de contrato esperadas em **`cypress/fixtures/`**, tornando a suíte mais resiliente e fácil de manter.

---

### 🧩 Estratégia de Massa de Dados: Dinâmico vs. Estático

Em projetos profissionais de automação, separar o que **muda a cada execução** do que **permanece fixo no contrato da API** evita quebras por duplicidade e centraliza manutenções em um único ponto.

| Tipo de Dado            | Ferramenta / Local                        | Quando Usar                                                           | Benefício Principal                                                                                             |
| :---------------------- | :---------------------------------------- | :-------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| **Dinâmico**            | **`@faker-js/faker` (`fakerPT_BR`)**      | `nome`, `email`, `password`                                           | Gera dados únicos e realistas em português a cada execução, eliminando conflitos de e-mail duplicado.           |
| **Estático (Contrato)** | **`cypress/fixtures/mensagens-api.json`** | Mensagens esperadas da API (`"Cadastro realizado com sucesso"`, etc.) | Se uma mensagem mudar no backend, basta atualizar **um único arquivo JSON** em vez de editar dezenas de testes. |

#### Instalação do `@faker-js/faker`

No terminal integrado do VS Code, dentro da pasta `sprint-09-cypress-api`, execute:

```bash
npm install @faker-js/faker --save-dev
```

---

### 💻 Implementação Prática

Nesta etapa, vamos estruturar a massa de dados em dois passos:

1. Criar o arquivo de fixture **`cypress/fixtures/mensagens-api.json`** com todas as mensagens de retorno do CRUD de `/usuarios` (**atenção:** arquivos `.json` puros não aceitam comentários `//`).
2. Criar o arquivo **`cypress/e2e/api/usuarios-faker-fixture.cy.js`** consumindo os dados dinâmicos do `fakerPT_BR` e as asserções centralizadas via `cy.fixture("mensagens-api")`.

#### 1. Centralizando Mensagens na Fixture (`cypress/fixtures/mensagens-api.json`)

```json
{
  "cadastroSucesso": "Cadastro realizado com sucesso",
  "emailDuplicado": "Este email já está sendo usado",
  "registroAlterado": "Registro alterado com sucesso",
  "registroExcluido": "Registro excluído com sucesso",
  "usuarioNaoEncontrado": "Usuário não encontrado"
}
```

#### 2. Consumindo `@faker-js/faker` e `cy.fixture()` no Teste

```javascript
// cypress/e2e/api/usuarios-faker-fixture.cy.js

// Importa a instância do Faker configurada para Português (Brasil)
import { fakerPT_BR as faker } from "@faker-js/faker";

// Agrupa os cenários utilizando massa dinâmica e fixtures centralizadas
describe("API ServeRest - Massa Dinâmica e Fixtures", () => {
  // Variável que armazenará as mensagens carregadas da fixture
  let mensagens;

  // Executa uma vez antes dos testes para carregar o arquivo JSON
  before(() => {
    // Carrega cypress/fixtures/mensagens-api.json
    cy.fixture("mensagens-api").then((dados) => {
      mensagens = dados;
    });
  });

  // Testa criação, e-mail duplicado e limpeza usando Faker + Fixture
  it("Deve cadastrar usuário com Faker, validar duplicidade e remover", () => {
    // Cria o payload com dados aleatórios e únicos a cada execução
    const usuario = {
      // Gera um nome completo fictício em português
      nome: faker.person.fullName(),
      // Gera um endereço de e-mail único
      email: faker.internet.email(),
      // Gera uma senha aleatória com 8 caracteres
      password: faker.internet.password({ length: 8 }),
      // Define o usuário como administrador (formato string exigido pelo ServeRest)
      administrador: "true",
    };

    // 1. POST: cadastra o usuário dinâmico
    cy.request({
      method: "POST",
      url: "/usuarios",
      body: usuario,
    }).then((resPost) => {
      // Valida criação usando a mensagem centralizada da fixture
      expect(resPost.status).to.eq(201);
      expect(resPost.body.message).to.eq(mensagens.cadastroSucesso);
      expect(resPost.body._id).to.match(/^[a-zA-Z0-9]{16}$/);

      // Guarda o _id gerado para limpeza ao final do teste
      const userId = resPost.body._id;

      // 2. POST duplicado: força conflito usando o mesmo e-mail gerado pelo Faker
      cy.request({
        method: "POST",
        url: "/usuarios",
        body: usuario,
        failOnStatusCode: false,
      }).then((resDuplicado) => {
        // Valida erro de e-mail duplicado usando a fixture
        expect(resDuplicado.status).to.eq(400);
        expect(resDuplicado.body.message).to.eq(mensagens.emailDuplicado);
      });

      // 3. DELETE: remove o usuário criado para manter o ambiente limpo
      cy.request({
        method: "DELETE",
        url: `/usuarios/${userId}`,
      }).then((resDelete) => {
        // Valida exclusão usando a fixture
        expect(resDelete.status).to.eq(200);
        expect(resDelete.body.message).to.eq(mensagens.registroExcluido);
      });
    });
  });
});
```

---

### 🛠️ Atividades Práticas

1. Instalar a dependência `@faker-js/faker` no projeto (`npm install @faker-js/faker --save-dev`).
2. Criar o arquivo `cypress/fixtures/mensagens-api.json` com as 5 mensagens esperadas da API ServeRest (sem comentários `//` no JSON).
3. Criar o arquivo `cypress/e2e/api/usuarios-faker-fixture.cy.js` gerando `nome`, `email` e `password` com `fakerPT_BR` e validando as respostas usando `cy.fixture("mensagens-api")`.
4. Refatorar o arquivo `usuarios-crud.cy.js` do Módulo 03 para substituir os dados fixos e strings de mensagem pelo `@faker-js/faker` e pela fixture.

📹 **Assista à aula prática e demonstração do Módulo 4:**
<br>
[![Sprint 09 | Módulo 04: Massa de Dados Dinâmica (@faker-js/faker) e Fixtures no Cypress 16.6.0](https://img.youtube.com/vi/hPPpQF4uIgI/maxresdefault.jpg)](https://youtu.be/hPPpQF4uIgI)

---

## 📓 Módulo 05: Reaproveitamento com Custom Commands de API (Clean Code)

### 🎯 Objetivo

Evoluir a arquitetura da suíte aplicando princípios de **Clean Code** (como _DRY — Don't Repeat Yourself_): encapsular chamadas HTTP repetitivas em **Custom Commands** limpos e reutilizáveis no `cypress/support/commands.js`, utilizando parâmetros padrão (`dados = {}`), operador de coalescência nula (`??`) e `fakerPT_BR`.

---

### 🧹 Evolução de Código: Por que refatorar para Custom Commands?

Nos Módulos 01 a 04, cada arquivo de teste precisava montar manualmente `cy.request({ method, url, body, failOnStatusCode })`. Em uma suíte real com dezenas de cenários, isso gera código repetitivo e difícil de manter.

| Aspecto           | Antes (Módulos 01–04)                                                                   | Depois (Custom Commands — Clean Code)                                                          |
| :---------------- | :-------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| **Legibilidade**  | Testes longos e cheios de detalhes técnicos HTTP (`method`, `url`, `failOnStatusCode`). | Testes enxutos que expressam a **intenção de negócio** (`cy.criarUsuarioApi()`).               |
| **Manutenção**    | Se a rota `/usuarios` mudar, você precisa editar vários arquivos `.cy.js`.              | A alteração é feita em **um único lugar** (`cypress/support/commands.js`).                     |
| **Flexibilidade** | Cada teste precisava repetir todo o objeto `payload`.                                   | `dados = {}` + `??` permitem gerar tudo aleatório **ou** sobrescrever apenas o campo desejado. |

#### Padrões Técnicos Aplicados

- **Parâmetro padrão (`dados = {}`)**: evita erros de execução caso o comando seja chamado sem argumentos (`cy.criarUsuarioApi()`).
- **Operador de coalescência nula (`??`)**: diferente do `||`, o `??` só usa o valor padrão quando o campo é `null` ou `undefined`. Isso é essencial para testes negativos — ao passar `{ email: "" }`, a string vazia é **preservada** e enviada para a API validar o erro `400`.
- **Sem `return` antes de `cy.request(...)`**: o Cypress gerencia e encadeia automaticamente o último comando enfileirado.

---

### 💻 Implementação Prática

Nesta etapa, vamos dividir a evolução em dois passos:

1. Criar os comandos reutilizáveis em **`cypress/support/commands.js`**.
2. Refatorar o arquivo **`cypress/e2e/api/usuarios-crud.cy.js`** para consumir esses comandos junto com a fixture `mensagens-api.json` do Módulo 04.

#### 1. Criando os Custom Commands (`cypress/support/commands.js`)

````javascript
// cypress/support/commands.js

// Importa o Faker em português para gerar dados padrão quando não forem informados
import { fakerPT_BR as faker } from "@faker-js/faker";

// Comando customizado para criar usuário (POST /usuarios)
// "dados = {}" evita erro caso o comando seja chamado sem argumentos
Cypress.Commands.add("criarUsuarioApi", (dados = {}) => {
  // Monta o payload usando o valor recebido em "dados" ou gerando via Faker com "??"
  const payload = {
    // Preserva dados.nome (mesmo se for ""); se undefined/null, gera nome aleatório
    nome: dados.nome ?? faker.person.fullName(),
    // Preserva dados.email (mesmo se for ""); se undefined/null, gera e-mail aleatório
    email: dados.email ?? faker.internet.email(),
    // Preserva dados.password; se undefined/null, gera senha de 8 caracteres
    password: dados.password ?? faker.internet.password({ length: 8 }),
    // Preserva dados.administrador; se undefined/null, assume "true"
    administrador: dados.administrador ?? "true",
  };

  // Envia a requisição POST (sem necessidade de "return")
  cy.request({
    // Define o verbo HTTP POST
    method: "POST",
    // Define o endpoint de cadastro de usuários
    url: "/usuarios",
    // Envia o payload montado no corpo da requisição
    body: payload,
    // Permite validar cenários de erro (ex.: 400) sem falhar o teste automaticamente
    failOnStatusCode: false,
  });
});

// Comando customizado para buscar usuário por ID (GET /usuarios/{id})
Cypress.Commands.add("buscarUsuarioApi", (id) => {
  // Envia a requisição GET usando o ID recebido por parâmetro
  cy.request({
    // Define o verbo HTTP GET
    method: "GET",
    // Concatena o ID na URL do endpoint
    url: `/usuarios/${id}`, // Permite validar cenários de usuário não encontrado (400) failOnStatusCode: false, }); });  // Comando customizado para atualizar usuário (PUT /usuarios/{id}) Cypress.Commands.add("atualizarUsuarioApi", (id, dados = {}) => { // Envia a requisição PUT para atualizar os dados do usuário cy.request({ // Define o verbo HTTP PUT method: "PUT", // Concatena o ID na URL do endpoint url: `/usuarios/${id}`,
    // Envia os novos dados no corpo da requisição
    body: dados,
    // Permite validar cenários negativos sem quebrar automaticamente
    failOnStatusCode: false,
  });
});

// Comando customizado para deletar usuário (DELETE /usuarios/{id})
Cypress.Commands.add("deletarUsuarioApi", (id) => {
  // Envia a requisição DELETE para remover o usuário
  cy.request({
    // Define o verbo HTTP DELETE
    method: "DELETE",
    // Concatena o ID na URL do endpoint
    url: `/usuarios/${id}`, // Permite validar cenários negativos sem quebrar automaticamente failOnStatusCode: false, }); }); ```  #### 2. Refatorando o Ciclo CRUD (`cypress/e2e/api/usuarios-crud.cy.js`) Compare como o teste do Módulo 03 fica muito mais curto, legível e profissional usando os novos Custom Commands + `mensagens-api.json`:  ```javascript // cypress/e2e/api/usuarios-crud.cy.js  // Importa o Faker para montar o payload inicial de forma dinâmica import { fakerPT_BR as faker } from "@faker-js/faker";  // Agrupa os cenários do ciclo CRUD usando Custom Commands describe("API ServeRest - Ciclo CRUD com Custom Commands", () => { // Variável que armazenará as mensagens carregadas da fixture let mensagens;  // Carrega a fixture de mensagens uma única vez antes dos testes before(() => { cy.fixture("mensagens-api").then((dados) => { mensagens = dados; }); });  // Executa o ciclo completo: POST -> GET -> PUT -> DELETE -> GET (confirmação) it("Deve executar o ciclo CRUD completo usando Custom Commands", () => { // Define a massa inicial dinâmica para reutilizar nas validações e no PUT const payload = { nome: faker.person.fullName(), email: faker.internet.email(), password: faker.internet.password({ length: 8 }), administrador: "true", };  // 1. POST: cria o usuário via Custom Command cy.criarUsuarioApi(payload).then((resPost) => { expect(resPost.status).to.eq(201); expect(resPost.body.message).to.eq(mensagens.cadastroSucesso); expect(resPost.body._id).to.match(/^[a-zA-Z0-9]{16}$/);  // Guarda o _id gerado para reutilizar nas próximas etapas const userId = resPost.body._id;  // 2. GET: consulta o usuário criado via Custom Command cy.buscarUsuarioApi(userId).then((resGet) => { expect(resGet.status).to.eq(200); expect(resGet.body.nome).to.eq(payload.nome); expect(resGet.body.email).to.eq(payload.email); expect(resGet.body.administrador).to.eq(payload.administrador); });  // 3. PUT: atualiza apenas o nome mantendo os demais dados com spread operator cy.atualizarUsuarioApi(userId, { ...payload, nome: `${payload.nome} Atualizado`,
      }).then((resPut) => {
        expect(resPut.status).to.eq(200);
        expect(resPut.body.message).to.eq(mensagens.registroAlterado);
      });

      // 4. DELETE: remove o usuário ao final para manter o ambiente limpo
      cy.deletarUsuarioApi(userId).then((resDelete) => {
        expect(resDelete.status).to.eq(200);
        expect(resDelete.body.message).to.eq(mensagens.registroExcluido);
      });

      // 5. GET (confirmação): garante que o usuário não existe mais
      cy.buscarUsuarioApi(userId).then((resGetPosDelete) => {
        expect(resGetPosDelete.status).to.eq(400);
        expect(resGetPosDelete.body.message).to.eq(mensagens.usuarioNaoEncontrado);
      });
    });
  });
});
````

---

### 🛠️ Atividades Práticas

1. Criar o comando `cy.criarUsuarioApi(dados = {})` no `cypress/support/commands.js` utilizando `fakerPT_BR`, operador `??` e `failOnStatusCode: false`.
2. Criar os comandos `cy.buscarUsuarioApi(id)`, `cy.atualizarUsuarioApi(id, dados = {})` e `cy.deletarUsuarioApi(id)` no mesmo arquivo.
3. Refatorar o arquivo `cypress/e2e/api/usuarios-crud.cy.js` para substituir as chamadas `cy.request()` diretas pelos novos Custom Commands.
4. **Desafio Bônus:** Criar o comando `cy.loginApi(email, password)` (`POST /login`) e validar o retorno do token `authorization` para preparar o terreno para fluxos autenticados.

📹 **Assista à aula prática e demonstração do Módulo 5 (Parte 1):**
<br>
[![Sprint 09 | Módulo 05 (Parte 1): Custom Commands de API & Clean Code no Cypress 16.6.0](https://img.youtube.com/vi/sMPCFVoDZzk/maxresdefault.jpg)](https://youtu.be/sMPCFVoDZzk)

📹 **Assista à aula prática e demonstração do Módulo 5 (Parte 2):**
<br>
[![Sprint 09 | Módulo 05 (Parte 2): Refatorando o CRUD com Custom Commands no Cypress 16.6.0](https://img.youtube.com/vi/0dd6c8g73TM/maxresdefault.jpg)](https://youtu.be/0dd6c8g73TM)

---

## 📓 Módulo 06: Execução Headless, Allure Report e Logs de API

### 🎯 Objetivo

Instalar e configurar o **Allure Report** no projeto `sprint-09-cypress-api`, executar toda a suíte de API em modo **Headless** pelo terminal (`npx cypress run` e `--spec`), gerar o dashboard interativo e evoluir os Custom Commands com **logs detalhados de Request e Response em JSON** anexados diretamente em cada teste.

---

### 📖 Por que Logs de API importam mais que Screenshots aqui?

Na Sprint de **automação Web**, o Allure brilha com screenshots e vídeos da tela. Em **testes de API** (`cy.request`), não existe interface visual — quando um cenário falha no modo Headless ou no CI/CD, o QA precisa enxergar exatamente:

- **Qual requisição foi enviada** (Método HTTP, URL e Body/Payload);
- **O que a API respondeu** (Status Code e Response Body em JSON).

Anexando essas informações como evidências no Allure (`allure.attachment`), cada falha vira um relatório pronto para análise e abertura de bug.

---

### 💻 Passo a Passo Prático

#### 1. Instalação das dependências do Allure

No terminal, dentro da pasta do projeto (`sprint-09-cypress-api`), instale o plugin para Cypress e a CLI do Allure como dependências de desenvolvimento:

```bash
npm install -D allure-cypress allure-commandline
```

#### 2. Configuração do `cypress.config.js`

Adicione o `allureCypress` no `setupNodeEvents`:

```javascript
// cypress.config.js
const { defineConfig } = require("cypress");
const { allureCypress } = require("allure-cypress/reporter");

module.exports = defineConfig({
  e2e: {
    baseUrl: "[https://serverest.dev](https://serverest.dev)",
    setupNodeEvents(on, config) {
      // Habilita a geração dos arquivos brutos do Allure em allure-results/
      allureCypress(on, config, {
        resultsDir: "allure-results",
      });
      return config;
    },
  },
});
```

#### 3. Importação no `cypress/support/e2e.js`

Garanta que o suporte do Allure seja carregado antes das specs:

```javascript
// cypress/support/e2e.js
import "./commands";
import "allure-cypress";
```

#### 4. Atualização do `.gitignore`

Evite subir os resultados temporários e o HTML gerado para o repositório:

```gitignore
# Allure Report
allure-results/
allure-report/
```

#### 5. Scripts no `package.json`

```json
"scripts": {
  "cy:open": "cypress open",
  "cy:run": "cypress run",
  "allure:generate": "allure generate allure-results --clean -o allure-report",
  "allure:open": "allure open allure-report"
}
```

#### 6. Anexando Logs de API (Request/Response) no Allure (`cypress/support/commands.js`)

> **Dica:** Caso o Cypress exiba erro ao importar `allure-js-commons`, instale-o explicitamente com `npm install -D allure-js-commons`.

```javascript
// cypress/support/commands.js

// Importa a instância do Faker configurada para Português (Brasil)
import { fakerPT_BR as faker } from "@faker-js/faker";
import * as allure from "allure-js-commons";

// Função auxiliar (arrow function) para anexar detalhes da requisição e resposta no Allure
const anexarLogApi = (titulo, dados) => {
  allure.attachment(titulo, JSON.stringify(dados, null, 2), "application/json");
};

// Comando customizado para criar usuário (POST /usuarios)
// "dados = {}" evita erro caso o comando seja chamado sem argumentos
Cypress.Commands.add("criarUsuario", (dados = {}) => {
  // Monta o payload usando o valor recebido em "dados" ou gerando via Faker com "??"
  const payload = {
    nome: dados.nome ?? faker.person.fullName(),
    email: dados.email ?? faker.internet.email(),
    password: dados.password ?? faker.internet.password({ length: 8 }),
    administrador: dados.administrador ?? "true",
  };

  // Envia a requisição POST
  cy.request({
    method: "POST",
    url: "/usuarios",
    body: payload,
    failOnStatusCode: false,
  }).then((res) => {
    anexarLogApi(`POST /usuarios - Status ${res.status}`, {
      request: payload,
      status: res.status,
      response: res.body,
    });

    cy.wrap(res);
  });
});

// Comando customizado para buscar usuário por ID (GET /usuarios/{id})
Cypress.Commands.add("buscarUsuario", (id) => {
  cy.request({
    method: "GET",
    url: `/usuarios/${id}`,
    failOnStatusCode: false,
  }).then((res) => {
    anexarLogApi(`GET /usuarios/${id} - Status ${res.status}`, {
      status: res.status,
      response: res.body,
    });

    cy.wrap(res);
  });
});

// Comando customizado para atualizar usuário (PUT /usuarios/{id})
// "dados = {}" evita erro caso o comando seja chamado sem body
Cypress.Commands.add("atualizarUsuario", (id, dados = {}) => {
  cy.request({
    method: "PUT",
    url: `/usuarios/${id}`,
    body: dados,
    failOnStatusCode: false,
  }).then((res) => {
    anexarLogApi(`PUT /usuarios/${id} - Status ${res.status}`, {
      request: dados,
      status: res.status,
      response: res.body,
    });

    cy.wrap(res);
  });
});

// Comando customizado para deletar usuário (DELETE /usuarios/{id})
Cypress.Commands.add("deletarUsuario", (id) => {
  cy.request({
    method: "DELETE",
    url: `/usuarios/${id}`,
    failOnStatusCode: false,
  }).then((res) => {
    anexarLogApi(`DELETE /usuarios/${id} - Status ${res.status}`, {
      status: res.status,
      response: res.body,
    });

    cy.wrap(res);
  });
});
```

#### 7. Execução Headless e geração do relatório no terminal

```bash
# Executa apenas uma spec específica em modo Headless
npx cypress run --spec "cypress/e2e/api/usuarios-crud.cy.js"

# Executa toda a suíte de API pelo script do package.json
npm run cy:run

# Compila os resultados brutos (allure-results/) em HTML (allure-report/)
npm run allure:generate

# Abre o dashboard interativo do Allure Report no navegador
npm run allure:open
```

---

### 🛠️ Atividades Práticas

1. Instalar `allure-cypress` e `allure-commandline` (`-D` / `--save-dev`) e configurar `cypress.config.js`, `cypress/support/e2e.js` e `.gitignore`.
2. Adicionar os scripts `cy:open`, `cy:run`, `allure:generate` e `allure:open` no `package.json`.
3. Criar a função auxiliar `anexarLogApi` no `cypress/support/commands.js` e aplicar o `allure.attachment()` nos comandos `criarUsuarioApi`, `buscarUsuarioApi`, `atualizarUsuarioApi` e `deletarUsuarioApi` (lembrando do `cy.wrap(res)` ao final para manter o encadeamento).
4. Executar uma spec isolada com `--spec` e depois toda a suíte com `npm run cy:run`.
5. Gerar e abrir o dashboard (`npm run allure:generate` + `npm run allure:open`) e conferir na aba **Suites** os anexos JSON de cada requisição.

📹 **Assista à aula prática e demonstração do Módulo 6:**
<br>
[![Sprint 09 | Módulo 06: Execução Headless, Allure Report e Logs de API no Cypress 16.6.0](https://img.youtube.com/vi/y2AlZT68q4Y/maxresdefault.jpg)](https://youtu.be/y2AlZT68q4Y)

---

## 📓 Módulo 07: Projeto Final — Análise de Swagger e Suíte Completa de Usuários

### 🎯 Objetivo

Analisar a documentação do **Swagger da API ServeRest** (`https://serverest.dev/swagger?lang=en`), mapear o escopo completo do recurso `/usuarios` e automatizar uma suíte de testes de nível profissional utilizando tudo o que foi construído na **Sprint 09**:

- **Custom Commands** (`criarUsuario`, `buscarUsuario`, `atualizarUsuario`, `deletarUsuario`);
- **Faker** (massa dinâmica sem depender de dados fixos);
- **Fixtures** (mensagens esperadas centralizadas);
- **Logs de API em JSON** anexados automaticamente no **Allure Report**;
- **Execução Headless** via terminal (`npm run cy:run`).

---

📹 **Assista à aula prática e demonstração do Módulo 7:**
<br>
[![Sprint 09 | Módulo 07: Projeto Final — Análise de Swagger e Suíte Completa de API (Cypress 16.6.0)](https://img.youtube.com/vi/W4RThpYTFB8/maxresdefault.jpg)](https://youtu.be/W4RThpYTFB8)

---

### 🔍 Análise do Swagger (`/usuarios`) e Escopo do Projeto Final

Antes de escrever código, analise o contrato no Swagger (`POST /usuarios`, `GET /usuarios/{_id}`, `PUT /usuarios/{_id}` e `DELETE /usuarios/{_id}`) para levantar os cenários **positivos**, **negativos** e as **validações de regra de negócio**.

#### 1. `POST /usuarios` — Criar Usuário (Cobertura Completa)

| Tipo         | Cenário                                 | Payload / Condição                                             | Status Esperado | Validação Principal                                                                |
| :----------- | :-------------------------------------- | :------------------------------------------------------------- | :-------------: | :--------------------------------------------------------------------------------- |
| **Positivo** | Criar usuário administrador com sucesso | Dados válidos + `administrador: "true"`                        |      `201`      | Mensagem de sucesso + `_id` (16 chars) + **Double Check no `GET /usuarios/{_id}`** |
| **Positivo** | Criar usuário comum com sucesso         | Dados válidos + `administrador: "false"`                       |      `201`      | Mensagem de sucesso + `_id` (16 chars) + **Double Check no `GET /usuarios/{_id}`** |
| **Negativo** | E-mail já cadastrado (duplicidade)      | Criar um usuário e enviar o mesmo `email` em um segundo `POST` |      `400`      | `"Este email já está sendo usado"`                                                 |
| **Negativo** | Campos obrigatórios ausentes            | Enviar `{}` (body vazio)                                       |      `400`      | Mensagens obrigatórias para `nome`, `email`, `password` e `administrador`          |
| **Negativo** | E-mail em formato inválido              | `email: "email-invalido"`                                      |      `400`      | `"email deve ser um email válido"`                                                 |
| **Negativo** | `administrador` com valor inválido      | `administrador: "talvez"` ou booleano fora do contrato string  |      `400`      | `"administrador deve ser 'true' ou 'false'"`                                       |

#### 2. `GET /usuarios/{_id}` — Double Check e Consulta

| Tipo         | Cenário                    | Condição                                | Status Esperado | Validação Principal                                                             |
| :----------- | :------------------------- | :-------------------------------------- | :-------------: | :------------------------------------------------------------------------------ |
| **Positivo** | Double check pós-criação   | Consultar o `_id` retornado pelo `POST` |      `200`      | Confirmar persistência dos campos `nome`, `email`, `password` e `administrador` |
| **Negativo** | Buscar usuário inexistente | Enviar um `_id` inválido/inexistente    |      `400`      | `"Usuário não encontrado"`                                                      |

#### 3. `PUT /usuarios/{_id}` — Atualização

| Tipo         | Cenário                              | Condição                                                                              | Status Esperado | Validação Principal                                                |
| :----------- | :----------------------------------- | :------------------------------------------------------------------------------------ | :-------------: | :----------------------------------------------------------------- |
| **Positivo** | Atualizar dados de usuário existente | Criar usuário via `POST`, atualizar `nome` (com `...dadosAtuais`) e validar alteração |      `200`      | `"Registro alterado com sucesso"` + confirmar novo `nome` no `GET` |

#### 4. `DELETE /usuarios/{_id}` — Exclusão

| Tipo         | Cenário                   | Condição                                                                 | Status Esperado | Validação Principal                                                                     |
| :----------- | :------------------------ | :----------------------------------------------------------------------- | :-------------: | :-------------------------------------------------------------------------------------- |
| **Positivo** | Excluir usuário existente | Criar usuário via `POST`, executar `DELETE` e confirmar remoção no `GET` |      `200`      | `"Registro excluído com sucesso"` + `GET` retornando `400` (`"Usuário não encontrado"`) |

---

### 📂 Estrutura Recomendada para o Projeto Final

```text
cypress/
├── e2e/
│   └── api/
│       └── usuarios-projeto-final.cy.js   # Suíte final (POST positivos/negativos, GET, PUT, DELETE)
├── fixtures/
│   └── mensagens-api.json                 # Mensagens esperadas da API (Swagger)
└── support/
    ├── commands.js                        # Custom Commands + arrow function anexarLogApi (Allure)
    └── e2e.js                             # Importação de ./commands e allure-cypress
```

### 📝 Atualizando `cypress/fixtures/mensagens-api.json`

Adicione as mensagens de erro mapeadas na análise do Swagger:

```json
{
  "cadastroSucesso": "Cadastro realizado com sucesso",
  "registroAlterado": "Registro alterado com sucesso",
  "registroExcluido": "Registro excluído com sucesso",
  "usuarioNaoEncontrado": "Usuário não encontrado",
  "emailJaUsado": "Este email já está sendo usado",
  "nomeObrigatorio": "nome é obrigatório",
  "emailObrigatorio": "email é obrigatório",
  "emailInvalido": "email deve ser um email válido",
  "passwordObrigatorio": "password é obrigatório",
  "administradorObrigatorio": "administrador é obrigatório",
  "administradorInvalido": "administrador deve ser 'true' ou 'false'"
}
```

---

### 🛠️ Atividades Práticas (Checklist de Entrega)

1. **Analisar o Swagger** de `/usuarios` e conferir todos os status codes e mensagens obrigatórias.
2. **Atualizar a fixture `mensagens-api.json`** com todas as mensagens positivas e negativas.
3. **Criar o arquivo `usuarios-projeto-final.cy.js`** organizando os testes em `describe` ou `context` (`POST`, `GET`, `PUT`, `DELETE`).
4. **Garantir independência dos testes:** sempre criar a própria massa com `cy.criarUsuario()` e excluir ao final com `cy.deletarUsuario()`.
5. **Reutilizar os Custom Commands** com `anexarLogApi` (Allure) e `cy.wrap(res)` — sem `cy.request()` cru no arquivo `.cy.js`.
6. **Rodar em modo Headless e gerar o relatório:**
   ```bash
   npm run cy:run
   npm run allure:generate
   npm run allure:open
   ```
7. **Validar no Allure Report (aba Suites):** confirmar que todos os cenários passaram e que cada requisição possui seu anexo JSON de `request`, `status` e `response`.

### 🌟 Desafio Extra (Diferencial de Portfólio)

- Validar o **double check do `PUT`**: após alterar o `nome`, fazer um `GET /usuarios/{_id}` e confirmar que o novo nome foi realmente persistido no banco.
- Incluir um teste negativo no `POST` tentando criar usuário com **e-mail já existente**, usando o e-mail de um usuário recém-criado e limpando a massa ao final.
- Subir o projeto no **GitHub** com um `README.md` documentando o escopo analisado no Swagger e os comandos para execução.

---

### 📁 Nome Recomendado para o Repositório no GitHub

Para manter o padrão da **Trilha QA Academy**, recomendamos usar:

- **`sprint-09-cypress-api`** _(padrão recomendado para entrega)_

Caso queira personalizar o nome pensando no seu portfólio no GitHub e LinkedIn, você também pode optar por:

- **`serverest-api-cypress`** _(curto, direto e ótimo para portfólio)_
- **`qa-api-automation-serverest`** _(deixa claro o papel de QA e o tipo de automação)_
- **`cypress-api-serverest-allure`** _(destaca as duas principais ferramentas da stack)_

---

### 📄 Template do `.gitignore`

Salve na raiz do projeto com o nome exato `.gitignore`:

```gitignore
# Dependências
node_modules/

# Cypress (evidências e downloads gerados localmente)
cypress/screenshots/
cypress/videos/
cypress/downloads/

# Allure Report
allure-results/
allure-report/

# Variáveis de ambiente e segredos
.env
.env.*

# Logs
*.log
npm-debug.log*

# Sistema Operacional (macOS)
.DS_Store

# Editor (VS Code)
.vscode/
```

---

### ✍️ Dicas para um `README.md` de Destaque no seu Projeto

Um bom `README.md` transforma o seu projeto de estudo em um **case de portfólio** para recrutadores. Inclua:

1. **Título e Resumo:** explique em 2 linhas que o projeto automatiza testes de API no **ServeRest** com **Cypress 16.6.0** e **Allure Report**.
2. **Tecnologias Utilizadas:** Cypress, JavaScript, Faker, Fixtures, Custom Commands e Allure Report.
3. **Cenários Cobertos:** copie ou resuma a tabela de cenários positivos e negativos do `/usuarios` levantada na análise do Swagger.
4. **Como Executar o Projeto:** liste os comandos `npm install`, `npm run cy:run`, `npm run allure:generate` e `npm run allure:open`.
5. **Evidências:** adicione um print do terminal (`All specs passed!`) e/ou do dashboard do **Allure Report** mostrando os logs de API em JSON.

---

### ⬆️ Como Enviar seu Projeto para o GitHub

1. **Crie um repositório vazio no GitHub** (sem marcar `README` ou `.gitignore`, pois você já tem os arquivos locais) com o nome escolhido.
2. **No terminal**, dentro da pasta do projeto, execute:

```bash
# 1. Inicializa o repositório Git local
git init

# 2. Adiciona todos os arquivos (respeitando o .gitignore)
git add .

# 3. Confere o que será enviado (garanta que node_modules/ e allure-results/ NÃO apareçam)
git status

# 4. Faz o primeiro commit
git commit -m "feat: projeto final sprint 09 - automacao de api serverest com cypress e allure"

# 5. Garante que a branch principal se chama main
git branch -M main

# 6. Conecta o projeto local ao repositório no GitHub (substitua pela sua URL)
git remote add origin [https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git](https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git)

# 7. Envia os arquivos para o GitHub
git push -u origin main
```

---

### 🚀 Como Enviar seu Projeto para Aprovação

Após concluir o **Merge** do seu Pull Request na branch `main`, registre a entrega oficial do seu projeto:

1. Acesse a aba **Issues** do repositório oficial da Trilha QA Academy:  
   👉 **[Enviar Projeto na Aba Issues](https://github.com/AlexandreTI-AUT/trilha-qa-academy/issues)**
2. Clique no botão **`New issue`**.
3. Preencha o título seguindo o padrão:  
   `[Entrega Sprint 09] Projeto Cypress API - Seu Nome Completo`
4. Na descrição, informe o link do seu repositório público (`sprint-09-cypress-api`) e o link do Pull Request mergeado na `main` (opcional: adicione um print do terminal com `All specs passed!` ou do dashboard do Allure Report), depois clique em **`Submit new issue`**.
