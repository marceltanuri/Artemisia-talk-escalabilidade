---
marp: true
theme: uncover
class: invert
paginate: true
header: 'Programa Artemisia | Rodada Técnica'
footer: 'Aplicações para o Mundo Real - Prof. Marcel'
style: |
  section {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    font-size: 24px;
  }
  h1 { color: #00d4ff; font-size: 50px; }
  h2 { color: #00d4ff; font-size: 40px; }
  h3 { color: #f1f1f1; opacity: 0.8; }
  blockquote {
    background: #333;
    border-left: 10px solid #00d4ff;
    font-style: italic;
    padding: 10px;
  }
  code { background: #222; color: #ff79c6; }
  .small-text { font-size: 18px; }
---

# Aplicações Prontas para o Mundo Real 🚀
## Do Local ao SaaS de Escala

**Prof. Marcel**
*Ref: Martin Kleppmann & Robert C. Martin*

---

## 1. O Trilema do DDIA
### (Design-Intensive Data Applications)

Segundo Martin Kleppmann, um sistema "pronto" deve equilibrar:

1. **Reliability (Confiabilidade):** Funciona mesmo se o hardware falhar ou o dev errar.
2. **Scalability (Escalabilidade):** Como lidamos com o crescimento? (Carga vs. Desempenho).
3. **Maintainability (Manutenibilidade):** Operabilidade, Simplicidade e Evoluibilidade.

---

## 2. Clean Architecture
### Blindando o Core Business

A regra de ouro de Robert C. Martin:
> "As dependências de código devem apontar apenas para dentro, em direção às políticas de alto nível."

- **The Dependency Rule:** O banco de dados é um detalhe. A Web é um detalhe. O SaaS é um detalhe.
- **Entities:** Onde vive a regra de ouro das "Ações".
- **Use Cases:** Onde vive o fluxo de valor.

---

---


Clean Arch, InfoSec, System Design

Proposta de case: Preparado para consumo intenso. 

A iniciativa local do sistema de Ações (pequenos projetos) fez sucesso e agora é necessário escalar para tornar o produto em SaaS. Considere múltiplos clientes e cada um com o seu gerenciamento segmentado. Gerencia a demanda de consumo para que não haja concorrência no consumo e diferentes clientes gerem ruído entre si na disponibilidade e experiência de utilização.

---

### Camadas & Fluxo de Controle



1. **Enterprise Business Rules (Entities)**
2. **Application Business Rules (Use Cases)**
3. **Interface Adapters (Gateways/Controllers)**
4. **Frameworks & Drivers (External Agency)**

*Dica: O `TenantContext` deve ser injetado nos Use Cases via Adapters.*

---

## 3. System Design: Multi-tenancy
### Resolvendo o Case "Ações SaaS"

Para evitar o **Noisy Neighbor Effect**:

- **Particionamento (DDIA Cap 6):** Como dividir a carga? No SaaS, o `tenant_id` é sua chave de partição lógica.
- **Service-Level Objectives (SLOs):** Definir percentis (p99) de tempo de resposta por cliente.

---

### Estratégias de Isolamento de Dados

- **Pool (Tabela Compartilhada):** - *Vantagem:* Barato e fácil de gerenciar.
  - *Risco:* Vazamento de dados (Bug no `WHERE clause`).
- **Silo (Instância Separada):**
  - *Vantagem:* Isolamento total de performance e segurança.
  - *Risco:* Pesadelo operacional de custos.

---

### Escalabilidade Assíncrona (DDIA Cap 10/11)

Não deixe um cliente esperar o outro terminar!

- **Log-based Message Brokers (Kafka/RabbitMQ):**
  - O processamento de "Ações" pesadas vira um fluxo de eventos.
  - **Consumer Groups:** Escalamos workers dinamicamente conforme o volume de cada tenant.

---

## 4. InfoSec: A "Fortaleza" SaaS

Segurança não é opcional, é feature core:

1. **Isolation Enforcement:** RLS (Row Level Security) no Postgres é o padrão ouro.
2. **Zero Trust Inside:** Não confie na rede. Valide o `tenant_id` em cada camada da Clean Arch.
3. **Secrets Management:** Use HashiCorp Vault ou AWS Secrets Manager para gerenciar chaves de criptografia por cliente.

---

### Proteção de API e Abuso

- **WAF (Web Application Firewall):** Proteção contra SQLi e XSS.
- **Throttling Adaptativo:** Se o Cliente X ultrapassa a cota, ele recebe `HTTP 429 (Too Many Requests)` sem afetar o Cliente Y.
- **Audit Logging Imutável:** Registre todas as mudanças de estado para conformidade (LGPD/GDPR).

---
