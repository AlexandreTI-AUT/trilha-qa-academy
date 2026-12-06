![Banner Trilha QA Academy](../../assets/images/banner-site.jpg)

# 🚀 Sprint 07 — JavaScript para QA: Introdução à Lógica de Programação

## 🎯 Objetivo da Sprint

Capacitar o profissional de QA nos fundamentos essenciais da lógica de programação com **JavaScript** e **Node.js** dentro do **VS Code**. O objetivo é garantir que o aluno domine variáveis, estruturas de decisão, laços de repetição, funções tradicionais e _Arrow Functions_, manipulação de arrays e objetos, além do funcionamento assíncrono do JavaScript (`async` / `await`) aplicados a cenários reais de testes — preparando a base técnica necessária antes de avançar para frameworks modernos de automação (como Playwright e Cypress).

---

### 📖 Módulo 1: Instalação do Node.js, Ambiente VS Code e Primeiros Passos

#### 1. O que é Node.js e como instalá-lo?

**Teoria:**

- **JavaScript:** Linguagem padrão da web e base dos principais frameworks modernos de automação de testes UI e API (Playwright, Cypress, WebdriverIO, K6).
- **Node.js:** Ambiente de execução (_runtime_) que permite rodar códigos JavaScript diretamente no terminal da sua máquina (fora do navegador), além de gerenciar bibliotecas e pacotes de teste via **NPM** (_Node Package Manager_).
- **Visual Studio Code (VS Code):** Editor de código onde escreveremos nossos scripts e executaremos os testes no terminal integrado.

**Passo a passo para instalar o Node.js:**

