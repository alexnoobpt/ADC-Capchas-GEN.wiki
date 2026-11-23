# Estrutura de pastas

```
CAPTCHASGEN/
├── client/
│   ├── src/
│   │   ├── main.py             # Ponto de entrada: login e menu principal
│   │   ├── app.py              # Gera a imagem de CAPTCHA (demo simples)
│   │   ├── captcha/
│   │   │   └── generator.py    # Cria a imagem; nos CAPTCHAs de texto, risca o código com traços
│   │   ├── captchas/           # Gestão de CAPTCHAs (criar, ver, editar e eliminar)
│   │   │   ├── main.py         # (*) Menu "Gerir CAPTCHAs"
│   │   │   ├── criar.py        # (*) Criar CAPTCHA
│   │   │   ├── consultar.py    # (*) Ver CAPTCHAs criados
│   │   │   ├── editar.py       # (*) Editar CAPTCHA
│   │   │   ├── eliminar.py     # (*) Eliminar CAPTCHA
│   │   │   ├── desafios.py     # Gera e resolve os desafios de cada tipo
│   │   │   ├── repositorio.py  # Guarda os CAPTCHAs de cada utilizador na base de dados
│   │   │   └── imagem.py       # Mostrar no terminal / baixar a imagem de um CAPTCHA de texto
│   │   ├── community/
│   │   │   └── main.py         # (*) Menu "Comunidade de CAPTCHAs"
│   │   ├── config/
│   │   │   └── settings.py     # Tamanhos, cores, texto, pasta de saída
│   │   ├── storage/
│   │   │   ├── db.py           # Ligação e criação da base de dados SQLite
│   │   │   └── file_storage.py # Guarda a imagem em PNG
│   │   ├── user/
│   │   │   ├── main.py         # Autenticação: ciclo de login / criação de conta
│   │   │   ├── menu.py         # (*) Menu de login / criação de conta
│   │   │   ├── accounts.py     # Criação de conta
│   │   │   ├── login.py        # Início de sessão
│   │   │   └── passwords.py    # (*) hash_password / verify_password
│   │   └── utils/
│   │       ├── colors.py       # Cores aleatórias
│   │       └── terminal.py     # Mostra imagens no terminal
│   └── output/                 # Imagens geradas (ignorada pelo git)
├── database/                   # databasecode.sql (esquema) e db.sqlite (ignorado pelo git)
├── tests/                      # Mesma estrutura que client/src/
│   ├── captcha/
│   ├── captchas/
│   ├── storage/
│   ├── user/
│   ├── utils/
│   └── test_app.py
├── pytest.ini                  # pythonpath = client, testpaths = tests
├── requirements.txt            # Pillow>=10.1
├── .gitignore
└── README.md
```

> **(\*)** Ficheiros que existem no código (são importados por outros módulos) mas não constavam da árvore inicial. Descrição deduzida do nome e dos imports.

## Resumo por área

| Pasta / ficheiro | Responsabilidade |
|------------------|------------------|
| `main.py` | Chama `init_db()`, autentica o utilizador e mostra o menu principal |
| `app.py` | Gera uma imagem simples, guarda-a em PNG e oferece download |
| `captcha/` | Desenho da imagem (`generator.py`) |
| `captchas/` | Gestão dos CAPTCHAs: menus, desafios, persistência e imagem |
| `community/` | Comunidade de CAPTCHAs (publicações e votos) |
| `config/` | Parâmetros globais (ver [Parâmetros do projeto](Parametros-do-projeto)) |
| `storage/` | Ligação à base de dados e gravação de ficheiros PNG |
| `user/` | Contas, autenticação e hash de passwords |
| `utils/` | Funções auxiliares (cores, terminal) |
| `database/` | Esquema SQL e ficheiro SQLite local |
| `tests/` | Testes automáticos, espelhando `client/src/` |

## Convenção

Cada módulo em `client/src/<pasta>/` tem os seus testes em `tests/<pasta>/`. Ao criar um módulo novo, cria o teste correspondente. Os imports usam sempre o prefixo `src.` (ex.: `from src.storage.db import get_connection`).
