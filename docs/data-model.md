# Modelagem de Dados

## Entidades

### Pedido (orders)

| Coluna | Tipo | Chave | Descrição |
| :--- | :--- | :--- | :--- |
| id | UUID / SERIAL | PK | Identificador único e universal do pedido |
| customer | VARCHAR(255) | - | Nome do cliente que realizou a compra |
| status | VARCHAR(50) | - | Status atual do pedido (ex: open) |
| created_at | TIMESTAMP | - | Data e hora em que o pedido foi gerado |

### Item (items)

| Coluna | Tipo | Chave | Descrição |
| :--- | :--- | :--- | :--- |
| id | UUID / SERIAL | PK | Identificador único do item do pedido |
| order_id | UUID / INT | FK | Vínculo com o ID da tabela `orders` |
| sku | VARCHAR(100) | - | Código único de controle de estoque do produto |
| description | TEXT | - | Descrição ou nome detalhado do produto |
| quantity | INTEGER | - | Quantidade de unidades adicionadas ao pedido |

## Relacionamento
O sistema utiliza um modelo relacional com cardinalidade **1:N (Um para Muitos)** entre as entidades.
* Um **Pedido (`orders`)** pode conter **vários Itens (`items`)**.
* Um **Item (`items`)** pertence obrigatoriamente a **um único Pedido (`orders`)**.

O vínculo é estabelecido na tabela `items` através da chave estrangeira (`FK`) `order_id`, que aponta diretamente para a chave primária (`PK`) `id` da tabela `orders`. Caso um pedido seja deletado, o comportamento padrão configurado no banco realiza a exclusão em cascata (`ON DELETE CASCADE`) dos itens vinculados.

## Como as tabelas são criadas
A criação da infraestrutura de banco de dados foi totalmente automatizada utilizando o ORM **SQLAlchemy** em conjunto com a biblioteca **psycopg2** para comunicação com o driver do PostgreSQL 17 gerenciado na Magalu Cloud.

Ao iniciar a aplicação através do servidor Uvicorn (`app/main.py`), o comando nativo do ORM é invocado no ponto de entrada do código:

```python
Base.metadata.create_all(bind=engine)
```

Este comando verifica a existência das tabelas no schema público do PostgreSQL utilizando a string de conexão injetada via variável de ambiente `DATABASE_URL`. Caso as tabelas `orders` e `items` não existam, o SQLAlchemy executa as instruções DDL (`CREATE TABLE`) automaticamente, garantindo que o banco esteja pronto para receber as requisições de escrita e leitura dos endpoints da API sem a necessidade de scripts SQL manuais.

## Arquitetura de Variáveis de Ambiente

Para garantir a segurança das credenciais e seguir as boas práticas dos *Twelve-Factor App*, a API não armazena strings de conexão ou senhas de forma estática no código. Toda a configuração é injetada dinamicamente em tempo de execução.

### Gerenciamento da String de Conexão (`DATABASE_URL`)

A aplicação utiliza o método `os.getenv` para capturar a credencial do banco de dados. Caso nenhuma variável seja encontrada no ambiente, o sistema adota um banco SQLite local em memória apenas como *fallback* de segurança para desenvolvimento:

```python
DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./orders.db")
```

Em ambiente de produção na **Magalu Cloud**, a string é estruturada utilizando o driver do PostgreSQL 17 através do IP privado da instância, garantindo isolamento de rede e segurança:

```text
postgresql://move-tech-user:SUA_SENHA_SECRETA@IP_PRIVADO_DO_BANCO:5432/orders
```

---

## Fluxo de Deploy Automatizado (CI/CD)

O ciclo de vida de deploy da aplicação é totalmente automatizado através do **GitHub Actions** em conjunto com a infraestrutura gerenciada da **Magalu Cloud**, dividido em três macro etapas executadas a cada atualização na branch principal:

[ GitHub Actions ] ──( 1. Testes & Qualidade )│

├──( 2. Build Docker & Push ) ──> [ Container Registry (MGC) ]│

│└──( 3. Deploy Kubernetes ) ─────────────────┼──> [ Cluster MKS ]│ 
│(Puxa a imagem) ─┘   (Roda as Pods)
