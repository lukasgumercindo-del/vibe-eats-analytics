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

### 🐍 1. Geração de Massa de Dados Realista (Python)
Para simular a dinâmica operacional complexa do delivery, desenvolvi um script em Python utilizando a biblioteca **Faker**. Foram criados **50.000 pedidos, 1.000 clientes, 50 restaurantes e 150 entregadores**, parametrizados com regras de negócio reais e penalidades lógicas:

* **Mecânica de Veículos:** Entregas feitas por *Bicicleta* demoram em média 3x mais por quilômetro do que por *Moto*.
* **Complexidade de Cozinha:** Pratos de maior valor (ticket alto) exigem maior tempo de preparo.
* **Gargalo Logístico:** Qualquer pedido que ultrapasse **45 minutos** de tempo total de espera do cliente (SLA estourado) recebe uma penalização de nota (recebendo avaliações 1 ou 2), simulando fielmente o comportamento de atrito do usuário real.

### 🗄️ 2. Modelagem de Dados & Inteligência SQL
Os dados simulados foram estruturados sob a modelagem dimensional Star Schema (Esquema Estrela) para garantir alta performance analítica e flexibilidade de filtros no BI:

Tabela Fato: fato_pedidos (Contém métricas de valores, tempos operacionais, distâncias e chaves de relacionamento).

Tabelas Dimensão: dim_clientes (dados cadastrais), dim_restaurantes (portfólio e categorias) e dim_entregadores (perfil operacional).

Antes de alimentar o dashboard, realizei análises em SQL utilizando agrupamentos analíticos (CASE WHEN) e junções (INNER JOIN) para segmentar as entregas por faixas de distância e entender o tempo de deslocamento por tipo de veículo.


### 📊 3. Business Intelligence e Engenharia DAX
O painel foi construído no Power BI Desktop aplicando **Modo Escuro (Dark Mode)**, reduzindo a fadiga visual e destacando os alertas operacionais em tons quentes de laranja e amarelo (paleta inspirada no nicho alimentício).

Para suportar as decisões táticas e estratégicas, implementei métricas analíticas e de controle de SLA complexas em **DAX (Data Analysis Expressions)**:

* **Faturamento Total:**
  ```dax
  Faturamento Total = SUM(pedidos[valor_prato])

* **Tempo Médio de Entrega:**
```dax
Tempo Medio Entrega = AVERAGE(pedidos[tempo_total_minutos])

```dax
Controle de SLA (Atrasos acima de 45 min):
Pedidos Atrasados = CALCULATE([Total Pedidos], pedidos[tempo_total_minutos] > 45)

```dax
Taxa Crítica de Atraso %:
Taxa de Atraso % = DIVIDE([Pedidos Atrasados], [Total Pedidos], 0)
