# Esquema da aplicação

## Fluxo de criação de um CAPTCHA

1. O utilizador escolhe o tipo (Texto, Emoji ou Matemático), a dificuldade (1, 2 ou 3) e o nome.
2. `desafios.gerar(tipo, dificuldade)` devolve `(desafio, solucao)`.
3. `repositorio.criar(...)` guarda o CAPTCHA (desafio e solução em JSON) ligado ao utilizador. Se o nome já existir, é lançada `NomeRepetido`.

## Fluxo de resolução de um CAPTCHA

`desafios.resolver(tipo, desafio, solucao)` mostra o desafio, lê a resposta e devolve `True` ou `False`:

| Tipo | O que o utilizador faz |
|------|------------------------|
| Texto | Vê o código e responde a uma pergunta aleatória sobre ele (ex.: quantas vogais tem) |
| Emoji | Escolhe, entre 9 opções, os N emojis da categoria pedida |
| Matemático | Resolve a operação (arredondada a 2 casas na divisão) |

## Fluxo da imagem (CAPTCHAs de texto)

1. `generator.generate_text_captcha(codigo)` desenha o código e risca-o com traços.
2. `file_storage` grava o PNG em `output/`.
3. `imagem.py` mostra a imagem no terminal ou faz o download para a pasta Downloads.

## Wireframe da consola

**Menu de login** (`user/menu.py`; opções deduzidas de `authenticate()`)
```
1. Login
2. Create account
3. Exit
```

**Menu principal** (`main.py`)
```
Menu principal (<username>)
1. Ver / baixar imagem de um CAPTCHA
2. Gerir CAPTCHAs
3. Comunidade de CAPTCHAs
4. Terminar sessão
5. Sair
Escolha uma opção:
```

**Gerir CAPTCHAs** (`captchas/main.py`)
```
Menu de Criação Captcha MAKER
1. Criar Captcha
2. Ver Captchas Criados
3. Editar Captcha
4. Eliminar Captchas
5. Voltar
Escolha uma opção:
```

**Criação de conta** (`user/accounts.py`)
```
Create a new account!
Choose a username:
Enter your email:
Create a password (at least 6 characters):
Account created successfully!
```

**Login** (`user/login.py`)
```
Login
Username:
Password:
Welcome, <username>
```
Em caso de erro mostra `Invalid username or password.` — a mesma mensagem quer o utilizador exista quer não, e com o mesmo custo de cálculo, para não revelar se o username existe.

**Resolver um CAPTCHA matemático**
```
Resolva a seguinte operação: 42 * 17
Introduza a resposta:
Resposta correta!
```

**Resolver um CAPTCHA de emojis**
```
Escolha 3 emojis da categoria Animais:
Opções: 🐺 | 🍕 | 🐱 | ...
Introduza os emojis escolhidos:
```
