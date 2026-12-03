# Análise de Vendas de E-commerce: Olist

Análise exploratória de dados do e-commerce brasileiro Olist, com foco em responder perguntas de negócio sobre categorias, sazonalidade e ticket médio por região.

## Contexto

A Olist é uma plataforma que conecta pequenos lojistas a grandes marketplaces no Brasil. O dataset público contém cerca de 100 mil pedidos feitos entre 2016 e 2018, divididos em várias tabelas (pedidos, itens, produtos, clientes etc.).

O objetivo deste projeto é praticar o fluxo completo de um analista de dados: carregar, entender, limpar, juntar e analisar os dados, transformando os resultados em insights.

## Perguntas de negócio

1. **Quais categorias de produto vendem mais?**
2. **Existe sazonalidade nas vendas?** (por mês e por hora do dia)
3. **Como o número de pedidos e o ticket médio variam entre as regiões do Brasil?**

## Dados

- **Fonte:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Tabelas utilizadas:**

| Tabela | Conteúdo | Chave de ligação |
|---|---|---|
| `olist_orders_dataset` | pedidos, status e datas | `order_id`, `customer_id` |
| `olist_order_items_dataset` | itens de cada pedido, preço e frete | `order_id`, `product_id` |
| `olist_products_dataset` | cadastro de produtos e categoria | `product_id`, `product_category_name` |
| `olist_customers_dataset` | localização do cliente | `customer_id` |
| `product_category_name_translation` | tradução das categorias para inglês | `product_category_name` |

> Os arquivos CSV não estão incluídos no repositório por causa do tamanho. Veja a seção "Como reproduzir".

## Tratamento dos dados

- **Apenas pedidos com status `delivered`**, para não distorcer a receita com pedidos cancelados ou não concluídos.
- **Tabelas unidas com `merge`** pelas chaves `order_id`, `product_id`, `customer_id` e `product_category_name`.
- **Ticket médio calculado por pedido**, somando os itens de cada pedido antes de tirar a média.
- **Categorias sem tradução ou nulas:** [descreva aqui o que você decidiu fazer].

## Principais resultados

### 1. Categorias mais vendidas

As cinco categorias com maior receita:

1. `health_beauty`
2. `watches_gifts`
3. `bed_bath_table`
4. `sports_leisure`
5. `computers_accessories`

### 2. Sazonalidade

- **Mês a mês:** a receita cresceu de forma quase contínua ao longo de 2017 e **atingiu o pico em novembro de 2017 (cerca de R$ 1 milhão)**, impulsionada pela **Black Friday**. Em dezembro houve queda, e em janeiro de 2018 a receita voltou a subir. Ao longo de 2018 ela se manteve num patamar acima de 2017, entre R$ 0,8 e 1,0 milhão por mês, com leve queda de junho em diante.
- **Hora do dia:** os pedidos se concentram **entre 10h e 22h**, num patamar relativamente estável (cerca de 5,6 mil a 6,5 mil pedidos por hora). O maior volume é às **16h**, seguido de perto por 11h, 13h, 14h e 15h. Entre 0h e 7h o volume é muito baixo, com o mínimo entre 3h e 5h.

### 3. Pedidos, ticket médio e frete por região

| Região | Pedidos | Ticket médio (R$) | Mediana (R$) | Frete médio (R$) |
|---|---|---|---|---|
| Norte | 1.796 | 182,11 | 105,00 | 41,35 |
| Nordeste | 9.044 | 165,53 | 99,09 | 35,99 |
| Centro-Oeste | 5.624 | 150,60 | 89,99 | 26,49 |
| Sul | 13.814 | 137,68 | 88,38 | 24,35 |
| Sudeste | 66.200 | 130,64 | 82,80 | 19,84 |

- Total analisado: **96.478 pedidos entregues**.
- O **Sudeste concentra a maior parte dos pedidos**, mas tem o **menor ticket médio** do país.
- O **Norte tem o menor volume (1.796 pedidos) e o maior ticket médio (R$ 182,11)**.
- A **mediana é bem menor que a média em todas as regiões**, o que indica pedidos de valor alto puxando a média para cima. Mesmo assim, a **ordem entre as regiões se mantém na mediana**, então o padrão não vem só de outliers.
- O **frete médio cresce com a distância do Sudeste**: de R$ 19,84 no Sudeste a R$ 41,35 no Norte, mais que o dobro.
- Regiões com frete mais caro também têm ticket e mediana mais altos.

## Interpretação e recomendações

- A Black Friday é o principal momento de vendas do ano: vale concentrar campanhas e estoque em novembro.
- O volume de pedidos é alto e estável das 10h às 22h, com maior volume às 16h. Campanhas podem se concentrar nesse intervalo, e vale testar horários específicos dentro dele.
- Onde o frete é mais caro, o ticket tende a ser maior. Uma hipótese a testar é que clientes dessas regiões reúnem mais itens por pedido ou compram produtos mais caros para diluir o frete. Dá para verificar comparando itens por pedido e categorias por região.
- [Adicione outras recomendações baseadas nos seus dados.]

## Tecnologias

- Python 3
- pandas e NumPy
- matplotlib e seaborn
- Jupyter Notebook (VS Code)

## Como reproduzir

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/projeto-olist.git
   cd projeto-olist
   ```
2. Crie e ative o ambiente virtual:
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Linux/Mac
   ```
3. Instale as dependências:
   ```bash
   python -m pip install -r requirements.txt
   ```
4. Baixe o dataset no [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) e coloque os arquivos `.csv` dentro da pasta `data/`.
5. Abra o `analise.ipynb` e execute as células em ordem.

## Estrutura do projeto

```
projeto-olist/
├── data/              # CSVs originais (não versionados)
├── analise.ipynb      # notebook com a análise completa
├── requirements.txt
├── .gitignore
└── README.md
```

## Próximos passos

- Analisar o tempo de entrega por região.
- Investigar a relação entre frete e ticket médio.
- Criar um dashboard interativo (Streamlit ou Power BI).

## Autor

**Mateus Dantas**
[LinkedIn](https://linkedin.com/in/mateeusdantas/ | [GitHub](https://github.com/devmateeus)