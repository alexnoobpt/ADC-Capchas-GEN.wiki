# Tutoriais e cheat-sheets

## Git

| Comando | Para quê |
|---------|----------|
| `git status` | Ver o estado dos ficheiros |
| `git pull` | Atualizar o ramo atual |
| `git checkout -b feature/x` | Criar e mudar para um ramo novo |
| `git add .` / `git commit -m "..."` | Preparar e registar alterações |
| `git push -u origin <ramo>` | Enviar o ramo para o GitHub |
| `git log --oneline --graph` | Ver o histórico resumido |
| `git stash` / `git stash pop` | Guardar / recuperar alterações temporárias |
| `git merge main` | Trazer alterações de `main` para o teu ramo |

Ligações úteis:
- [Pro Git (livro oficial, PT)](https://git-scm.com/book/pt-pt/v2)
- [GitHub Docs: pull requests](https://docs.github.com/pt/pull-requests)
- [Conventional Commits](https://www.conventionalcommits.org/pt-br/)

## pytest

```bash
pytest                      # todos os testes
pytest -v                   # modo verboso
pytest tests/captchas       # uma pasta
pytest -k "login"           # testes cujo nome contém "login"
pytest -x                   # parar no primeiro erro
```

Exemplo mínimo:

```python
def test_soma():
    assert 1 + 1 == 2
```

Ligações úteis:
- [Documentação do pytest](https://docs.pytest.org/)
- [Fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)

## Documentação

- [Guia de Markdown do GitHub](https://docs.github.com/pt/get-started/writing-on-github)
- [Mermaid (diagramas em Markdown)](https://mermaid.js.org/)
- Docstrings em Python: [PEP 257](https://peps.python.org/pep-0257/)
- [Pillow (geração de imagens)](https://pillow.readthedocs.io/)
- [SQLite com Python](https://docs.python.org/3/library/sqlite3.html)
