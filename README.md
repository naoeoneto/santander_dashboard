# 📊 Dashboard de Assinaturas e Faturamento

Este repositório contém um **dashboard interativo desenvolvido no Google Sheets** para análise de dados de assinaturas, tipos de plano, renovação automática e faturamento.

Este README.md explica o projeto, os dados utilizados e traz instruções para reprodução do dashboard, facilitando o entendimento e a reutilização do material.

O objetivo principal é transformar dados brutos em **informações visuais claras**, facilitando a tomada de decisão e a compreensão dos principais indicadores do negócio.

---

## 🧭 Visão Geral

O dashboard apresenta:

* Faturamento total (Big Number)
* Distribuição de faturamento por tipo de assinatura
* Comparação entre clientes com e sem renovação automática
* Tabelas dinâmicas de apoio para consolidação dos dados

Os gráficos e indicadores são atualizados automaticamente a partir das tabelas de cálculo.

---

## 🗂️ Estrutura da Planilha

A planilha está organizada nas seguintes abas principais:

* **Assets** - Aba contendo paleta de cores e imagens utilizadas. (aba oculta)
* **Base / Dados** – Contém os dados originais utilizados na análise. (aba oculta)
* **Cálculos** – Aba intermediária com tabelas dinâmicas e métricas consolidadas. (aba oculta)
* **Dashboard** – Aba final com gráficos e indicadores visuais (Big Numbers).

---

## 📌 Principais Indicadores

Alguns dos indicadores disponíveis no dashboard:

* **Faturamento Total**
* **Faturamento por Tipo de Assinatura** (ex: Annual, Monthly, etc.)
* **Faturamento por Renovação Automática** (Yes / No)
* Quantidade de assinaturas por categoria

---

## ⚙️ Como Utilizar

1. Abra o arquivo no Google Sheets.
2. Navegue até a aba **Dashboard** para visualizar os indicadores.
3. Caso existam filtros ou segmentações, utilize-os para explorar diferentes cenários.
4. Para atualizar os dados:

   * Atualize a aba de dados base
   * Recarregue as tabelas dinâmicas em **Dados → Atualizar tabela dinâmica**

Todos os gráficos e Big Numbers serão atualizados automaticamente.

---

## 🛠️ Tecnologias e Recursos Utilizados

* Google Sheets
* Tabelas Dinâmicas
* Gráficos nativos do Sheets
* Fórmulas de agregação (`SUM`, referências entre abas, etc.)
* Formatação personalizada para criação de indicadores estilo KPI (Big Numbers)

---

## 🎯 Objetivo do Projeto

Este dashboard foi desenvolvido como exercício prático de:

* Análise exploratória de dados
* Construção de dashboards em planilhas
* Visualização de indicadores de negócio

Pode ser utilizado como base para estudos, portfólio ou adaptação a cenários reais de assinaturas e faturamento.

O dashboard também buscava responder quatro perguntas:
* Qual o faturamento total de vendas de planos anuais contendo todas as assinaturas agregadas?
* Qual o faturamento total de vendas de planos anuais separados por auto renovação e por não auto renovação?
* Qual o total de assinaturas do EA Pass?
* Qual o total de assinaturas do Minecraft Pass?

---

## 📎 Observações

* Os nomes das abas e campos podem ser ajustados conforme a base de dados utilizada.
* O layout do dashboard pode ser facilmente adaptado para apresentações ou relatórios.

---

## 👤 Autor

<table>
  <tbody style="display: flex;">
      <td align="center"><a href="https://github.com/naoeoneto"><img src="https://avatars.githubusercontent.com/u/106770927?v=4" width="100px;" alt="Antonio Neto"/><br /><sub><b>Antonio Neto</b></sub></a><br /><a href="https://github.com/naoeoneto/LH_CD_ANTONIONETO" title="Code">💻</a></td>
      <tr/>
    <tbody/>
<table/>

---

Se você tiver sugestões ou quiser evoluir este dashboard, fique à vontade para adaptar este projeto 🚀
