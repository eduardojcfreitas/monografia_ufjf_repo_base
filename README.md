# Lakehouse IoT Pipeline — Baseline (Sem Data Quality Gates)

Este repositório contém a implementação de referência (**grupo de controle / baseline**) do experimento desenvolvido no Trabalho de Conclusão de Curso (TCC) do Programa de Pós-Graduação em Gerência de Projetos de Software (UFJF).

## 🎯 Objetivo do Repositório
Demonstrar o comportamento de um pipeline de dados em lote (*batch*) de sensores IoT em arquitetura Medalhão (**Bronze → Silver → Gold**) operando **sem portões automatizados de qualidade de dados (*Data Quality Gates*)** e **sem o padrão *Write-Audit-Publish* (WAP)** na esteira de CI/CD.

O propósito é evidenciar a **promoção silenciosa de dados corrompidos** (*silent bad-data promotion*) até a camada analítica final (Gold) quando alterações de código ou anomalias nos dados de origem são integradas sem bloqueios automatizados.

---

## 🏗️ Arquitetura do Pipeline

* **Plataforma:** Databricks (PySpark / Delta Lake)
* **Domínio de Dados:** Telemetria de sensores IoT em lote (*batch*)
* **Camadas Medalhão:**
  * `src/data_generator/`: Geração de lotes sintéticos e injeção controlada de falhas (*fault injection*).
  * `src/bronze/`: Ingestão dos dados brutos em formato Delta sem validação de contrato.
  * `src/silver/`: Tipagem e padronização básica sem bloqueio de anomalias.
  * `src/gold/`: Agregações analíticas finais expostas para consumo.

---

## 🌿 Estratégia de Ramificação (Git)
Adota-se o padrão **Environment Branching** com duas branches permanentes paralelas:
* `main`: Representa o ambiente de produção (**PRD**).
* `dev`: Representa o ambiente de desenvolvimento e integração (**DEV**), alimentado por *feature branches* de curta duração (`feat/*`) via *Pull Requests*.

---

## 🧪 Cenários de Injeção de Falhas Avaliados
Este repositório serve de base comparativa para medir o impacto das seguintes anomalias quando não há *Quality Gates* ativos:
1. **Schema Drift:** Alteração inesperada de tipos ou remoção/adição de colunas na origem.
2. **Nulos Críticos:** Valores ausentes em chaves identificadoras ou métricas essenciais.
3. **Duplicidade de Registros:** Reenvio de eventos de sensores sem deduplicação garantida.
4. **Valores Fora de Faixa (*Out-of-Range*):** Leituras fisicamente impossíveis ou fora dos limites operacionais.

---

## 📂 Estrutura de Diretórios

```text
├── .github/workflows/   # Esteiras de CI/CD (GitHub Actions)
├── src/
│   ├── data_generator/  # Simulador de dados IoT e injetor de falhas
│   ├── bronze/          # Scripts de ingestão na camada Bronze
│   ├── silver/          # Scripts de transformação na camada Silver
│   └── gold/            # Scripts de agregação na camada Gold
└── tests/               # Testes unitários básicos (sem validação de dados)