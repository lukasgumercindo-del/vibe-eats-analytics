# 🍕 VibeEats Analytics: Otimização de SLA e Logística de Delivery

![Power BI Dashboard Banner](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

> **Status do Projeto:** Concluído 🚀

---

## 📖 O Storytelling do Projeto: O Desafio do VibeEats

O **VibeEats** é um aplicativo de delivery de comida em rápida expansão que atende as principais capitais do Brasil. Recentemente, a diretoria de operações começou a notar uma chuva de avaliações negativas nas lojas de aplicativos. O principal motivo de reclamação? **Atrasos nas entregas.**

Como analista de dados, assumi a missão de estruturar toda a base histórica da empresa para responder a uma pergunta de milhões de reais: 
*“Onde estão os gargalos que estão atrasando nossas entregas e destruindo a nossa nota média?”*

Para resolver esse mistério, liderei o projeto em 3 grandes etapas: **Engenharia de Dados**, **Modelagem de Dados Relacional** e **Visualização Analítica (BI)**.

---

## 🛠️ Arquitetura e Tecnologia do Projeto

O fluxo de dados foi desenhado para seguir as melhores práticas de engenharia e modelagem do mercado:

```text
  [ Python (Faker) ] ──> [ Arquivos CSV ] ──> [ Banco de Dados SQL ] ──> [ Power BI (DAX / Star Schema) ]
