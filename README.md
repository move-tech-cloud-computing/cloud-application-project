#  move-tech-cloud-application-comp-3
> Parte do curso **Move Tech** — Magalu × Prósper Digital Skills  
> Formação em Cloud Computing para iniciantes

---

# E-Commerce Cloud Application — Magalu Cloud (MGC)

[![Deploy Pipeline](https://github.com/santesther/projeto-final-move-tech-cloud/actions/workflows/deploy.yml/badge.svg)](https://github.com/santesther/projeto-final-move-tech-cloud/actions)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/downloads/release/python-3110/)
[![Kubernetes](https://img.shields.io/badge/kubernetes-k3s-informational.svg)](https://k3s.io/)
[![Cloud Provider](https://img.shields.io/badge/cloud-Magalu_Cloud-0086ff.svg)](https://magalu.cloud/)

API REST de micro e-commerce para gestão de pedidos e itens, desenvolvida com **FastAPI** e **SQLAlchemy**, implantada de forma totalmente automatizada na **Magalu Cloud (MGC)** com foco em alta disponibilidade, resiliência e observabilidade completa.

---

## Visão Geral da Arquitetura

A solução adota o estilo arquitetural de **monolito em camadas** ($Apresentação \rightarrow Serviço \rightarrow Dados$), containerizada e orquestrada em Kubernetes (K3s em VM MGC), integrada a um banco relacional gerenciado (DBaaS PostgreSQL) e monitorada por Prometheus + Grafana.

```mermaid
graph TD
    Client[Cliente / Browser] -->|HTTP / Port 80| ServiceLB[Klipper ServiceLB / LoadBalancer]
    
    subgraph MGC ["Magalu Cloud (MGC)"]
        subgraph VM ["VM BV2-2-40 (K3s Cluster)"]
            ServiceLB --> Pod1["App Pod 1 (FastAPI)"]
            ServiceLB --> Pod2["App Pod 2 (FastAPI)"]
            
            Prometheus["kube-prometheus-stack (Prometheus)"] -->|Scrape /metrics 30s| Pod1
            Prometheus -->|Scrape /metrics 30s| Pod2
            Grafana["Grafana Dashboard"] -->|Query PromQL| Prometheus
        end
        
        DBaaS[("DBaaS PostgreSQL
        (move-tech-db)")]
        Registry["Container Registry
        (MGC)"]
    end

    Pod1 -->|TCP 5432| DBaaS
    Pod2 -->|TCP 5432| DBaaS
    
    subgraph CICD ["CI/CD Pipeline"]
        GHA["GitHub Actions"] -->|Push Image| Registry
        GHA -->|kubectl apply| VM
    end
```

## Executando Localmente

### Pré-requisitos
* Docker e Docker Compose instalados.
* Python 3.11+ e Poetry (opcional para rodar sem container).

### Rodando com Docker Compose
```bash
# Clone o repositório
git clone [https://github.com/santesther/projeto-final-move-tech-cloud.git](https://github.com/santesther/projeto-final-move-tech-cloud.git)
cd projeto-final-move-tech-cloud

# Suba a aplicação e o banco local
docker-compose up -d --build

# Teste o endpoint de saúde
curl http://localhost:8000/health
