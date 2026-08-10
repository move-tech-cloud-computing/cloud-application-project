# Modelagem de Dados

## Entidades

### Pedido (orders)

| Coluna       | Tipo                          | Descrição                                                                 |
|--------------|--------------------------------|----------------------------------------------------------------------------|
| id           | String (UUID)                  | Chave primária. Gerado automaticamente (`uuid4`) na criação do pedido      |
| customer     | String                         | Nome do cliente que fez o pedido. Obrigatório                              |
| status       | String                         | Status do pedido. Padrão: `"open"`                                         |
| created_at   | DateTime (com timezone, UTC)   | Data/hora de criação do pedido. Preenchido automaticamente (`now(UTC)`)    |

### Item (items)

| Coluna       | Tipo      | Descrição                                                                |
|--------------|-----------|-----------------------------------------------------------------------------|
| id           | String (UUID) | Chave primária. Gerado automaticamente (`uuid4`) na criação do item      |
| order_id     | String        | Chave estrangeira para `orders.id`. Obrigatório                          |
| sku          | String        | Código (SKU) do produto. Obrigatório                                     |
| description  | String        | Descrição do item. Obrigatório                                           |
| quantity     | Integer       | Quantidade do item no pedido. Obrigatório                                |

## Relacionamento

Relacionamento **1:N** entre `orders` e `items`: um pedido (`Order`) pode ter vários itens (`Item`), e cada item pertence a exatamente um pedido, via a chave estrangeira `items.order_id → orders.id`.
