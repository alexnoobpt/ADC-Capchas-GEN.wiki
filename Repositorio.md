# Repositório

Repositório: <https://github.com/alexnoobpt/ADC-Capchas-GEN>

## Requisitos

- **Python 3.10 ou superior** (o código usa `tuple[int, int, int]` e `Path | None`)
- **Pillow >= 10.1** (única dependência, em `requirements.txt`)
- Git
- Um terminal

## Clonar

```bash
git clone https://github.com/alexnoobpt/ADC-Capchas-GEN.git
cd ADC-Capchas-GEN
```

## Instalar

Recomenda-se um ambiente virtual:

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

## Executar

Os módulos importam-se como `from src...`, por isso a aplicação tem de ser executada **a partir da pasta `client/`**, como módulo:

```bash
cd client
python -m src.main
```

> Executar `python client/src/main.py` a partir da raiz não funciona: o Python não encontra o pacote `src`.

Outros pontos de entrada (úteis para desenvolvimento), todos a partir de `client/`:

| Comando | O que faz |
|---------|-----------|
| `python -m src.main` | Aplicação completa: login e menu principal |
| `python -m src.user.main` | Só o menu de login / criação de conta |
| `python -m src.captchas.main` | Login e depois só o menu de gestão de CAPTCHAs |
| `python -m src.app` | Gera uma imagem simples de CAPTCHA, guarda-a em PNG e oferece fazer download |

### Base de dados

Não é preciso criá-la à mão: `init_db()` é chamada ao arrancar e executa `database/databasecode.sql`, que cria as tabelas (se não existirem) e insere os tipos Texto, Emoji e Matemático. O ficheiro `database/db.sqlite` é criado na primeira execução.

### Imagens geradas

`OUTPUT_DIR` é `Path("output")`, relativo à pasta onde se corre a aplicação. Correndo a partir de `client/`, as imagens ficam em `client/output/`.

## Testar

O `pytest.ini` define `pythonpath = client` e `testpaths = tests`, por isso os testes correm a partir da **raiz** do repositório:

```bash
pytest
```

Para correr só uma área:

```bash
pytest tests/captchas
pytest tests/test_app.py -v
```

## Ficheiros ignorados pelo git

- `client/output/` — imagens geradas
- `database/db.sqlite` — base de dados local
