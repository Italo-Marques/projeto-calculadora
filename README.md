# 🧮 Calculadora Web com JavaScript

Uma calculadora web completa e responsiva, desenvolvida como um projeto prático para aprimorar habilidades em **HTML, CSS (com Grid) e JavaScript puro**, aplicando o paradigma de **Programação Orientada a Objetos (POO)**.

### ✨ Funcionalidades

* **Operações Básicas:** Suporta soma (+), subtração (-), multiplicação (X) e divisão (%).
* **Limpeza de Display:** Botão 'C' para limpar completamente todos os valores (`valor-anterior` e `valor-actual`).
* **Deletar:** Botão '←' para apagar o último dígito inserido no `valor-actual`.
* **Números Decimais:** Permite a entrada de números decimais (ponto flutuante) através do botão '.'.
* **Interface Intuitiva:** Layout simples e familiar, fácil de usar.
* **Responsividade:** O design se adapta bem a diferentes tamanhos de tela.

### ⚙️ Tecnologias Utilizadas

O projeto é estruturado em três arquivos principais de JavaScript para separar as responsabilidades:

* **`index.html`:** Estrutura base da aplicação.
* **`index.css`:** Estilização utilizando **CSS Grid** para o layout da calculadora.
* **`index.js`:** Ponto de entrada que inicializa a aplicação, captura eventos (cliques nos botões) e coordena as classes `Display` e `Calculadora`.
* **`Display.js`:** Classe responsável por gerenciar a **interface de usuário (UI)** da calculadora, manipulando os elementos HTML do display (`valor-anterior` e `valor-actual`).
* **`Calculadora.js`:** Classe principal que contém toda a **lógica de cálculo**, como realizar a operação matemática e manter o estado da aplicação (número anterior, número atual, tipo de operação).

### 🚀 Como Rodar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone [LINK_DO_SEU_REPOSITORIO]
    ```
2.  **Acesse a pasta do projeto:**
    ```bash
    cd [NOME_DA_PASTA]
    ```
3.  **Abra o arquivo `index.html`** no seu navegador de preferência.

Você também pode acessar o projeto diretamente através de uma página de hospedagem (GitHub Pages, Netlify, etc.), se desejar publicá-lo online.