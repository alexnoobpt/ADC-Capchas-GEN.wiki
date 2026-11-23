# Intenção do projeto

## Objetivo

Criar uma aplicação de consola em Python que permite a cada utilizador **gerar, guardar e gerir CAPTCHAs** (imagens de verificação humana), incluindo a resolução dos respetivos desafios.

## Âmbito

**Inclui:**
- Criação de conta (username, email validado e password de pelo menos 6 caracteres, guardada com hash) e início de sessão.
- Três tipos de desafio, cada um com 3 níveis de dificuldade:
  - **Texto:** código com letras, dígitos e símbolos; o utilizador responde a uma pergunta sobre ele (ex.: quantas vogais tem).
  - **Emoji:** escolher, entre 9 opções, os emojis de uma categoria.
  - **Matemático:** resolver uma operação.
- Geração de imagens de CAPTCHA (nos de texto, o código é riscado com traços para dificultar a leitura automática).
- Criar, ver, editar e eliminar CAPTCHAs, guardados por utilizador numa base de dados SQLite.
- Visualização da imagem no terminal e download para PNG.
- Comunidade de CAPTCHAs: publicações com votos (like/dislike).
- Testes automáticos com `pytest`.

**Não inclui (por agora):**
- Interface gráfica ou web.
- Integração com sites externos.

## Equipa

| Nome |
|------|
| Guilherme Santos | 
| Guilherme Fortio |
| Alexandre Conceição |
| Tiara Pina |

## Contexto académico

Projeto da disciplina **Ambientes de Desenvolvimento Colaborativo**, com foco em trabalho de equipa, controlo de versões (Git/GitHub), testes e documentação.
