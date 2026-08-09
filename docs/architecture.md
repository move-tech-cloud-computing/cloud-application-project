# Arquitetura da Solução

## Visão geral

API de pedidos containerizada, rodando em um cluster K3s (nó único) numa VM
na Magalu Cloud, com banco PostgreSQL gerenciado externo, imagens no Container
Registry e deploy automatizado pelo GitHub Actions.

## Diagrama C2 · Container

# Arquitetura da Solução

## Visão Geral

API de pedidos containerizada, rodando em um cluster K3s (nó único) numa VM na Magalu Cloud, com banco PostgreSQL gerenciado externo, imagens no Container Registry e deploy automatizado pelo GitHub Actions.

## Diagrama C2 · Container

```mermaid
flowchart LR
    cliente["Cliente HTTP"]
    gh["GitHub Actions"]

    subgraph mgc["Magalu Cloud"]
        subgraph vm["VM BV2-2-40 · K3s"]
            kube["K3s API Server :6443"]
            svc["Klipper ServiceLB :80"]
            app["cloud-application · 2 pods (FastAPI)"]
        end
        db[("DBaaS PostgreSQL · orders, items")]
        reg["Container Registry"]
    end

    cliente -->|HTTP / JSON · TCP 80| svc
    svc -->|HTTP / JSON · TCP 8000| app
    app -->|SQL · TCP 5432| db
    gh -->|Docker Push · HTTPS 443| reg
    gh -->|kubectl apply · HTTPS 6443| kube
    kube -->|Aplica manifests| app
    reg -->|Pull Image · HTTPS 443| app
```

## Componentes

| Componente | Serviço MGC | Função |
|------------|-------------|--------|
| API | K3s (VM single node) — 2 réplicas | Processa as requisições HTTP |
| Banco de dados | DBaaS PostgreSQL | Persiste pedidos e itens |
| Imagens | Container Registry | Armazena versões da aplicação |
| Tráfego externo | Klipper ServiceLB (IP da VM, porta 80) | Distribui entre as réplicas e dá acesso externo |
| CI/CD | GitHub Actions | Automatiza testes, build e deploy |

## Requisitos não-funcionais

| Requisito | Como medir | Alvo |
|---|---|---|
| Disponibilidade | Erros 5xx e uptime das probes no Grafana | 99,5% mensal |
| Latência | `histogram_quantile(0.95, ...)` do `/metrics` | P95 < 500 ms |
| Escalabilidade | Teste de carga (k6) + `rate(http_requests_total)` | 300 req/s sem degradar |
| Custo | VM + DBaaS + IP na calculadora MGC | Teto definido em ADR |

## Estilo arquitetural

A solução é um **monolito em camadas** (apresentação → serviço → dados),
implantado como container único com duas réplicas. O estilo-alvo, caso o
domínio de notificações cresça, seria extrair um segundo serviço — um próximo
passo, não uma decisão desta entrega.

## Trade-offs das decisões

| Aspecto | Decisão tomada | Alternativa não escolhida | Motivo da escolha |
|---------|---------------|--------------------------|-------------------|
| Deploy | K3s em VM | MKS (Kubernetes Gerenciado) | Custo menor, provisionamento < 2 min, manifests idênticos |
| Banco | DBaaS gerenciado | PostgreSQL em container | Backup automático, sem administração |
| CI/CD | GitHub Actions | Deploy manual | Consistência e rastreabilidade |
| Réplicas | 2 pods | 1 pod | Disponibilidade mínima sem custo excessivo |
| API | FastAPI (Python) | Node.js, Go, Java | Curva de aprendizado baixa, alta produtividade |

## Pontos de melhoria e próximos passos

#Escalabilidade

## Escalabilidade e Resiliência

### Aplicação Stateless e Escalabilidade Horizontal
A aplicação foi projetada para ser completamente **stateless** (sem estado interno compartilhado nas instâncias), o que permite a escalabilidade horizontal simples e eficiente atrás do Load Balancer.

**Topologia Atual:** Atualmente mantemos 2 réplicas fixas ativas no cluster.
**Próximo Passo (Autoscaling):** A evolução natural é a implementação do HPA (Horizontal Pod Autoscaler), permitindo que o Kubernetes escale as réplicas automaticamente com base no consumo de métricas.
**Mínimo de Réplicas:** 2
**Máximo de Réplicas:** 6
**Gatilho (CPU Threshold):** 70% de utilização de CPU

### Considerações e Limitações da Camada de Dados
É importante destacar a assimetria entre a camada de aplicação e a camada de persistência:

**Gargalo no Banco de Dados:** O aumento no número de réplicas da aplicação expande a capacidade de processamento de requisições, mas não resolve gargalos na camada de persistência.
**Escalabilidade do PostgreSQL:** O PostgreSQL escala primordialmente na vertical (upgrade de recursos computacionais de CPU/RAM). Em cenários de alta demanda, a camada de banco costuma saturar antes da camada stateless da aplicação.

| Melhoria | Por quê |
|----------|---------|
| HTTPS / TLS | Toda API em produção deve ser acessada por HTTPS |
| Autoscaler (HPA) | Escala o número de réplicas automaticamente conforme a carga de CPU |
| Versionamento de API (`/v1/orders`) | Evoluir sem quebrar clientes existentes |
| Rate limiting | Evita abuso e protege o banco de sobrecargas |
| Migrações de schema (Alembic) | Controle de versão das mudanças no banco |
| Testes de carga (k6) | Valida o comportamento sob alto tráfego |
| Migrar para MKS | Quando precisar de HA real: como os manifests são idênticos, basta trocar o kubeconfig |

## Estimativa de Custos (Magalu Cloud)

A infraestrutura foi dimensionada para um ambiente de produção inicial / staging com foco em custo-benefício.

| Recurso | Especificação / Modelo | Modelo de Cobrança / Observação |
| :--- | :--- | :--- |
| VM K3s (Compute) | BV2-2-40 (2 vCPU, 2 GB RAM) | Cobrado por hora de uso continuo |
| DBaaS PostgreSQL | Instância Pequena | Cobrado por hora de uso (gerenciado) |
| Container Registry | Armazenamento de Imagens | Proporcional ao uso (baixo custo para imagens < 500 MB) |
