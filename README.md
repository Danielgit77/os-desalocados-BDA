# os-desalocados-BDA

# 🥊 Predição de Evasão (Churn)

Projeto de Ciência de Dados e *Machine Learning* desenvolvido para prever a probabilidade de cancelamento de alunos de uma academia de artes marciais em um horizonte de **60 dias**, permitindo ações preventivas de retenção.

> **Instituição:** Faculdade Impacta  
> **Grupo:** Os Desalocados  
> **Metodologia:** CRISP-DM (*Cross-Industry Standard Process for Data Mining*)

---

## 📋 Sobre o Projeto

A retenção de alunos é um dos maiores desafios operacionais e financeiros em academias e estúdios de artes marciais. Quando o cancelamento ocorre sem aviso prévio, a perda de receita recorrente já aconteceu.

Este projeto transforma o histórico transacional e comportamental dos alunos em um **sistema preventivo de alerta de evasão**, classificando a base ativa em faixas de risco (**Alto**, **Médio** e **Baixo**) para apoiar a tomada de decisão da equipe comercial e de atendimento.

### 🎯 Objetivos
* **Negócio:** Reduzir a taxa de cancelamento (*churn*) por meio de abordagens proativas antes do desligamento definitivo.
* **Técnico:** Construir um pipeline preditivo livre de vazamento temporal (*data leakage*) utilizando *snapshots* mensais e comparar diferentes algoritmos de classificação supervisionada.

---

## 📊 Base de Dados e Engenharia de Atributos

Os dados utilizados referem-se a uma base sintética estruturada no modelo dimensional (`Modelo_Dimensional_v2_Apex_PowerBI.xlsx`), cobrindo o período de **outubro de 2025 a setembro de 2026**:

* **1.000 alunos** cadastrados na base histórica.
* **6.293 observações mensais (*snapshots*)** construídas ao final de cada mês de referência.
* **25 variáveis preditoras**, divididas em:
  * **Frequência e Engajamento:** Total de check-ins, média de treinos por semana, variação de frequência e dias desde o último treino (recência).
  * **Financeiro e Adimplência:** Quantidade de faturas em atraso, dias de atraso acumulado, valor do plano e histórico de pagamentos.
  * **Perfil Cadastral e Contrato:** Tempo de casa (*tenure*), modalidade principal, tipo de plano, idade e canal de aquisição.
* **Variável Alvo (`churn_60d`):** Indica se o aluno ativo na data de corte cancelou a matrícula nos **60 dias seguintes**.

---

## 🤖 Modelagem e Resultados

Para garantir uma avaliação realista, **25% dos alunos** foram separados exclusivamente para o conjunto de teste final (divisão agrupada por ID do aluno, evitando que registros do mesmo aluno aparecessem no treino e no teste).

Foram avaliados quatro algoritmos de classificação:

| Modelo | ROC-AUC (Teste) | Observações |
| :--- | :---: | :--- |
| **Regressão Logística (Campeão)** | **0,752** | Melhor capacidade de generalização, estabilidade e interpretabilidade |
| **Gradient Boosting** | 0,738 | Bom desempenho, mas com maior complexidade |
| **Random Forest** | 0,729 | Menor sensibilidade em comparação aos modelos lineares |
| **Árvore de Decisão** | 0,681 | *Baseline* interpretável, porém com maior variância |

### 🔍 Principais Fatores de Evasão
A análise de importância das variáveis (*feature importance* e coeficientes da Regressão Logística) revelou que:
1. **Inadimplência e Atrasos de Pagamento** são os sinais preditivos mais fortes de cancelamento iminente.
2. **Queda na Frequência Recente** (aumento nos dias sem treinar) precede fortemente o pedido de desligamento.
3. **Tempo de Permanência (*Tenure*)** atua como fator protetor: alunos nos primeiros meses apresentam maior vulnerabilidade.

---

## 🚀 Implantação e Saída para Negócio

Na etapa de implantação (*Deployment*), o modelo campeão foi aplicado sobre os **689 alunos ativos em setembro de 2026**, gerando uma tabela de escoragem pronta para integração com **PostgreSQL** e visualização no **Power BI**:

* 🔴 **Risco Alto:** Prioridade máxima para contato ativo da equipe de retenção / oferta de renegociação.
* 🟡 **Risco Médio:** Ações de engajamento (convite para aulas especiais, acompanhamento de treino).
* 🟢 **Risco Baixo:** Fluxo normal de relacionamento.

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python 3.10+
* **Manipulação de Dados:** `pandas`, `numpy`, `openpyxl`
* **Machine Learning:** `scikit-learn`
* **Visualização de Dados:** `matplotlib`, `seaborn`, Power BI
* **Banco de Dados:** PostgreSQL

---

## 📁 Estrutura do Repositório

```text
├── data/
│   └── Modelo_Dimensional_v2_Apex_PowerBI.xlsx   # Base de dados dimensional
├── notebooks/
│   └── modelagem_churn_apex.ipynb                # Pipeline de snapshots, treino e avaliação
├── docs/
│   └── Entrega_Final_Os_Desalocados.docx         # Relatório técnico completo (CRISP-DM)
└── README.md
