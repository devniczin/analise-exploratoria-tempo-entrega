# Análise Exploratória: Fatores que Influenciam o Tempo de Entrega

## Problema de negócio

Como entregador autônomo, sei na prática que o tempo de entrega não depende só da distância — trânsito, clima e volume de pedidos simultâneos mudam o resultado. Este projeto usa dados reais e públicos para responder: **quais fatores mais pesam no tempo de entrega, e o quanto?**

## Sobre os dados

Dataset: **Food Delivery Dataset** (Kaggle, autor Gaurav Malik).

**Aviso de transparência:** os dados são de cidades indianas (Indore, Bangalore, Coimbatore, Chennai, entre outras), não do Rio de Janeiro. Escolhi esse dataset por ser público, real e ter as variáveis certas para este tipo de análise (trânsito, clima, distância, avaliação do entregador). O valor do projeto está no processo analítico — como explorar, limpar e interpretar dados reais — não na origem geográfica.

## Estrutura do repositório

```
analise-tempo-entrega-rj/
├── data/
│   └── deliverytime.csv       # baixe do Kaggle e coloque aqui (não versionado)
├── notebooks/
│   └── analise_exploratoria.ipynb
├── requirements.txt
└── README.md
```

## Como rodar

1. Baixe o dataset no Kaggle (busque "Food Delivery Dataset", autor Gaurav Malik) e salve como `data/deliverytime.csv`.
2. Crie um ambiente virtual e instale as dependências:
   ```bash
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
3. Abra o notebook:
   ```bash
   jupyter notebook notebooks/analise_exploratoria.ipynb
   ```
4. Rode as células em ordem.

## Perguntas respondidas

1. O trânsito afeta o tempo de entrega, e o quanto?
2. O clima afeta o tempo de entrega?
3. Existe correlação entre distância e tempo de entrega?
4. O tempo de entrega varia entre cidades?
5. Entregas múltiplas atrasam a entrega individual?
6. Período de festival impacta o tempo?

## Principais conclusões

## Principais conclusões

Analisando 45.593 entregas do dataset, os fatores que mais impactam o tempo de entrega, em ordem de força do efeito, são:

- **Período de festival é o fator isolado mais forte**: tempo médio quase dobra em dias de festival (45,5 min contra 25,99 min em dias normais). Ressalva: amostra pequena (886 entregas contra 44.048), então é um sinal forte, não uma certeza estatística robusta.
- **Entregas múltiplas têm efeito forte e consistente**: de 22,9 min (nenhuma entrega extra) para 47,8 min (3 entregas simultâneas).
- **Trânsito tem efeito claro, mas moderado**: mediana sobe de 20 min (trânsito leve) para 31 min (congestionamento).
- **Clima tem efeito visível, mas menor que trânsito**: dias de sol têm mediana de 20 min; a maioria das outras condições fica em 26-29 min.
- **Distância tem correlação fraca (r = 0,32)**: o achado mais contraintuitivo — fatores operacionais pesam mais que distância pura neste dataset.
- **Diferença entre tipos de cidade — achado não confiável**: "Semi-Urban" aparenta ter tempo bem maior, mas representa só 162 das 45.593 entregas (0,36%) — amostra pequena demais pra sustentar conclusão.

## Stack

Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook.

## Limitações

Dataset de cidades indianas, não específico do Rio de Janeiro. Os padrões encontrados (efeito de trânsito, clima, distância) são generalizáveis à logística de entrega, mas números absolutos não representam a realidade local.
