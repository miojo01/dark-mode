# 🌗 React Dark Mode - Landing Page IFSC

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![LocalStorage](https://img.shields.io/badge/LocalStorage-Persistente-orange?style=for-the-badge)

Uma Landing Page desenvolvida em React para a divulgação do curso de "Formação Continuada em Programação Frontend" do IFSC. O projeto destaca o uso de **Estados (State)** e **Efeitos Colaterais (Effect)** para criar um tema escuro (Dark Mode) que salva a preferência do usuário.

## 📸 Demonstração

| Light Mode ☀️ | Dark Mode 🌙 |
|:---:|:---:|
| ![Light](./src/assets/code-light.png) | ![Dark](./src/assets/code-dark.png) |
*(Substitua as imagens acima por prints reais da sua tela)*

## 🛠️ Funcionalidades

-   **Alternância de Tema:** Botão interativo para trocar entre modo claro e escuro.
-   **Persistência de Dados:** Uso do `localStorage` para lembrar a preferência do usuário mesmo após recarregar a página ou fechar o navegador.
-   **Ativos Dinâmicos:** -   Troca automática do logo do IFSC (versão clara/escura).
    -   Troca da imagem de exemplo de código.
    -   Alternância de ícones (Sol/Lua).
-   **Links Externos:** Botões funcionais para acesso direto ao Moodle e SIGAA.
-   **Design Responsivo:** Layout adaptável com CSS.

## 🚀 Tecnologias Utilizadas

-   **[React](https://reactjs.org/):** Biblioteca principal.
    -   `useState`: Para gerenciar o estado do tema.
    -   `useEffect`: Para sincronizar o estado com o LocalStorage.
-   **[Boxicons](https://boxicons.com/):** Ícones vetoriais para o botão de tema e estrelas de avaliação.
-   **CSS3:** Estilização de componentes e variáveis de cores para o tema escuro.

## 📦 Como rodar o projeto

Siga os passos abaixo para baixar e executar o projeto em sua máquina:

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/miojo01/dark-mode.git](https://github.com/miojo01/dark-mode.git)
    ```

2.  **Entre na pasta:**
    ```bash
    cd NOME-DO-REPO
    ```

3.  **Instale as dependências:**
    ```bash
    npm install
    ```

4.  **Rode o projeto:**
    ```bash
    npm run dev
    ```

## 🧠 Destaques do Código

A lógica principal deste projeto está na persistência do tema. Ao iniciar, o estado verifica se já existe uma preferência salva:

```javascript
// Inicialização preguiçosa (Lazy Initialization)
const [darkMode, setDarkMode] = useState(() => {
  return localStorage.getItem("darkMode") === "true"
});

// Efeito para salvar a escolha sempre que ela mudar
useEffect(() => {
  localStorage.setItem("darkMode", darkMode);
}, [darkMode]);