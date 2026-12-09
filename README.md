# Formulario-HTML

Tela de **login** feita em HTML, CSS e JavaScript, com campos de e-mail e senha e link de "Esqueceu a senha?".

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Demonstração

🔗 **Site no ar:** https://formulario-html-ebon.vercel.app

## O que o projeto faz

- Formulário de login com campos de **e-mail** e **senha**;
- Link **"Esqueceu a senha?"**;
- O JavaScript (`script.js`) envia os dados do formulário via `POST` para a API de testes [reqres.in](https://reqres.in/api/login), apenas para fins de estudo — não há autenticação real nem conta de usuário.

## Tecnologias

- **HTML5** — estrutura do formulário (`index.html`);
- **CSS3** — estilização da tela (`style.css`);
- **JavaScript** — envio dos dados do formulário (`script.js`).

## Como visualizar

É um site estático, sem build nem dependências para instalar. Basta abrir o arquivo `index.html` no navegador, ou servir a pasta localmente:

```bash
# na raiz do projeto
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Estrutura de pastas

```
├── index.html   # Tela de login
├── style.css    # Estilos da tela
├── script.js    # Envio do formulário
└── README.md
```
