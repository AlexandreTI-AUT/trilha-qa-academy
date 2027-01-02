![Banner Trilha QA Academy](../../assets/images/banner-site.jpg)

# 🤖 Sprint 11: IA Generativa Aplicada a QA

## 🎯 Objetivo da Sprint

Capacitar o aluno a utilizar **IA Generativa (LLMs)** como copiloto técnico no dia a dia de Quality Assurance — do refinamento de requisitos e criação de cenários BDD à geração de massa de dados, automação em Cypress e análise de bugs — sempre com **pensamento crítico**, **validação humana** e **boas práticas de segurança/LGPD**.

> **Regra de ouro desta Sprint:** a IA **acelera** o trabalho repetitivo, mas **não substitui** o olhar crítico do QA. Você continua sendo o responsável técnico pela qualidade do que entrega.

---

## 🌐 Panorama: Principais IAs do Mercado para QA

Não existe uma "única IA melhor para tudo". No mercado, cada ferramenta brilha em um tipo de tarefa:

| Ferramenta             | Categoria                    | Melhor uso no dia a dia de QA                                                                               | Ponto de atenção                                                           |
| :--------------------- | :--------------------------- | :---------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------- |
| **ChatGPT (OpenAI)**   | LLM Generalista              | Refinamento de User Stories, geração de cenários BDD, massa de dados e revisão de textos/bug reports.       | Pode inventar seletores ou regras que não existem no seu sistema.          |
| **Claude (Anthropic)** | LLM Generalista              | Análise de documentos longos, code review cuidadoso e refatoração de código limpo em Cypress/JS.            | Sempre valide se a solução sugerida respeita a arquitetura do seu projeto. |
| **Gemini (Google)**    | LLM Generalista / Multimodal | Análise de requisitos, comparação de telas/prints (ex.: erro visual vs. esperado) e apoio integrado a docs. | Revise sempre termos técnicos específicos da regra de negócio.             |
| **GitHub Copilot**     | Copiloto de Código (IDE)     | Autocomplete em tempo real dentro do **VS Code**, geração rápida de `it()` blocks, Custom Commands e regex. | Sugere código com base no arquivo aberto — revise asserções e waits.       |
| **Cursor / Windsurf**  | IDE com IA Nativa            | Edição de múltiplos arquivos em contexto (ex.: criar teste + Page Object + massa de dados juntos).          | Exige revisão rigorosa via Git Diff antes de commitar.                     |
| **Perplexity**         | Busca com IA                 | Pesquisar erros recentes de bibliotecas, documentação oficial atualizada e boas práticas com fonte citada.  | Confira sempre o link da fonte oficial antes de aplicar no projeto.        |

---

## 📓 Módulo 01: Fundamentos de IA para QA e Engenharia de Prompt

### 🎯 Objetivo

Entender como os modelos de linguagem (LLMs) funcionam na prática, dominar a estrutura de um **prompt profissional** e saber o que **nunca** compartilhar com uma IA pública.

### 🧠 Fórmula do Prompt Profissional (P.C.T.R.F.)

Para sair de respostas genéricas, estruture seus prompts com 5 blocos:

- **P**apel (Role): quem a IA deve atuar _(ex.: "Atue como um QA Sênior...")_
- **C**ontexto: qual é o sistema e a funcionalidade _(ex.: "Aplicação web SauceDemo...")_
- **T**arefa: o que exatamente você quer _(ex.: "Liste cenários de teste de login...")_
- **R**estrições: regras e limites _(ex.: "Use apenas técnicas ISTQB, não invente regras...")_
- **F**ormato de saída: como entregar _(ex.: "Tabela Markdown com ID, Título, Tipo e Resultado Esperado")_

### 💡 Exemplo Prático: Prompt Fraco vs. Prompt Profissional

- **❌ Prompt fraco:** `"Crie testes para uma tela de login."` _(retorna algo raso e genérico)_
- **✅ Prompt profissional:**
  ```text
  Atue como um Engenheiro de QA Sênior.
  Contexto: estou testando a tela de login do e-commerce SauceDemo (usuário e senha obrigatórios, redirecionamento para /inventory.html no sucesso).
  Tarefa: liste 6 cenários de teste cobrindo caminho feliz, negativos e valores limite.
  Restrições: não invente recursos como "esqueci minha senha" ou login social.
  Formato: tabela Markdown com as colunas ID, Cenário, Tipo (Positivo/Negativo) e Resultado Esperado.
  ```

