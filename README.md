# Análise de dados logísticos com Python

Projeto de extensão da disciplina **Tópicos de Big Data em Python** (Universidade Estácio de Sá, 2025), com análise de dados de pedidos de bebidas.

## Problema

Baixa agilidade na visualização e interpretação dos dados logísticos, o que dificultava a tomada de decisão.

## Análises

1. **Perfil de compra:** frequência de pedidos x quantidade média por pedido.
2. **Pareto:** quantidade de itens por cliente.
3. **Fábrica de origem:** quantidade de registros da base por fábrica, para cada cliente.

O notebook também verifica valores ausentes e duplicados, converte as datas e gera um mapa de correlação das colunas numéricas.

## Tecnologias

Python, Pandas, Matplotlib, Seaborn, openpyxl e Google Colab. O NumPy é importado no notebook.

## Estrutura

```text
├── Projeto_Big_Data.ipynb
├── dados/
│   └── Base Trabalho.xlsx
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

## Equipe

- Alexandre Faria da Fonseca: coleta de dados e comunicação com a parte interessada
- Gabriel Fellipe Venâncio de Oliveira: documentação e limpeza dos dados
- Jonas Oliveira Silva Campos: análise, visualização e relatórios
- Nicolas da Cunha Pinto Rabelo: análise, visualização e relatórios
- Riguel Nascimento Marins da Costa: tratamento dos dados e revisão