1. Acesse o site oficial **[nodejs.org](https://nodejs.org/)**.
2. Baixe sempre a versão **LTS** (_Long Term Support_ — versão estável e recomendada para projetos corporativos).
3. Execute o instalador mantendo as opções padrão (ele instala o `node` e o `npm` juntos).
4. Feche e reabra o terminal (ou o VS Code) e valide a instalação com os comandos abaixo:

**Exemplo 1.1: Validando a instalação do Node.js (`Terminal`)**

```bash
# Conferir as versões instaladas no terminal do VS Code
node -v
npm -v
```

**Exemplo 1.2: Executando o primeiro script (`01-hello-qa.js`)**

```javascript
console.log("🚀 Node.js instalado e rodando no VS Code!");
console.log("Trilha QA Academy - Sprint 07: JavaScript para QA");
```

```bash
# Comando para executar o arquivo no terminal
node 01-hello-qa.js
```

#### 📝 Atividade Prática — Módulo 1

1. Instale o **Node.js (versão LTS)** na sua máquina e valide com `node -v` e `npm -v`.
2. Crie a pasta `sprint-07-js-qa`, abra no **VS Code** (`code .`) e crie o arquivo `atividade-01.js`.
3. Imprima no terminal com `console.log()` o seu nome completo, seu objetivo na área de QA e a versão do Node.js instalada.
4. Execute com `node atividade-01.js`.

📹 **Assista à aula prática e demonstração do Módulo 1:**
<br>
[![Módulo 01: JavaScript para QA — Instalação do Node.js, VS Code e Primeiros Passos](https://img.youtube.com/vi/9RFx9MBM5Ss/maxresdefault.jpg)](https://youtu.be/9RFx9MBM5Ss)

---

### 📖 Módulo 2: Variáveis, Tipos de Dados e Operadores Aplicados a Testes

#### 1. Declarando Variáveis (`const` e `let`)

**Teoria:**

- **`const`:** Usada para valores que **não mudam** durante a execução do teste (ex.: URL base da aplicação, e-mail de usuário fixo, timeout padrão). É a escolha padrão na automação.
- **`let`:** Usada para valores que **podem mudar** ao longo do fluxo (ex.: contador de tentativas, status atual de um pedido, saldo após compra).
- _(Evite `var` em códigos modernos, pois possui problemas de escopo)._

#### 2. Tipos Primitivos Essenciais para QA

- **`String`:** Textos entre aspas (`"Login realizado com sucesso"`, `'Admin'`). Usada para validar mensagens na tela e payloads.
- **`Number`:** Números inteiros ou decimais (`200`, `404`, `199.90`). Usado para Status Code HTTP, preços e quantidades.
- **`Boolean`:** Valores lógicos (`true` ou `false`). Base de toda asserção/validação em testes automatizados (ex.: botão está visível? `true`).

#### 3. Operadores de Comparação e Lógicos

- **Comparação Estrita (`===` e `!==`):** Compara **valor e tipo** (ex.: `200 === 200` é `true`; `200 === "200"` é `false`). Na automação, sempre priorize `===` para evitar falsos positivos.
- **Relacionais:** `>`, `<`, `>=`, `<=`.
- **Lógicos:** `&&` (E — todas as condições devem ser verdadeiras), `||` (OU — pelo menos uma condição verdadeira), `!` (NÃO — inverte o valor booleano).

**Exemplo 2.1: Simulando massa de dados e validações de login (`02-variaveis-operadores.js`)**

```javascript
const urlBase = "[https://www.saucedemo.com/](https://www.saucedemo.com/)";
const usuarioValido = "standard_user";
let tentativasLogin = 1;
let usuarioBloqueado = false;
const statusCodeRetornado = 200;

// Template String (crase) para montar logs dinâmicos
console.log(`Acessando ${urlBase} com o usuário ${usuarioValido}`);

// Validações lógicas
const statusOk = statusCodeRetornado === 200;
const podeLogar = statusOk && !usuarioBloqueado && tentativasLogin <= 3;

console.log("Status HTTP é 200?", statusOk);
console.log("Usuário apto para autenticar?", podeLogar);
```

#### 📝 Atividade Prática — Módulo 2

1. Crie o arquivo `atividade-02.js` no VS Code.
2. Declare variáveis para simular a validação de um carrinho de compras:
   - `const nomeProduto = "Teclado Mecânico";`
   - `const precoUnitario = 250.00;`
   - `let quantidade = 2;`
   - `const cupomDescontoAplicado = true;`
3. Calcule o `valorTotal` multiplicando `precoUnitario * quantidade`.
4. Crie uma expressão booleana `freteGratis` que seja `true` apenas se o `valorTotal >= 300` **E** `cupomDescontoAplicado === true`.
5. Exiba todas as informações e o resultado de `freteGratis` usando _Template Strings_ (`console.log(...)`).

📹 **Assista à aula prática e demonstração do Módulo 2:**
<br>
[![Módulo 02: JavaScript para QA — Variáveis, Tipos de Dados e Operadores Aplicados a Testes](https://img.youtube.com/vi/jTwW17PIS3c/maxresdefault.jpg)](https://youtu.be/jTwW17PIS3c)

---

### 📖 Módulo 3: Estruturas Condicionais (`if / else`) — Tomada de Decisão nos Testes

#### 1. Validando Comportamentos Esperados

**Teoria:**
Na automação de testes, frequentemente precisamos tomar decisões com base no estado da tela ou na resposta de uma API: _"Se o status code for 200, o teste passou; senão, registre uma falha"_. Para isso usamos `if`, `else if` e `else`.

**Exemplo 3.1: Validando retorno de API e regra de negócio (`03-condicionais.js`)**

```javascript
const statusCode = 401;
const mensagemTela = "Credenciais inválidas";

if (statusCode === 200) {
  console.log("✅ PASSOU: Usuário autenticado com sucesso!");
} else if (statusCode === 401) {
  console.log("⚠️ FALHA ESPERADA (401): Bloqueio de acesso validado.");
  if (mensagemTela === "Credenciais inválidas") {
    console.log("✅ PASSOU: Mensagem de erro exibida corretamente.");
  }
} else {
  console.log(`❌ FALHA INESPERADA: Status retornado foi ${statusCode}`);
}
```

#### 📝 Atividade Prática — Módulo 3

1. Crie o arquivo `atividade-03.js` no VS Code.
2. Crie uma variável `const tempoRespostaMs = 850;` (simulando o tempo de resposta de uma API em milissegundos).
3. Implemente uma estrutura `if / else if / else` seguindo os critérios de performance (SLA):
   - Se `tempoRespostaMs <= 500`: exibir `"✅ Performance Excelente (Dentro do SLA ideal)"`;
   - Se `tempoRespostaMs > 500 && tempoRespostaMs <= 1000`: exibir `"⚠️ Performance Aceitável (Alerta de lentidão)"`;
   - Caso contrário (`> 1000`): exibir `"❌ Falha de SLA: Tempo de resposta acima do limite!"`.
4. Altere o valor de `tempoRespostaMs` (ex.: `300`, `850`, `1500`) e rode o script para testar os três cenários.

📹 **Assista às aulas práticas e demonstrações do Módulo 3:**

**Aula 01 — Estruturas Condicionais (`if` / `else`) na Automação:**
<br>
[![Módulo 03: JavaScript para QA — Estruturas Condicionais (if / else) na Automação](https://img.youtube.com/vi/-8fp3ZL98Oo/maxresdefault.jpg)](https://youtu.be/-8fp3ZL98Oo)

**Aula 02 — Na Prática: Por que só o `if` funcionou? Testando todos os cenários:**
<br>
[![Módulo 03: JavaScript para QA — Entendendo na Prática o if, else if e else](https://img.youtube.com/vi/-KUd0rsVWm4/maxresdefault.jpg)](https://youtu.be/-KUd0rsVWm4)

---

### 📖 Módulo 4: Estruturas de Repetição (`for` e `while`) — Executando Testes em Lote

#### 1. Iterando sobre Cenários e Tentativas

**Teoria:**

- **`for`:** Ideal quando sabemos exatamente quantas vezes queremos repetir uma ação (ex.: testar 5 perfis de usuários ou percorrer uma lista de elementos na tela).
- **`while`:** Ideal quando repetimos uma ação **enquanto** uma condição for verdadeira (ex.: aguardar um elemento carregar na página até atingir o limite de tentativas).

**Exemplo 4.1: Simulando tentativas de carregamento e lote de testes (`04-loops.js`)**

```javascript
// 1. Laço FOR: Executando 3 ciclos de teste de fumaça (Smoke Test)
for (let execucao = 1; execucao <= 3; execucao++) {
  console.log(`Executando bateria de teste #${execucao}...`);
}

// 2. Laço WHILE: Simulando espera (polling) pelo carregamento de um botão
let tentativa = 1;
let botaoVisivel = false;

while (tentativa <= 3 && !botaoVisivel) {
  console.log(`Verificando visibilidade do botão (Tentativa ${tentativa})...`);
  if (tentativa === 3) {
    botaoVisivel = true;
    console.log("✅ Botão encontrado na tela!");
  }
  tentativa++;
}
```

#### 📝 Atividade Prática — Módulo 4

1. Crie o arquivo `atividade-04.js` no VS Code.
2. Utilize um laço `for` que conte de `1` até `10` representando 10 IDs de pedidos gerados no sistema.
3. Dentro do laço, use uma estrutura condicional (`if / else`) para verificar se o ID é par ou ímpar (dica: use o operador de resto `id % 2 === 0`):
   - Se for par, exiba: `"Pedido #X enviado para fila de pagamento automático"`;
   - Se for ímpar, exiba: `"Pedido #X enviado para análise antifraude"`.

📹 **Assista à aula prática e demonstração do Módulo 4:**
<br>
[![Módulo 04: JavaScript para QA — Estruturas de Repetição (for e while) na Automação](https://img.youtube.com/vi/qd-4xt0R340/maxresdefault.jpg)](https://youtu.be/qd-4xt0R340)

---

### 📖 Módulo 5: Funções Tradicionais vs. Arrow Functions (`() => {}`)

#### 1. Reutilizando Lógica na Automação de Testes

**Teoria:**
Na automação de testes, não repetimos o mesmo código em dezenas de testes diferentes. Encapsulamos ações repetitivas (como realizar login, gerar massa de dados ou validar mensagens) dentro de **funções**. Em JavaScript moderno, existem duas formas principais de escrever funções:

- **Função Tradicional (`function`):** Declaração clássica, muito usada para criar métodos nomeados e helpers explícitos.
- **Arrow Function (`() => {}`):** Sintaxe moderna, curta e muito utilizada em callbacks (`.forEach()`, `.map()`, `.filter()`) e nos blocos de teste de frameworks como Playwright e Cypress (`test('...', () => { ... })`).

**Exemplo 5.1: Comparando Função Tradicional e Arrow Function na prática (`05-funcoes.js`)**

```javascript
// 1. Função Tradicional (function)
function validarStatusCode(esperado, atual) {
  if (esperado === atual) {
    return "✅ PASSOU: Status Code validado com sucesso!";
  }
  return `❌ FALHOU: Esperado ${esperado}, mas recebeu ${atual}`;
}

// 2. Arrow Function () => {} (Sintaxe moderna)
const calcularDesconto = (valor, percentual) => {
  const desconto = valor * (percentual / 100);
  return valor - desconto;
};

// 3. Arrow Function reduzida (retorno implícito em uma linha)
const formatarEmailQA = (usuario) => `${usuario.toLowerCase()}@trilhaqa.com.br`;

// Executando e exibindo os resultados
console.log(validarStatusCode(200, 200));
console.log(validarStatusCode(201, 400));
console.log("Valor com desconto: R$", calcularDesconto(250, 20));
console.log("E-mail gerado:", formatarEmailQA("Alexandre"));
```

#### 📝 Atividade Prática — Módulo 5

1. Crie o arquivo `atividade-05.js` no VS Code.
2. Crie uma **Função Tradicional** `verificarAcesso(usuarioAtivo, perfil)` que retorne `"Acesso liberado"` apenas se `usuarioAtivo === true` e `perfil === "QA"`; caso contrário, retorne `"Acesso bloqueado"`.
3. Crie uma **Arrow Function** `calcularTempoMedio(tempoTotalMs, qtdRequisicoes)` que retorne a divisão `tempoTotalMs / qtdRequisicoes`.
4. Chame ambas as funções com diferentes cenários e imprima os retornos no terminal.

📹 **Assista à aula prática - Módulo 5 (Parte 1: Funções Tradicionais):**
<br>
[![Módulo 05 (Parte 1): JavaScript para QA — Funções Tradicionais (function)](https://img.youtube.com/vi/zsS9Y-AerAI/maxresdefault.jpg)](https://youtu.be/zsS9Y-AerAI)

📹 **Assista à aula prática — Módulo 5 (Parte 2: Arrow Functions):**
<br>
[![Módulo 05 (Parte 2): JavaScript para QA — Arrow Functions na Prática](https://img.youtube.com/vi/uXMu2gQEmd8/maxresdefault.jpg)](https://youtu.be/uXMu2gQEmd8)

---

### 📖 Módulo 6: Arrays e Objetos — Manipulando Massas de Dados e Payloads JSON

#### 1. Arrays (Listas) e Objetos (Chave-Valor)

**Teoria:**

- **Arrays (`[]`):** Listas ordenadas de itens (ex.: lista de perfis de teste, lista de produtos no carrinho, lista de mensagens de erro). Possuem métodos poderosos como `.push()`, `.length`, `.includes()` e `.forEach()`.
- **Objetos (`{}`):** Estruturas de **chave e valor** que representam entidades reais e são idênticas ao formato **JSON** usado em testes de API REST.

**Exemplo 6.1: Manipulando massa de dados de usuários (Data-Driven Testing) (`06-arrays-objetos.js`)**

```javascript
// Lista (Array) de Objetos simulando uma massa de dados JSON para Data-Driven Testing
const massaUsuarios = [
  { usuario: "standard_user", perfil: "Padrão", ativo: true },
  { usuario: "locked_out_user", perfil: "Bloqueado", ativo: false },
  { usuario: "performance_glitch_user", perfil: "Lento", ativo: true },
];

console.log(`Total de cenários na massa de dados: ${massaUsuarios.length}`);

// Percorrendo cada objeto da lista com forEach e Arrow Function
massaUsuarios.forEach((item) => {
  const status = item.ativo ? "Pode autenticar" : "Deve exibir bloqueio";
  console.log(
    `Usuário: ${item.usuario} | Perfil: ${item.perfil} -> Comportamento: ${status}`,
  );
});
```

#### 📝 Atividade Prática — Módulo 6

1. Crie o arquivo `atividade-06.js` no VS Code.
2. Crie um array chamado `suiteDeTestes` contendo **4 objetos**, onde cada objeto representa um caso de teste com as propriedades:
   - `id` (ex.: `"CT-01"`)
   - `titulo` (ex.: `"Login com sucesso"`)
   - `status` (`"PASS"` ou `"FAIL"`)
3. Percorra o array usando `.forEach()` com uma _Arrow Function_, exiba o relatório de cada teste no terminal e conte quantos testes passaram (`PASS`) e quantos falharam (`FAIL`), imprimindo o resumo final da execução.

📹 **Assista à aula prática e demonstração do Módulo 6:**
<br>
[![Módulo 06: JavaScript para QA — Arrays e Objetos (Massas de Dados e JSON)](https://img.youtube.com/vi/-GJwjuN6nu8/maxresdefault.jpg)](https://youtu.be/-GJwjuN6nu8)

---

### 📖 Módulo 7: JavaScript Assíncrono (`Promises`, `async` e `await`) — O Segredo da Automação

#### 1. Por que entender Assincronismo é obrigatório para QA?

**Teoria:**
Por natureza, o **JavaScript é uma linguagem assíncrona e não-bloqueante**. Quando você dispara uma requisição para uma API ou manda o navegador clicar em um botão e carregar uma página, o JavaScript **não trava** esperando a resposta: ele inicia a tarefa e continua lendo a próxima linha imediatamente.

Se na automação de testes você tentar validar o texto da tela antes da requisição terminar, o teste vai falhar por **sincronismo**. Para resolver isso de forma limpa e legível, usamos duas palavras-chave fundamentais (que você usará em quase todas as linhas no **Playwright**):

- **`async`:** Declara que uma função executa operações assíncronas.
- **`await`:** Diz ao JavaScript: _"Espere esta linha terminar e devolver a resposta (Promise) antes de avançar para a próxima instrução"_.

**Exemplo 7.1: Simulando uma chamada assíncrona de API com `async` / `await` (`07-assincrono.js`)**

```javascript
// Função que simula uma consulta demorada em uma API (leva 2 segundos)
const consultarUsuarioAPI = (idUsuario) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({ id: idUsuario, nome: "Ana Silva", status: 200 });
    }, 2000);
  });
};

// Função assíncrona usando async / await (Padrão Playwright)
const executarTesteAPI = async () => {
  console.log("1. Iniciando requisição GET /usuarios/10...");

  // O await pausa a execução desta função até a API responder
  const resposta = await consultarUsuarioAPI(10);

  console.log("2. Resposta recebida:", resposta);
  if (resposta.status === 200) {
    console.log(`3. ✅ PASSOU: Usuário ${resposta.nome} encontrado!`);
  }
};

executarTesteAPI();
```

#### 📝 Atividade Prática — Módulo 7

1. Crie o arquivo `atividade-07.js` no VS Code.
2. Crie uma **Arrow Function** `simularLoginAssincrono(email)` que retorne uma `Promise` levando `1500` milissegundos (`1.5s`) para resolver com `{ autenticado: true, token: "JWT-998877" }`.
3. Crie uma função `async` chamada `rodarCenarioLogin` que:
   - Imprima `"Enviando credenciais para o servidor..."`;
   - Use `await` para aguardar o retorno de `simularLoginAssincrono("qa@trilha.com")`;
   - Valide com `if` se `retorno.autenticado === true` e exiba o token gerado no terminal.
4. Execute no terminal com `node atividade-07.js` e observe o tempo de espera antes da validação final.

📹 **Assista à aula prática e demonstração do Módulo 7:**
<br>
[![Módulo 07: JavaScript para QA — JavaScript Assíncrono (Promises, async e await)](https://img.youtube.com/vi/LZZ-moLAKio/maxresdefault.jpg)](https://youtu.be/LZZ-moLAKio)

---

### 🏆 Módulo 8: Projeto Prático — Validador de Status HTTP com Array em JavaScript

📹 **Assista à aula prática e passo a passo do Projeto (Módulo 8):**

- **Parte 1 — Criando o Projeto e a Lógica em JavaScript (`validar-rotas.js`):**
  <br>
  [![Sprint 07 | Módulo 08 (Parte 1): Projeto Prático JavaScript para QA — Validador de Status HTTP com Array](https://img.youtube.com/vi/fCUsEtXLWCE/maxresdefault.jpg)](https://youtu.be/fCUsEtXLWCE)

- **Parte 2 — Subindo o Projeto no GitHub, Pull Request e Envio via Issue:**
  <br>
  [![Sprint 07 | Módulo 08 (Parte 2): Subindo o Projeto no GitHub e Enviando para Aprovação](https://img.youtube.com/vi/2orL8YyDYIk/maxresdefault.jpg)](https://youtu.be/2orL8YyDYIk)

---

#### 🎯 Objetivo do Projeto

Consolidar os fundamentos aprendidos na **Sprint 07** construindo um script simples e prático em JavaScript/Node.js (`validar-rotas.js`) que utiliza uma estrutura muito presente no dia a dia da automação de testes: um **Array (`[]`)** de status HTTP retornados por uma aplicação. Você vai percorrer essa lista automaticamente, validar cada resultado com uma **Arrow Function (`=>`)** e condicionais (`if` / `else`), e aplicar na prática o fluxo profissional de **Git & GitHub** aprendido na Sprint 06.

---

#### 📂 Estrutura do Repositório

O projeto deve ser enxuto, organizado em **3 arquivos** na raiz do repositório:

```text
sprint-07-js-qa/
├── .gitignore
├── README.md
└── validar-rotas.js
```

---

#### 🛠️ Passo a Passo Completo para Construir o Projeto

##### Passo 1: Criar o Repositório no GitHub

1. Acesse sua conta no GitHub e clique em **`New repository`**.
2. Preencha o nome do repositório exatamente como **`sprint-07-js-qa`**.
3. Deixe a visibilidade marcada como **Public** (Público).
4. Marque a opção **`Add a README file`** e clique em **`Create repository`**.

##### Passo 2: Clonar o Projeto e Criar a Branch de Desenvolvimento

1. Abra o terminal no seu computador, navegue até a pasta onde guarda seus estudos e clone o repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/sprint-07-js-qa.git](https://github.com/SEU-USUARIO/sprint-07-js-qa.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd sprint-07-js-qa
   ```
3. Crie e mude para a nova branch de desenvolvimento seguindo o padrão profissional:
   ```bash
   git checkout -b feat/validar-rotas
   ```
4. Crie o arquivo principal do projeto e abra a pasta no VS Code:
   ```bash
   touch validar-rotas.js
   code .
   ```

##### Passo 3: Desenvolver a Lógica no `validar-rotas.js`

Dentro do arquivo `validar-rotas.js`, implemente a lógica seguindo estas 3 etapas:

1. **Criar a Massa de Dados (Array):** Declare uma constante chamada `statusRespostas` contendo uma lista (`[]`) com **5 códigos de status HTTP** variados (por exemplo: `200`, `200`, `404`, `200`, `500`).
2. **Criar a Função de Validação:** Declare uma _Arrow Function_ chamada `validarStatus` que receba um `codigo` como parâmetro e utilize `if` / `else`:
   - Se `codigo === 200`, exiba no terminal: `✅ PASSOU: Status 200 OK`
   - Caso contrário (`else`), exiba no terminal: `❌ FALHOU: Status inesperado [codigo]`
3. **Percorrer o Array Automaticamente:** Utilize o método `.forEach()` na lista `statusRespostas` para chamar a função `validarStatus` para cada item da lista.

##### Passo 4: Testar a Execução no Terminal

1. Salve o arquivo `validar-rotas.js` (`Ctrl + S` ou `Cmd + S`).
2. No terminal integrado do VS Code, execute o script com o Node.js:
   ```bash
   node validar-rotas.js
   ```
3. Confirme se todos os 5 itens da lista foram percorridos e se as mensagens de `✅ PASSOU` e `❌ FALHOU` apareceram corretamente.

##### Passo 5: Documentar o `README.md`

1. Abra o arquivo `README.md` no VS Code.
2. Escreva uma descrição clara e objetiva contendo:
   - O título e o objetivo do projeto;
   - O comando necessário para executar o script (`node validar-rotas.js`).

##### Passo 6: Subir as Alterações e Realizar o Merge (Pull Request)

1. Adicione os arquivos modificados e crie o commit:
   ```bash
   git add .
   git commit -m "feat: implementa validador de status HTTP com array"
   ```
2. Envie a branch para o GitHub:
   ```bash
   git push -u origin feat/validar-rotas
   ```
3. Acesse seu repositório no GitHub, clique no botão **`Compare & pull request`**, revise as alterações, clique em **`Create pull request`** e, em seguida, clique em **`Merge pull request`** para integrar o código na branch `main`.

---

#### 🚀 Como Enviar seu Projeto para Aprovação

Após concluir o **Merge** do seu Pull Request na branch `main`, registre a entrega oficial do seu projeto:

1. Acesse a aba **Issues** do repositório oficial da Trilha QA Academy:  
   👉 **[Enviar Projeto na Aba Issues](https://github.com/AlexandreTI-AUT/trilha-qa-academy/issues)**
2. Clique no botão **`New issue`**.
3. Preencha o título seguindo o padrão:  
   `[Entrega Sprint 07] Projeto JS - Seu Nome Completo`
4. Na descrição, informe o link do seu repositório público (`sprint-07-js-qa`) e o link do Pull Request mergeado na `main`, depois clique em **`Submit new issue`**.
