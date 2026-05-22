# Visualizador de Perfil do GitHub

## Introdução

Este projeto é um visualizador de perfis do GitHub criado com HTML, CSS e JavaScript. Ele permite consultar informações de um usuário do GitHub, exibir dados do perfil, estatísticas de seguidores e uma lista dos repositórios públicos.

## Funcionalidades

- Pesquisa de usuário por nome do GitHub
- Exibição de foto de perfil, nome e bio
- Contadores de seguidores e seguindo
- Listagem de repositórios com stars, forks, watchers e linguagem
- Interface responsiva para diferentes tamanhos de tela

## Tecnologias utilizadas

- HTML
- CSS
- JavaScript
- GitHub API (fetch)

## Como usar

1. Abra o arquivo `index.html` no navegador.
2. No campo de busca, digite o nome de usuário do GitHub.
3. Clique em "Buscar" ou pressione Enter.
4. O perfil e os repositórios do usuário serão exibidos.

## Estrutura do projeto

- `index.html` - página principal do app
- `src/css/` - estilos do projeto
  - `reset.css` - reset de estilos básicos
  - `style.css` - estilos principais e layout
  - `animations.css` - animações visuais
  - `responsive.css` - estilos para dispositivos menores
- `src/js/` - scripts JavaScript
  - `githubApi.js` - chamadas à API do GitHub
  - `index.js` - lógica de interação e controle principal
  - `profileView.js` - renderização do perfil e repositórios

## Observações

- O app usa o endpoint público da GitHub API, então pode ser limitado pela política de rate limit do GitHub para requisições não autenticadas.
- Se quiser testar localmente com servidor, use um servidor estático simples como o Live Server do VS Code ou `npx serve`.

## Melhorias futuras

- adicionar tratamento de erros mais detalhado
- suportar páginação de repositórios
- adicionar tema claro/escuro
- permitir ver contribuições e informações adicionais do usuário
