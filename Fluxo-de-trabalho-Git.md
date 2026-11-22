# Fluxo de trabalho Git

## Branches

| Branch | Utilização |
|------|------------|
| `main` | Versão estável. Nunca se faz commit diretamente. |
| `feature/<nome>` | Nova funcionalidade (ex.: `feature/editar-captcha`) |
| `fix/<nome>` | Correção de erros (ex.: `fix/login-password`) |
| `docs/<nome>` | Alterações à documentação |

## Passo a passo

```bash
git checkout main
git pull
git checkout -b feature/nome-da-funcionalidade

# ... trabalhar, testar ...

git add .
git commit -m "feat: descrição curta"
git push -u origin feature/nome-da-funcionalidade
```

Depois abre um **Pull Request** no GitHub para `main`.

## Mensagens de commit

Formato: `tipo: descrição curta no presente`

| Tipo | Quando usar |
|------|-------------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de erro |
| `docs` | Documentação |
| `test` | Testes |
| `refactor` | Reorganização sem mudar comportamento |
| `chore` | Tarefas de manutenção (dependências, config) |

Exemplos:
- `feat: adicionar menu de eliminar CAPTCHA`
- `fix: corrigir cor do texto no gerador`
- `test: cobrir criação de conta`

## Pull requests

1. Título claro e descrição do que mudou e porquê.
2. Os testes têm de passar (`pytest`).
3. Pelo menos **um colega** revê antes de fazer merge.
4. Resolver todos os comentários da revisão.
5. Apagar o ramo depois do merge.

## Boas práticas

- Commits pequenos e frequentes.
- Fazer `git pull` antes de começar a trabalhar.
- Não commitar `db.sqlite`, `output/` nem ambientes virtuais.
- Se mudares o comportamento do código, atualiza a wiki.
