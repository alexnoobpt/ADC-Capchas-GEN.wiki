# Repositório

Repositório: <https://github.com/alexnoobpt/ADC-Capchas-GEN>

## Requisitos

- Python 3.10 ou superior
- Git
- Um terminal (para a visualização de imagens, ver `utils/terminal.py`)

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

O ponto de entrada é `client/src/main.py` (login e menu principal):

```bash
python client/src/main.py
```

> Na primeira execução a base de dados SQLite é criada automaticamente (`database/db.sqlite`), com base no esquema em `database/databasecode.sql`.

## Testar

O ficheiro `pytest.ini` indica ao pytest para importar a partir de `client/`, por isso basta correr na raiz:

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
