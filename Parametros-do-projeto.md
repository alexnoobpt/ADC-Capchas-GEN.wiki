# Parâmetros do projeto

## `config/settings.py`

Configuração central do gerador de CAPTCHAs (`client/src/config/settings.py`).

| Parâmetro | Tipo | Valor | Descrição |
|-----------|------|-------|-----------|
| `IMAGE_WIDTH` | `int` | `200` | Largura mínima da imagem (px) |
| `IMAGE_HEIGHT` | `int` | `80` | Altura mínima da imagem (px) |
| `DEFAULT_TEXT` | `str` | `"CAPTCHA"` | Texto usado por omissão em `generate_captcha` |
| `CAPTCHA_FONT_SIZE` | `int` | `36` | Tamanho da letra nos CAPTCHAs de texto |
| `STRIKE_LINES` | `int` | `4` | Número de traços que riscam o código |
| `IMAGE_PADDING` | `int` | `20` | Margem à volta do texto (px) |
| `TEXT_COLOR` | `Color` | `(0, 0, 0)` | Cor do texto (preto) |
| `BACKGROUND_MIN` | `int` | `180` | Mínimo de cada canal RGB da cor de fundo |
| `BACKGROUND_MAX` | `int` | `255` | Máximo de cada canal RGB da cor de fundo |
| `OUTPUT_DIR` | `Path` | `Path("output")` | Pasta onde se guardam os PNG (relativa a onde se executa; `client/output/` se correres a partir de `client/`) |
| `OUTPUT_FILENAME` | `str` | `"captcha.png"` | Nome do ficheiro gerado por `app.py` |
| `DOWNLOADS_DIR` | `Path \| None` | `None` | Pasta de downloads; `None` = descobrir automaticamente a pasta Downloads do utilizador |

O fundo usa tons claros (`BACKGROUND_MIN`–`BACKGROUND_MAX`) para o texto escuro ser legível. `utils/colors.py` gera as cores aleatórias; os traços usam cores escuras (canais entre 0 e 120) e espessura de 2 a 3 px.

## Constantes dos desafios (`captchas/desafios.py`)

Estas constantes **não** estão em `settings.py`:

| Constante | Valor | Descrição |
|-----------|-------|-----------|
| `SIMBOLOS` | `!@#$%&?*+^~»` | Símbolos possíveis nos códigos de texto (sem `£` e `§`: a fonte não os tem) |
| `TAMANHO_CODIGO` | `{"1": 6, "2": 12, "3": 18}` | Nº de caracteres do código, por dificuldade |
| `CATEGORIAS_EMOJI` | Animais, Comida, Paisagens | Emojis disponíveis por categoria |
| `EMOJI_POR_DIFICULDADE` | `{"1": ("Animais", 3), "2": ("Comida", 5), "3": ("Paisagens", 7)}` | Categoria e nº de emojis a escolher |
| `TOTAL_OPCOES_EMOJI` | `9` | Emojis mostrados em cada desafio |

## Outros valores fixos

| Onde | Valor | Descrição |
|------|-------|-----------|
| `user/accounts.py` | 6 | Tamanho mínimo da password |
| `user/accounts.py` | `EMAIL_PATTERN` | Expressão regular que valida o email (`algo@algo.algo`) |
| `storage/db.py` | `database/db.sqlite` | Caminho da base de dados (`DB_PATH`) |
| `storage/db.py` | `database/databasecode.sql` | Caminho do esquema (`SCHEMA_PATH`) |

## Como alterar

1. Edita o valor em `settings.py` (ou na constante indicada).
2. Corre `pytest` para garantir que nada parte.
3. Atualiza esta página se acrescentares ou removeres parâmetros.
