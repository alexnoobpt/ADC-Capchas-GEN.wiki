# Estrutura de pastas

```
CAPTCHASGEN/
├── client/
│   ├── src/
│   │   ├── main.py             # Ponto de entrada: login e menu principal
│   │   ├── app.py              # Gera a imagem de CAPTCHA
│   │   ├── captcha/
│   │   │   └── generator.py    # Cria a imagem; nos CAPTCHAs de texto, risca o código com traços
│   │   ├── captchas/           # Menu para criar, ver, editar e eliminar CAPTCHAs
│   │   │   ├── desafios.py     # Gera e resolve os desafios de cada tipo
│   │   │   ├── repositorio.py  # Guarda os CAPTCHAs de cada utilizador na base de dados
│   │   │   └── imagem.py       # Mostrar no terminal / baixar a imagem de um CAPTCHA de texto
│   │   ├── config/
│   │   │   └── settings.py     # Tamanhos, cores, texto, pasta de saída
│   │   ├── storage/
│   │   │   ├── db.py           # Ligação e criação da base de dados SQLite
│   │   │   └── file_storage.py # Guarda a imagem em PNG
│   │   ├── user/
│   │   │   ├── main.py         # Menu de login / criação de conta
│   │   │   ├── accounts.py     # Criação de conta
│   │   │   └── login.py        # Início de sessão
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
├── pytest.ini                  # Diz ao pytest para importar a partir de client/
├── requirements.txt
├── .gitignore
└── README.md
```

## Resumo por área

| Pasta / ficheiro | Responsabilidade |
|------------------|------------------|
| `client/src/main.py` | Arranque da aplicação: login e menu principal |
| `client/src/app.py` | Orquestra a geração da imagem de CAPTCHA |
| `captcha/` | Desenho da imagem (`generator.py`) |
| `captchas/` | Gestão dos CAPTCHAs: desafios, persistência e imagem |
| `config/` | Parâmetros globais (ver [Parâmetros do projeto](Parametros-do-projeto)) |
| `storage/` | Acesso à base de dados e gravação de ficheiros PNG |
| `user/` | Contas e autenticação |
| `utils/` | Funções auxiliares (cores, terminal) |
| `database/` | Esquema SQL e ficheiro SQLite local |
| `tests/` | Testes automáticos, espelhando `client/src/` |

## Convenção

Cada módulo em `client/src/<pasta>/` tem os seus testes em `tests/<pasta>/`. Ao criar um módulo novo, cria o teste correspondente.
