# 📊 Análise de Corridas Uber 2024

Este projeto analisa o dataset [Uber Ride Analytics Dashboard (Kaggle)](https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard/data) com foco em **fatores que influenciam a taxa de sucesso das corridas da Uber em 2024**.

---

## 🎯 Objetivo

Investigar os principais fatores que podem impactar a taxa de sucesso das corridas da Uber, explorando dados relacionados a:

- Tipo de veículo
- Método de pagamento
- Distância das corridas
- Status das corridas (completas, canceladas, incompletas)

---

## 🔍 Pergunta de Pesquisa

> **Quais fatores influenciam mais a taxa de sucesso das corridas da Uber em 2024?**

---

## 🧩 Hipóteses

1. **Tipo de veículo**: Veículos maiores e confortáveis (como UberXL e Premier Sedan) apresentam maior taxa de sucesso, pois atraem clientes mais comprometidos.
2. **Método de pagamento**: Pagamentos digitais (UPI, Carteira Uber) reduzem cancelamentos em relação ao pagamento em dinheiro.

---

## 📂 Dataset

- **Total de corridas**: 144.770
- **Taxa de sucesso geral**: ~65,96%
- **Taxa de cancelamento**: ~25%
- **Corridas incompletas**: Restante das corridas
- **Colunas principais**:
  - `Booking Status`: Status da corrida (Completed, Incomplete, Cancelled, etc.)
  - `Vehicle Type`: Tipo de veículo solicitado
  - `Payment Method`: Método de pagamento
  - `Ride Distance`: Distância percorrida (km)
  - `Booking Value`: Valor da corrida
  - `Driver Ratings` e `Customer Rating`

---

## 🛠️ Ferramentas e Bibliotecas

- **Python 3.x**
- [Pandas](https://pandas.pydata.org/)
- [Matplotlib](https://matplotlib.org/)
- [Seaborn](https://seaborn.pydata.org/)

---

## 📈 Análises Realizadas

1. **Histogramas e KDE**: Distribuição da distância das corridas.
2. **Boxplots (com e sem outliers)**: Identificação de valores discrepantes.
3. **Heatmap**: Taxa de sucesso por tipo de veículo.
4. **Gráfico de barras**: Taxa de sucesso por método de pagamento.
5. **Boxplot comparativo**: Distância das corridas por status da corrida.

---

## 🔑 Principais Resultados

- **Tipo de veículo**: Diferença pequena, mas veículos como UberXL apresentaram taxas de sucesso levemente superiores (~92,2%) em relação a veículos menores (~91%).
- **Método de pagamento**: Taxas muito semelhantes entre métodos, com destaque para pagamentos digitais representando maior receita. 
- **Distância das corridas**: Corridas mais longas tendem a apresentar mais cancelamentos ou status incompletos.

---

## 📜 Conclusão

- **O tipo de veículo influencia levemente a taxa de sucesso.**  
  Clientes que escolhem veículos maiores parecem mais comprometidos.
- **Métodos digitais podem reduzir cancelamentos, mas o dataset não detalha isso diretamente.**  
  Uma análise estatística adicional seria necessária para comprovar.
- **Necessidade de segmentação melhor dos dados** (ex.: separar corridas canceladas por motorista vs. cliente).

---

## 🚀 Próximos Passos

- Aplicar **testes estatísticos** (ANOVA, Qui-Quadrado) para validar hipóteses.
- Criar **dashboard interativo** (usando Plotly ou Power BI).
- Explorar correlações entre **avaliações de motoristas/clientes** e taxa de sucesso.
- Criar modelos preditivos (Machine Learning) para prever cancelamentos.

---

## 📜 Estrutura do Projeto

