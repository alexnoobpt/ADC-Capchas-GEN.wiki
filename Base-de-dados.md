# Base de dados

## Estado atual

- Motor: **SQLite**.
- Esquema: `database/databasecode.sql` (versionado).
- Ficheiro local: `database/db.sqlite` (ignorado pelo git).
- `storage/db.py`:
  - `get_connection()` abre a ligação e executa `PRAGMA foreign_keys = ON;` em **cada** ligação.
  - `init_db()` executa o esquema completo com `executescript` e é chamada sempre que a aplicação arranca. Como todos os `CREATE` são `IF NOT EXISTS` e os tipos usam `INSERT OR IGNORE`, é seguro repetir.
- `captchas/repositorio.py`: acesso à tabela `captchas` (`criar`, `listar`, `obter`, `atualizar`, `eliminar`).
- `user/accounts.py` e `user/login.py`: acesso à tabela `user`.

Os CAPTCHAs pertencem a um utilizador: cada conta só gere os seus. As operações usam consultas parametrizadas (`?`).

## Diagrama entidade-relação

```mermaid
erDiagram
    user ||--o{ captchas : "cria"
    captchas_type ||--o{ captchas : "classifica"
    captchas ||--o{ captchas_image : "tem"
    user ||--o{ publicacao : "publica"
    captchas ||--o{ publicacao : "é publicado em"
    publicacao ||--o{ publicacao_voto : "recebe"
    user ||--o{ publicacao_voto : "vota"
```

## Tabelas

### `user`

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | INTEGER | PK, autoincrement |
| `username` | VARCHAR(50) | NOT NULL, UNIQUE |
| `email` | VARCHAR(100) | NOT NULL, UNIQUE |
| `password_hash` | VARCHAR(255) | NOT NULL |
| `created_at` | TIMESTAMP | Por omissão `CURRENT_TIMESTAMP` |

### `captchas_type`

Tabela de tipos de CAPTCHA.

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | INTEGER | PK, autoincrement |
| `type_name` | VARCHAR(50) | NOT NULL, UNIQUE |
| `description` | TEXT | |
| `created_at` | TIMESTAMP | Por omissão `CURRENT_TIMESTAMP` |

Valores iniciais (inseridos com `INSERT OR IGNORE`):

| `type_name` | Descrição |
|-------------|-----------|
| Texto | Desafio baseado em caracteres de texto |
| Emoji | Desafio baseado em sequência ou identificação de emojis |
| Matemático | Desafio baseado em operações matemáticas |

### `captchas`

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | INTEGER | PK, autoincrement |
| `user_id` | INTEGER | NOT NULL, FK → `user(id)` `ON DELETE CASCADE` |
| `captcha_type_id` | INTEGER | NOT NULL, FK → `captchas_type(id)` `ON DELETE RESTRICT` |
| `name` | VARCHAR(100) | NOT NULL (único por utilizador) |
| `difficulty` | VARCHAR(20) | NOT NULL. O código guarda `"1"`, `"2"` ou `"3"` |
| `challenge_data` | TEXT | JSON (`json.dumps`) com o desafio |
| `solution` | VARCHAR(255) | NOT NULL. JSON com a solução (texto, lista de emojis ou número) |
| `created_at` | TIMESTAMP | Por omissão `CURRENT_TIMESTAMP` |
| `changed_at` | TIMESTAMP | Atualizado por trigger |

### `captchas_image`

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | INTEGER | PK, autoincrement |
| `captcha_id` | INTEGER | NOT NULL, FK → `captchas(id)` `ON DELETE CASCADE` |
| `image_path` | VARCHAR(255) | NOT NULL |
| `created_at` | TIMESTAMP | Por omissão `CURRENT_TIMESTAMP` |

As imagens **não** ficam na base de dados: o PNG fica em disco (`client/output/`) e esta tabela guardaria apenas o caminho. O `repositorio.py` não escreve nesta tabela.

### `publicacao`

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | INTEGER | PK, autoincrement |
| `user_id` | INTEGER | NOT NULL, FK → `user(id)` `ON DELETE CASCADE` |
| `captcha_id` | INTEGER | NOT NULL, FK → `captchas(id)` `ON DELETE CASCADE` |
| `title` | VARCHAR(100) | NOT NULL |
| `description` | TEXT | |
| `created_at` | TIMESTAMP | Por omissão `CURRENT_TIMESTAMP` |

### `publicacao_voto`

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | INTEGER | PK, autoincrement |
| `publicacao_id` | INTEGER | NOT NULL, FK → `publicacao(id)` `ON DELETE CASCADE` |
| `user_id` | INTEGER | NOT NULL, FK → `user(id)` `ON DELETE CASCADE` |
| `voto` | INTEGER | NOT NULL, `CHECK (voto IN (1, -1))`: `1` = Like, `-1` = Dislike |
| `created_at` | TIMESTAMP | Por omissão `CURRENT_TIMESTAMP` |

Restrição `UNIQUE (publicacao_id, user_id)`: cada utilizador só pode votar uma vez em cada publicação.

## Trigger

`captchas_set_changed_at`: depois de um `UPDATE` em `captchas`, se o código não alterou `changed_at`, a base de dados atualiza-o para `CURRENT_TIMESTAMP`. Assim `changed_at` reflete sempre a última edição.

## Índices

| Índice | Tabela / colunas | Tipo |
|--------|------------------|------|
| `idx_captchas_user_id` | `captchas(user_id)` | Normal |
| `idx_captchas_user_name` | `captchas(user_id, name)` | **Único** |
| `idx_captchas_captcha_type_id` | `captchas(captcha_type_id)` | Normal |
| `idx_captchas_image_captcha_id` | `captchas_image(captcha_id)` | Normal |
| `idx_publicacao_user_id` | `publicacao(user_id)` | Normal |
| `idx_publicacao_captcha_id` | `publicacao(captcha_id)` | Normal |
| `idx_publicacao_voto_pub_id` | `publicacao_voto(publicacao_id)` | Normal |
| `idx_publicacao_voto_user_id` | `publicacao_voto(user_id)` | Normal |

## Regras de integridade a ter em conta

- Apagar um **utilizador** apaga os seus CAPTCHAs, imagens, publicações e votos (`CASCADE`).
- Apagar um **CAPTCHA** apaga as suas imagens e publicações.
- Um **tipo de CAPTCHA** em uso não pode ser apagado (`RESTRICT`).
- Dois CAPTCHAs do mesmo utilizador não podem ter o mesmo `name`.
- As chaves estrangeiras só são aplicadas se `PRAGMA foreign_keys = ON` estiver ativo em **cada ligação**. `get_connection()` já o faz; qualquer ligação aberta diretamente com `sqlite3.connect` não o teria.
- Se o nome de um CAPTCHA já existe para o utilizador, o `INSERT`/`UPDATE` falha com `IntegrityError` e o repositório lança `NomeRepetido`.

## Publicações e votos

As tabelas `publicacao` e `publicacao_voto` suportam a **Comunidade de CAPTCHAs** (opção 3 do menu principal, `src/community`). O `repositorio.py` só trata de `captchas`.

## Planos de persistência

- [ ] Sistema de migrações do esquema (hoje o esquema só é aplicado com `IF NOT EXISTS`, o que não altera tabelas já existentes).
- [ ] Exportar / importar CAPTCHAs.
- [ ] Guardar em `captchas_image` o caminho das imagens geradas.
- [ ] Possível passagem a base de dados partilhada (cliente-servidor), necessária para publicações visíveis entre máquinas diferentes.
