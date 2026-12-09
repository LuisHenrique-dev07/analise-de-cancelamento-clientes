# 📊 Análise de Cancelamento de Clientes (Customer Churn)

## 📌 Sobre o projeto

Este projeto tem como objetivo analisar o cancelamento de clientes de uma empresa com mais de 800 mil clientes, buscando identificar padrões e possíveis fatores relacionados à saída dos consumidores.

A proposta é utilizar Python para explorar os dados, identificar problemas na base, realizar tratamentos e visualizar informações que possam auxiliar a empresa na compreensão dos cancelamentos e na tomada de decisões.

## 🎯 Objetivos

- Analisar a quantidade e o percentual de clientes que cancelaram os serviços.
- Identificar possíveis fatores relacionados ao cancelamento.
- Investigar a relação entre duração dos contratos e cancelamentos.
- Analisar a influência das ligações para o call center.
- Verificar a relação entre atrasos nos pagamentos e cancelamentos.
- Explorar possíveis ações para melhorar a retenção de clientes.

## 🛠️ Tecnologias e bibliotecas utilizadas

- **Python:** linguagem utilizada no desenvolvimento do projeto.
- **Pandas:** manipulação, exploração e tratamento dos dados.
- **Plotly:** criação de gráficos interativos para visualização dos dados.

## 🔎 Etapas do projeto

### 1. Importação dos dados
Importação da base de dados `cancelamentos.csv` utilizando a biblioteca Pandas.

### 2. Exploração dos dados
Análise inicial da base para compreender as informações disponíveis, identificar as colunas e verificar possíveis problemas nos dados.

### 3. Tratamento dos dados
Verificação de informações ausentes e remoção de registros com valores vazios utilizando o método `dropna()`.

### 4. Análise dos cancelamentos
Identificação da quantidade de clientes que cancelaram e dos que permaneceram ativos, além do cálculo do percentual de cancelamento.

### 5. Análise exploratória e visualização
Criação de gráficos com Plotly para investigar a relação entre diferentes características dos clientes e os cancelamentos.

Foram analisados principalmente:
- Duração do contrato;
- Quantidade de ligações para o call center;
- Dias de atraso no pagamento.

### 6. Filtragem dos dados
Aplicação de filtros na base para analisar os resultados após a exclusão de determinados grupos de clientes:
- Contratos diferentes de mensal;
- Clientes com até 4 ligações para o call center;
- Clientes com até 20 dias de atraso no pagamento.

## 💡 Principais aprendizados

O desenvolvimento deste projeto permitiu praticar conceitos importantes de Análise de Dados, desde a importação e preparação de uma base até a exploração e visualização das informações.

Também foi possível compreender melhor como os dados podem ajudar as empresas a investigar problemas, identificar padrões e levantar oportunidades de melhoria nos processos de negócio.

## 📚 Conhecimentos desenvolvidos

- Manipulação de DataFrames com Pandas;
- Importação de arquivos CSV;
- Tratamento de valores ausentes;
- Análise de dados com Python;
- Aplicação de filtros e condições;
- Cálculo de frequências e porcentagens;
- Visualização de dados com Plotly;
- Interpretação de informações para apoiar decisões de negócio.

---

**Projeto desenvolvido com foco no aprendizado prático de Python e Análise de Dados.**
