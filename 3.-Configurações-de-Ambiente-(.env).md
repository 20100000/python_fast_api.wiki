# ⚙️ Configurações de Ambiente e Variáveis Globais

O projeto adota os princípios do **Twelve-Factor App**, isolando totalmente as configurações do código-fonte utilizando um arquivo `.env` local mapeado nos contêineres Docker via propriedades de interpolação `${}` no `docker-compose.yml`.

## 🛡️ Validação Estrita com Pydantic Settings

A classe `Settings` em `app/config.py` mapeia e valida rigidamente os tipos na inicialização da aplicação:


| Variável de Ambiente | Tipo | Descrição |
| :--- | :--- | :--- |
| `SECRET_KEY` | `str` | Chave privada usada para assinar criptograficamente o JWT. |
| `ALGORITHM` | `str` | Algoritmo de criptografia do token (Padrão: `HS256`). |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `int` | Tempo de vida útil do token antes de expirar (Padrão: `60`). |
| `DATABASE_URL` | `str` | String de conexão com o banco de dados PostgreSQL ou SQLite. |
| `POSTGRES_USER` | `str` | Usuário administrador do banco de dados relacional. |
| `POSTGRES_PASSWORD` | `str` | Senha segura do banco de dados. |
| `POSTGRES_DB` | `str` | Nome do catálogo/banco de dados criado pelo Docker. |

Se qualquer uma dessas variáveis estiver ausente no arquivo `.env` ou contiver um formato de dado inválido, o Pydantic dispara um `ValidationError` imediatamente no terminal, impedindo a subida de um contêiner mal configurado.
