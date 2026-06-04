# 🔐 Segurança: JWT, Criptografia e Guards

A segurança da API é baseada no padrão de mercado **OAuth2 com Bearer Tokens JWT**, removendo completamente o uso de senhas em texto limpo.

## 🔑 Algoritmos e Hashing
*   **Bcrypt Puro (4.2.0):** Utilizado diretamente para a geração de salts temporais e hashing de senhas de forma nativa e imutável.
*   **PyJWT (2.10.1):** Utilizado para assinar e decodificar tokens. O Payload decodificado do JWT armazena as seguintes propriedades não sensíveis para otimizar integrações de Front-end:
    *   `sub`: E-mail do usuário.
    *   `name`: Nome completo do usuário.
    *   `id`: Identificador numérico do banco de dados.

## 👑 Estética NestJS (Guards Declarativos)

Para evitar a poluição de parâmetros como `current_user: UserModel = Depends(get_current_user)` dentro das funções do FastAPI, estendemos a classe nativa criando a infraestrutura `NestRouter`.

Isso possibilita o uso de decoradores declarativos idênticos ao do framework NestJS:

```python
@router.get("/")
@router.ApiBearerAuth()
@router.UseGuards(JwtAuthGuard)
def read_companies(db: Session = Depends(get_db)):
    return services.get.all_companies(db)
```

O método intercepta o registro do endpoint e acopla a dependência silenciosamente, mantendo o Swagger UI com suporte ao cadeado de autenticação funcional.
