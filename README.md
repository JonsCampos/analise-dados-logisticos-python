# Análise de dados logísticos com Python

Projeto de extensão da disciplina **Tópicos de Big Data em Python** (Universidade Estácio de Sá, 2025), com análise de dados de pedidos de bebidas.

## Problema

Baixa agilidade na visualização e interpretação dos dados logísticos, o que dificultava a tomada de decisão.

## Análises

### 1. Perfil de compra

Frequência de pedidos x quantidade média por pedido. Os clientes destacados são ordenados pela frequência, com a quantidade média como critério de desempate.

![Frequência de pedidos x quantidade média por pedido](imagens/perfil-clientes.png)

### 2. Pareto

Quantidade de itens por cliente. Na base, 9 dos 22 clientes (41%) concentram cerca de 85% dos itens.

![Gráfico de Pareto](imagens/pareto.png)

### 3. Fábrica de origem

Quantidade de registros da base por fábrica, para cada cliente.

![Registros por fábrica de origem e cliente](imagens/fabrica-origem.png)

O notebook também verifica valores ausentes e duplicados, converte as datas e gera um mapa de correlação das colunas numéricas.

## Tecnologias

Python, Pandas, Matplotlib, Seaborn, openpyxl e Google Colab. O NumPy é importado no notebook.

## Estrutura

```text
├── Projeto_Big_Data.ipynb
├── dados/
│   └── Base Trabalho.xlsx
├── docs/
│   └── relatorio-analise-dados.pdf
├── imagens/
└── README.md
```

## Como executar

A planilha usada nas análises está em `dados/Base Trabalho.xlsx`.

**No computador:** na pasta do repositório, execute:

```bash
pip install pandas numpy matplotlib seaborn openpyxl notebook
python -m notebook Projeto_Big_Data.ipynb
```

**No Google Colab:** abra o notebook, envie o arquivo `dados/Base Trabalho.xlsx` pelo painel **Arquivos** e execute as células em ordem.

## Documentação

[Relatório do projeto](docs/relatorio-analise-dados.pdf): versão pública, sem matrículas, idades, classe social e links de compartilhamento.

O relatório informa que cerca de 20% dos clientes representam 80% dos itens. Na base deste repositório, a proporção é a indicada na análise de Pareto acima.

## Equipe

- Alexandre Faria da Fonseca: coleta de dados e comunicação com a parte interessada
- Gabriel Fellipe Venâncio de Oliveira: documentação e limpeza dos dados
- Jonas Oliveira Silva Campos: análise, visualização e relatórios
- Nicolas da Cunha Pinto Rabelo: análise, visualização e relatórios
- Riguel Nascimento Marins da Costa: tratamento dos dados e revisão
