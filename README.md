# Painel Comercial — Rede de Lojas · Vendas 2024–2025

Dashboard de análise de vendas em Power BI, para uma rede de lojas. Dados fictícios para fins didáticos.

![Print do painel comercial em Power BI](dashboard-power-bi-print.png)

## O que o dashboard mostra

- Filtros por Ano (padrão: 2025) e por Região
- Cartões com os principais indicadores de vendas
- Evolução das vendas ao longo do tempo
- Acompanhamento de meta
- Vendas por categoria
- Ranking das lojas

## Tecnologias

- Power BI
- DAX (medidas na tabela _Medidas)
- Visual personalizado HTML Content

## Modelo de dados

- dLojas — lojas e Região
- dCalendario — calendário e Ano
- _Medidas — medidas em DAX: HTML Cartões, HTML Evolução, HTML Meta, HTML Categorias, HTML Ranking Lojas

## Como abrir

1. Abra o arquivo DASHBOARD1.pbix no Power BI Desktop.
2. Use os filtros de Ano e Região para explorar as vendas.
3. Página única, 1920x1080, tema escuro.

## Finalidade de cada etapa

1. Modelagem: organizar lojas e calendário para filtrar as vendas por ano e região.
2. Medidas em DAX: calcular os indicadores usados nos cartões, na evolução, na meta, nas categorias e no ranking.
3. Visualização: apresentar os números de forma clara, para apoiar decisões comerciais.
