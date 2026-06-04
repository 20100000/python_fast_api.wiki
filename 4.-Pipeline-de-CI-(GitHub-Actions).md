# 🔄 Integração Contínua (CI) Automatizada

Para blindar a estabilidade do código principal do repositório (`main`), implementamos uma esteira de Integração Contínua (CI) baseada em **GitHub Actions** via `.github/workflows/ci.yml`.

## ⚙️ Fluxo de Execução da Esteira

Cada vez que um desenvolvedor abre um **Pull Request** ou realiza um **Push** para a branch `main`, as seguintes tarefas rodam sequencialmente em uma máquina Ubuntu isolada na nuvem do GitHub:

1. **Checkout:** Clona o código-fonte atualizado no ambiente controlado.
2. **Setup Python:** Instala o Python 3.11 gerenciando caches do `pip` para otimizar o tempo de build.
3. **Dummy .env Generation:** Cria dinamicamente um arquivo `.env` preenchido com dados falsos estruturados para passar pela validação de types do Pydantic Settings.
4. **Dependency Install:** Instala todos os pacotes definidos no `requirements.txt`.
5. **Pytest Run:** Executa todos os testes unitários e de integração utilizando **SQLite em memória (`sqlite:///:memory:`)**, garantindo velocidade instantânea (sub-30 segundos) sem a necessidade de instanciar contêineres de banco externos.

> ⛔ **Bloqueio de Merge:** Se qualquer teste falhar ou quebrar regras de autorização dos novos Guards, o GitHub muda o status do commit para falha e tranca o botão de merge do Pull Request.
