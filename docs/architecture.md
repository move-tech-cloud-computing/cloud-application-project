# Arquitetura da Solução

## Diagrama C1 - Contexto

```mermaid
graph TD

    User[Usuário Final]
    GitHub[GitHub Actions]
    App[Sistema de Pedidos]
    DB[(DBaaS PostgreSQL)]

    User -->|HTTP| App
    GitHub -->|CI/CD| App
    App -->|CRUD de Pedidos e Itens| DB
```

---

## Diagrama C2 - Containers

```mermaid
graph TB

    Browser[Usuário / Navegador]

    GH[GitHub Actions]

    subgraph MGC [Magalu Cloud]

        Registry[Container Registry]

        DB[(DBaaS PostgreSQL)]

        subgraph VM [VM BV2-2-40 - K3s]

            LB[Klipper ServiceLB]

            API1[API Pod 1]

            API2[API Pod 2]

        end

    end

    Browser -->|Requisição HTTP Porta 80| LB

    LB -->|HTTP Interno| API1
    LB -->|HTTP Interno| API2

    API1 -->|TCP 5432 Leitura e Escrita| DB
    API2 -->|TCP 5432 Leitura e Escrita| DB

    GH -->|Publica imagem Docker via HTTPS| Registry

    GH -->|Atualiza Deployment Kubernetes| VM

    VM -->|Pull da imagem via HTTPS| Registry
```

---

## Componentes da Arquitetura

| Componente | Serviço MGC | Função |
|------------|-------------|--------|
| API | K3s (2 réplicas) | Processar requisições HTTP |
| Banco de dados | DBaaS PostgreSQL | Persistir pedidos e itens |
| Imagens | Container Registry | Armazena versões da aplicação |
| Tráfego externo | Klipper ServiceLB (IP da VM, porta 80) | Distribui entre as réplicas e fornece acesso externo |
| CI/CD | GitHub Actions | Automatiza testes, build e deploy |

---

## Fluxo de uma Requisição

1. O usuário acessa a aplicação pelo navegador.
2. A requisição HTTP chega ao Klipper ServiceLB através do IP público da VM.
3. O balanceador encaminha a requisição para uma das duas réplicas da API.
4. A API processa a requisição.
5. Caso necessário, a API consulta ou grava dados no DBaaS PostgreSQL pela porta 5432.
6. O banco retorna os dados para a API.
7. A API devolve a resposta HTTP para o usuário.

---

## Requisitos Não Funcionais

| Requisito | Como medir | Alvo |
|-----------|------------|------|
| Disponibilidade | Erros 5xx e uptime das probes no Grafana | 99,5% mensal |
| Latência | `histogram_quantile(0.95, ...)` do `/metrics` | P95 < 500 ms |
| Escalabilidade | Teste de carga (k6) + `rate(http_requests_total)` | 300 req/s sem degradar |
| Custo | VM + DBaaS + IP na calculadora MGC | Teto definido em ADR |

---

## Estilo Arquitetural

A solução segue o estilo arquitetural de **Monólito em Camadas**, composto pelas camadas de apresentação, serviço e dados.

A aplicação é empacotada em um único container Docker e implantada em duas réplicas no cluster Kubernetes K3s.

O banco de dados é executado externamente através do serviço DBaaS PostgreSQL da Magalu Cloud.

---

## Trade-offs

| Aspecto | Decisão tomada | Alternativa não escolhida | Motivo da escolha |
|---------|----------------|---------------------------|-------------------|
| Deploy | K3s em VM | MKS (Kubernetes Gerenciado) | Custo menor, provisionamento < 2 min, manifests idênticos |
| Banco | DBaaS gerenciado | PostgreSQL em container | Backup automático, sem administração |
| CI/CD | GitHub Actions | Deploy manual | Consistência e rastreabilidade |
| Réplicas | 2 pods | 1 pod | Disponibilidade mínima sem custo excessivo |
| API | FastAPI (Python) | Node.js, Go, Java | Curva de aprendizado baixa, alta produtividade |

---

## Estado Atual da Solução

- Cluster K3s executando em VM BV2-2-40.
- Duas réplicas da API.
- Banco de dados PostgreSQL gerenciado (DBaaS).
- Deploy automatizado por GitHub Actions.
- Imagens armazenadas no Container Registry.

---

## Limitações da Arquitetura

- Cluster executando em nó único (single node).
- Ponto único de falha na VM.
- Ausência de auto scaling.
- Sem HTTPS/TLS configurado.
- Dependência do DBaaS para persistência dos dados.
- Balanceamento limitado ao Klipper ServiceLB.

---

## Estado-alvo

- Migrar para um cluster com múltiplos nós para garantir alta disponibilidade.

- Implementar escalonamento automático (HPA).

- Configurar terminação TLS para habilitar tráfego HTTPS.

---

## Pontos de Melhoria (Próximos passos naturais)

| Melhoria | Por quê |
|----------|---------|
| HTTPS/TLS | Toda API em produção deve ser acessada por HTTPS |
| Autoscaler (HPA) | Escala automaticamente conforme a carga |
| Versionamento de API | /v1/orders permite evoluir sem quebrar clientes |
| Rate limiting | Evita abuso e protege o banco de sobrecargas |
| Cache (Redis) | Reduz consultas repetidas ao banco |
| Migrações de schema (Alembic) | Controle de versão das mudanças no banco |
| Testes de carga | Valida o comportamento sob alto tráfego |
| Migrar para MKS | Quando precisar de HA real: basta trocar o kubeconfig - os manifests YAML são idênticos |

---

## Custo estimado na Magalu Cloud

| Recurso | Especificação | Observação |
|---------|---------------|------------|
| VM K3s | BV2-2-40 (2 vCPU, 2 GB) | Cobrada por hora de uso |
| DBaaS PostgreSQL | Instância pequena | Cobrado por hora de uso |
| Container Registry | Por armazenamento | Baixo para imagens < 500 MB |

*Consulte os preços atualizados em: https://magalu.cloud/precos/*
