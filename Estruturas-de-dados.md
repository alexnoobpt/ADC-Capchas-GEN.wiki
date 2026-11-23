# Estruturas de dados

Tipos e objetos usados no código. As colunas da base de dados estão detalhadas em [Base de dados](Base-de-dados); aqui descrevem-se as estruturas em Python.

## Sessão

Devolvida por `log_in()` (`user/login.py`) e usada em todo o menu principal.

```python
session = {
    "user_id": 1,
    "username": "alex",
    "logged_in": True,
}
```

## Tipos de CAPTCHA

Os tipos são identificados por códigos em texto (definidos em `captchas/desafios.py` e `repositorio.py`):

| Código | Constante | Nome na BD (`captchas_type.type_name`) |
|--------|-----------|----------------------------------------|
| `"1"` | `TEXTO` | Texto |
| `"2"` | `EMOJI` | Emoji |
| `"3"` | `MATEMATICO` | Matemático |

`NOMES_TIPO` converte código → nome e `TIPO_POR_NOME` faz o inverso.

A **dificuldade** também é um código em texto: `"1"`, `"2"` ou `"3"` (dificuldade crescente).

## CAPTCHA (dicionário)

`repositorio.py` devolve cada CAPTCHA como um dicionário:

| Chave | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador (`captchas.id`) |
| `nome` | `str` | Nome dado pelo utilizador (único por utilizador) |
| `dificuldade` | `str` | `"1"`, `"2"` ou `"3"` |
| `tipo` | `str` | `"1"`, `"2"` ou `"3"` |
| `desafio` | `dict` | Dados do desafio (ver abaixo); guardado como JSON |
| `solucao` | `str` / `list` / `int` / `float` | Solução; guardada como JSON |

Funções de `repositorio.py`: `criar`, `listar`, `obter`, `atualizar` e `eliminar`. A exceção `NomeRepetido` é lançada quando o utilizador já tem um CAPTCHA com esse nome.

## Desafio e solução por tipo

`gerar(tipo, dificuldade)` devolve sempre um par `(desafio, solucao)`.

### Texto

```python
desafio = {"codigo": "aB3#xZ"}
solucao = "aB3#xZ"
```

- Código aleatório com letras, dígitos e símbolos `!@#$%&?*+^~»` (sem `£` e `§`, que a fonte das imagens não tem).
- Tamanho do código: **6** (dificuldade 1), **12** (2) ou **18** (3).
- Ao resolver, o programa mostra o código e faz **uma pergunta aleatória** sobre ele: nº de minúsculas, maiúsculas, vogais, consoantes, números ou símbolos.

### Emoji

```python
desafio = {
    "categoria": "Animais",
    "quantidade": 3,
    "opcoes": ["🐺", "🍕", "🐱", ...],   # 9 emojis misturados
}
solucao = ["🐱", "🐺", "🐻"]              # emojis certos, ordenados
```

- Há 3 categorias: **Animais**, **Comida** e **Paisagens** (`CATEGORIAS_EMOJI`).
- São sempre mostradas **9 opções** (`TOTAL_OPCOES_EMOJI`): os emojis certos mais emojis de outras categorias.
- Categoria e quantidade a escolher por dificuldade:

| Dificuldade | Categoria | Emojis a escolher |
|-------------|-----------|-------------------|
| `"1"` | Animais | 3 |
| `"2"` | Comida | 5 |
| `"3"` | Paisagens | 7 |

- A solução e a resposta do utilizador são comparadas **sem o seletor de variação U+FE0F** (que se perde ao escrever ou copiar, ex.: 🌶️ vs 🌶) e **ordenadas**, por isso a ordem não importa. O utilizador pode escrever os emojis com ou sem espaços.

### Matemático

```python
desafio = {"num1": 42, "operador": "*", "num2": 17}
solucao = 714          # int, ou float arredondado a 2 casas na divisão
```

| Dificuldade | Intervalo dos números | Operadores |
|-------------|-----------------------|------------|
| `"1"` | 1 a 10 | `+` `-` |
| `"2"` | 10 a 50 | `+` `-` `*` |
| `"3"` | 50 a 100 | `+` `-` `*` `/` |

- Na divisão, a resposta é arredondada a 2 casas decimais; a verificação aceita uma diferença inferior a 0,005 e aceita vírgula como separador decimal.

## Imagem

Em memória, a imagem é um `PIL.Image.Image`, criado em `captcha/generator.py`:

- `generate_captcha(text, width, height, background, text_color)` — texto centrado sobre cor de fundo aleatória clara.
- `generate_text_captcha(code, rng)` — código em letra grande, riscado por `STRIKE_LINES` traços aleatórios. Com o mesmo `rng` (ex.: `random.Random(code)`) a imagem sai sempre igual. A imagem cresce se o texto não couber (`max(IMAGE_WIDTH, texto + 2 × IMAGE_PADDING)`).

Gravada em PNG por `storage/file_storage.py`.

## Tipo `Color`

`Color = tuple[int, int, int]` (RGB), definido em `config/settings.py`.

## Utilizador, publicação e voto

Colunas em [Base de dados](Base-de-dados). A password nunca é guardada em claro: `user/passwords.py` fornece `hash_password` e `verify_password`.
