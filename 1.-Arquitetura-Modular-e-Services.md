# 🏗️ Arquitetura Modular (Vertical Slices)

Diferente do padrão clássico MVC (onde todos os controllers ficam juntos, todos os models juntos, etc.), este projeto utiliza **Modularização por Domínio/Recurso**. Cada módulo de negócio (`users`, `companies`) encapsula suas próprias rotas, modelos e esquemas.

## 🎯 Separação de Responsabilidade Única (SOLID)

Dentro do módulo de `users`, as operações de banco de dados e regras de negócio foram extraídas da camada de rotas (`router.py`) e divididas em scripts individuais dentro da pasta `services/`:

*   `create.py`: Intercepta o payload bruto do Pydantic, aplica a criptografia e faz o insert.
*   `get.py`: Centraliza queries de listagem e buscas por ID.
*   `update.py`: Centraliza a inteligência de autorização do usuário comum vs. usuário Master antes de comitar alterações.
*   `delete.py`: Valida a existência do registro e executa a remoção segura.

### Benefícios no TDD
Essa granularidade permite testar funções isoladas importando diretamente o arquivo do service correspondente, reduzindo o acoplamento e facilitando o mock de dependências no `Pytest`.