### 🔒 Segurança e Ética (LGPD)

- **Nunca cole em IAs públicas:** chaves de API/tokens, senhas, dados reais de clientes (CPF, e-mail, telefone), logs de produção sem anonimização ou código proprietário confidencial da empresa.
- Use sempre **dados fictícios** (ex.: `@faker-js/faker` ou ambientes de estudo como ServeRest e SauceDemo).

### 🛠️ Atividade Prática

1. Pegue o prompt fraco abaixo:
   > `"Crie testes para o carrinho de compras."`
2. Reescreva esse prompt usando a fórmula **P.C.T.R.F.** (Papel, Contexto, Tarefa, Restrições e Formato), considerando que o sistema é o e-commerce **SauceDemo** (onde o usuário pode adicionar itens, remover itens e ver o contador no ícone do carrinho).
3. Execute o novo prompt em **duas IAs diferentes** (ex.: ChatGPT e Gemini ou Claude) e compare qual entregou cenários mais úteis e sem inventar recursos que não existem (como cupom de desconto ou cálculo de frete).

📹 **Assista à aula do Módulo 1:**
<br>
[![Sprint 11 | Módulo 01: IA Generativa para QA — Fórmula P.C.T.R.F. na Prática (ChatGPT vs. Gemini)](https://img.youtube.com/vi/0K2hoPJ6Eds/maxresdefault.jpg)](https://youtu.be/0K2hoPJ6Eds)

---

## 📓 Módulo 02: IA no Refinamento de Requisitos e Riscos (Shift-Left)

### 🎯 Objetivo

Usar a IA **antes mesmo de o código existir** para encontrar furos, ambiguidades e riscos em User Stories durante o refinamento.

### 💡 Exemplo Prático (SauceDemo — Fluxo de Checkout)

**User Story recebida do PO:**

> _"Como cliente, quero finalizar minha compra informando nome, sobrenome e CEP para receber o pedido."_

**Prompt para análise Shift-Left:**

```text
Atue como um QA Sênior participando de uma reunião de Refinement.
Analise a User Story abaixo:
"Como cliente, quero finalizar minha compra informando nome, sobrenome e CEP para receber o pedido."

1. Liste 5 ambiguidades ou regras de negócio que não estão claras.
2. Liste 5 perguntas objetivas para eu fazer ao PO e ao Dev.
3. Aponte 3 riscos técnicos ou casos de borda (edge cases).
```

_(Resultado típico: questiona formato/máscara de CEP, tamanho máximo dos campos, carrinho vazio, clique duplo no botão finalizar, perda de sessão no meio do checkout, etc.)_

### 🛠️ Atividade Prática

Use a **User Story fictícia abaixo** (ela tem lacunas propositais de negócio e técnicas):

> **US-042 — Recuperação de Senha**  
> _"Como usuário cadastrado, quero recuperar minha senha caso eu a esqueça, para voltar a acessar minha conta no sistema."_  
> **Critérios de Aceite:**
>
> - O usuário deve informar o e-mail na tela de login.
> - O sistema envia um link de redefinição para o e-mail informado.
> - O usuário define uma nova senha e volta a fazer login.

1. Cole essa User Story na IA usando o prompt de _Refinement_ do módulo.
2. Analise as respostas e selecione **5 perguntas** realmente importantes que você levaria para o PO/Dev na reunião _(ex.: o link expira em quanto tempo? O que acontece se o e-mail não existir? Qual a política de senha forte?)_.
3. _(Opcional)_ Compartilhe nos comentários da aula ou no seu `PROMPT_LIBRARY.md` qual furo de requisito mais te surpreendeu.

📹 **Assista à aula do Módulo 2:**
<br>
[![Sprint 11 | Módulo 02: IA no Refinamento de Requisitos e Riscos — Shift-Left (ChatGPT vs. Gemini)](https://img.youtube.com/vi/UlIOz1elPPs/maxresdefault.jpg)](https://youtu.be/UlIOz1elPPs)

---

## 📓 Módulo 03: Geração de Cenários BDD (Gherkin) e Casos de Teste

### 🎯 Objetivo

Acelerar a escrita de cenários **BDD/Gherkin** aplicando técnicas clássicas do **ISTQB** (Partição de Equivalência, Valor Limite e Tabela de Decisão), sempre com revisão humana.

### 💡 Exemplo Prático (Gherkin — Palavras-chave em Inglês + Texto em Português)

**Prompt:**

```text
Atue como um QA especialista em BDD.
A partir dos critérios de aceite de login do SauceDemo (usuário e senha obrigatórios),
escreva um Scenario Outline em Gherkin usando:
- Palavras-chave em inglês (Feature, Scenario Outline, Given, When, Then, Examples)
- Descrições e dados em português
Cubra validação de campos obrigatórios usando a tabela de Examples.
```

**Saída esperada (após revisão crítica do QA):**

```gherkin
Feature: Autenticação de Usuário no SauceDemo

  Scenario Outline: Validar campos obrigatórios no login
    Given que estou na tela de login do SauceDemo
    When preencho o campo usuário com "<usuario>" e senha com "<senha>"
    And clico no botão "Login"
    Then devo visualizar a mensagem de erro "<mensagem>"

    Examples:
      | usuario       | senha        | mensagem                              |
      |               | secret_sauce | Epic sadface: Username is required    |
      | standard_user |              | Epic sadface: Password is required    |
      |               |              | Epic sadface: Username is required    |
```

### 🛠️ Atividade Prática

Use os critérios de aceite abaixo da funcionalidade **Cadastro de Usuário (ServeRest)**:

> **Regra de Negócio — `POST /usuarios` (ServeRest):**
>
> - Campos obrigatórios: `nome`, `email`, `password` e `administrador` (`"true"` ou `"false"`).
> - Não é permitido cadastrar dois usuários com o mesmo `email`.
> - Quando o cadastro é válido, o sistema retorna status `201` e a mensagem `"Cadastro realizado com sucesso"`.

1. Peça à IA para gerar um arquivo `.feature` em **Gherkin** (palavras-chave em inglês: `Feature`, `Scenario Outline`, `Given`, `When`, `Then`, `Examples`; descrições em português) cobrindo sucesso, e-mail duplicado e campos obrigatórios.
2. **Revisão crítica:** remova cenários redundantes, confira se as mensagens batem com a regra acima e salve o resultado revisado em um arquivo `cadastro_usuario.feature`.

📹 **Assista à aula do Módulo 3:**
<br>
[![Sprint 11 | Módulo 03: Geração de Cenários BDD (Gherkin) com IA — ChatGPT vs. Gemini](https://img.youtube.com/vi/8IzNpTxCm20/maxresdefault.jpg)](https://youtu.be/8IzNpTxCm20)

---

## 📓 Módulo 04: Massa de Dados e Testes de API (Postman / ServeRest)

### 🎯 Objetivo

Utilizar IA para gerar **payloads JSON realistas**, cenários negativos de API e validações rápidas para **Postman** e **Cypress API (`cy.request`)**.

### 💡 Exemplo Prático (ServeRest — `POST /usuarios`)

**Prompt:**

```text
Para o endpoint POST /usuarios da API ServeRest, que espera:
{ "nome": "string", "email": "string", "password": "string", "administrador": "true|false" }

Gere:
1. Um JSON válido com dados fictícios.
2. Uma lista com 4 payloads inválidos para testes negativos (campo obrigatório ausente, e-mail inválido, tipo incorreto e string vazia).
3. Um script de validação pm.test para Postman checando status code 201 e a existência do campo "_id".
```

**Exemplo de script `pm.test` revisado:**

```javascript
pm.test("Status code deve ser 201 Created", function () {
  pm.response.to.have.status(201);
});

pm.test("Resposta deve retornar o campo _id", function () {
  const jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property("_id");
  pm.expect(jsonData._id).to.be.a("string").and.not.empty;
});
```

### 🛠️ Atividade Prática

Use o contrato abaixo do endpoint **`POST /produtos`** da API **ServeRest**:

```json
{
  "nome": "Logitech MX Vertical",
  "preco": 470,
  "descricao": "Mouse",
  "quantidade": 381
}
```

> _Regras:_ `nome` não pode ser duplicado; `preco` e `quantidade` devem ser números inteiros; requer token de administrador no header `Authorization`.

1. Peça à IA para gerar **1 payload válido** e **4 payloads negativos** (ex.: `preco` como string, `quantidade` negativa, campo `nome` vazio e payload sem `descricao`).
2. Peça também um script `pm.test` (Postman) ou `cy.request` (Cypress) validando o status `201` e a existência do campo `_id`.
3. Execute os payloads no Postman (ou Cypress) contra o ServeRest e confira se a API se comportou como a IA previu.

📹 **Assista à aula do Módulo 4:**
<br>
[![Sprint 11 | Módulo 04: Massa de Dados e Testes de API com IA — ChatGPT vs. Gemini](https://img.youtube.com/vi/-ZsTA8mIqww/maxresdefault.jpg)](https://youtu.be/-ZsTA8mIqww)

---

## 📓 Módulo 05: IA como Copiloto na Automação com Cypress (e Code Review)

### 🎯 Objetivo

Usar IA (ChatGPT/Claude/Gemini ou **GitHub Copilot** no VS Code) para gerar, refatorar em **Custom Commands** e depurar testes quebrados no **GitHub Actions**.

### 💡 Exemplo Prático 1: Refatoração para Custom Command

**Prompt:**

```text
Refatore o código Cypress abaixo extraindo o login para um Custom Command chamado cy.fazerLogin(usuario, senha) no arquivo cypress/support/commands.js.
Mantenha o código limpo, sem cy.wait() fixo.
```

**Saída revisada (`cypress/support/commands.js`):**

```javascript
Cypress.Commands.add("fazerLogin", (usuario, senha) => {
  cy.visit("[https://www.saucedemo.com/](https://www.saucedemo.com/)");
  cy.get('[data-test="username"]').type(usuario);
  cy.get('[data-test="password"]').type(senha);
  cy.get('[data-test="login-button"]').click();
});
```

### 💡 Exemplo Prático 2: Diagnóstico de Erro no CI (Conectando com a Sprint 10)

Copie apenas o trecho do **stack trace** do job `testes-cypress` no GitHub Actions (sem tokens ou variáveis sensíveis) e peça:

```text
Analise este erro do Cypress rodando em modo headless no GitHub Actions (Linux/ubuntu-latest).
Explique a causa mais provável em linguagem simples e sugira 2 formas de corrigir.
```

### 🛠️ Atividade Prática (Com código repetitivo + erro real de CI)

1. **Refatoração:** cole o trecho abaixo na IA e peça para extrair o fluxo de login para um **Custom Command** (`cy.fazerLogin`) sem usar `cy.wait()`:
   ```javascript
   it("Deve adicionar produto ao carrinho", () => {
     cy.visit("[https://www.saucedemo.com/](https://www.saucedemo.com/)");
     cy.get('[data-test="username"]').type("standard_user");
     cy.get('[data-test="password"]').type("secret_sauce");
     cy.get('[data-test="login-button"]').click();
     cy.wait(2000);
     cy.get('[data-test="add-to-cart-sauce-labs-backpack"]').click();
     cy.get(".shopping_cart_badge").should("have.text", "1");
   });
   ```
2. **Diagnóstico de CI:** simule a análise de um log de erro do GitHub Actions colando este erro na IA e pedindo a causa e a solução:
   ```text
   CypressError: Timed out retrying after 4000ms: Expected to find element: `[data-test="login-btn"]`, but never found it.
   ```

📹 **Assista à aula do Módulo 5:**
<br>
[![Sprint 11 | Módulo 05: IA na Automação com Cypress — Code Review, Refatoração e Log de Erro (ChatGPT vs. Gemini)](https://img.youtube.com/vi/HKN1Itrky68/maxresdefault.jpg)](https://youtu.be/HKN1Itrky68)

---

## 📓 Módulo 06: Reporte de Bugs, Documentação e Alucinações da IA

### 🎯 Objetivo

Transformar anotações rápidas em _Bug Reports_ claros e profissionais — e aprender na prática a identificar **alucinações** da IA antes que virem erro no seu projeto.

### 💡 Exemplo Prático 1: Transformando Anotação em Bug Report Profissional

**Prompt:**

```text
Transforme a anotação abaixo em um Bug Report profissional pronto para o Jira.
Inclua: Título, Ambiente, Pré-condição, Passos para Reproduzir, Resultado Atual, Resultado Esperado e Severidade.

Anotação: "no saucedemo tentei logar com locked_out_user e secret_sauce, apareceu msg de bloqueado mas o botão de login continua clicavel e nao limpa a senha"
```

### 💡 Exemplo Prático 2: Caçando Alucinações da IA (O Olhar Crítico do QA)

Quando você pede à IA um teste para um site sem mandar o HTML real, ela frequentemente **inventa** seletores que não existem — por exemplo, sugerir `cy.get('#btn-entrar')` quando na verdade o botão no **SauceDemo** é `cy.get('[data-test="login-button"]')`.

- **Como evitar:** sempre forneça o trecho real do DOM/HTML, a documentação da API ou o contrato JSON no prompt, e **sempre execute e revise** cada linha gerada.

### 🛠️ Atividade Prática (Com anotação bruta + desafio de alucinação)

1. **Bug Report:** use a anotação rápida abaixo e peça à IA para transformá-la em um **Bug Report profissional** (Título, Ambiente, Pré-condição, Passos, Resultado Atual, Resultado Esperado e Severidade):
   > `"no checkout do saucedemo deixei o campo postal code vazio, cliquei em continue e mesmo assim deixou eu ir pra proxima tela sem erro. testei no chrome macos."`
2. **Caçando a Alucinação:** peça à IA _"Escreva um teste Cypress para fazer login no SauceDemo"_ **sem** enviar o HTML da página. Depois, abra o SauceDemo real, inspecione os elementos com F12/DevTools e anote **qual seletor ou comportamento a IA inventou ou errou**.

📹 **Assista à aula do Módulo 6:**
<br>
_(Espaço reservado para inserção do vídeo e thumbnail do Módulo 6)_

---

## 📓 Módulo 07: Projeto Final — Biblioteca de Prompts + Suíte Turbinada com IA

### 🎯 Objetivo

Aplicar IA Generativa de ponta a ponta em um dos seus repositórios reais (**`sprint-08-cypress-e2e`** ou **`sprint-09-cypress-api`**), documentando seus prompts e o seu pensamento crítico para o mercado.

### 📂 Estrutura Final do Repositório

```text
sprint-09-cypress-api/   (ou sprint-08-cypress-e2e/)
├── .github/workflows/
│   └── ci-cypress.yml         # Pipeline CI/CD ativo (Sprint 10)
├── docs/
│   └── PROMPT_LIBRARY.md      # Seus prompts estruturados (Refinamento, BDD, Massa, Automação e Bug Report)
├── cypress/                   # Testes gerados/refatorados com IA (Custom Commands)
└── README.md                  # Incluindo a seção "O que eu corrigi da IA"
```

### ✅ Checklist de Entrega Final

- [ ] Arquivo **`docs/PROMPT_LIBRARY.md`** com pelo menos **5 prompts estruturados** (P.C.T.R.F.).
- [ ] Cenários **BDD/Gherkin** revisados (palavras-chave em inglês + texto em português).
- [ ] Pelo menos **1 teste ou Custom Command** criado/refatorado com apoio de IA e **passando no GitHub Actions**.
- [ ] Seção **"O que eu corrigi da IA"** no `README.md` mostrando pelo menos 1 ajuste técnico ou alucinação identificada.
- [ ] **Badge verde** do pipeline ativo no topo do `README.md`.

### 🚀 Como Enviar seu Projeto para Aprovação

1. Acesse a aba **Issues** do repositório oficial da Trilha QA Academy:
   👉 **[Enviar Projeto na Aba Issues](https://github.com/AlexandreTI-AUT/trilha-qa-academy/issues)**
2. Clique em **`New issue`** e use o título:
   ```text
   [Entrega Sprint 11] IA Generativa para QA - Seu Nome Completo
   ```
3. Na descrição, informe:
   - Link do seu repositório público;
   - Link do arquivo **`PROMPT_LIBRARY.md`**;
   - Link do Pull Request mergeado na `main` (com o pipeline verde);
   - Um breve resumo de **qual foi a maior lição ou alucinação que você corrigiu da IA**.
4. Clique em **`Submit new issue`**.

📹 **Assista à aula de apresentação do Projeto Final (Módulo 7):**
<br>
_(Espaço reservado para inserção do vídeo e thumbnail do Módulo 7)_
