# Análise Exploratória: Variáveis Associadas ao Tempo de Entrega

## Problema de negócio

Como entregador autônomo, sei na prática que o tempo de entrega está associado a mais do que a distância. Este projeto usa dados observacionais reais e públicos para descrever: **quais variáveis estão associadas ao tempo de entrega neste dataset, e com que magnitude?** Associação não implica causalidade.

## Sobre os dados

Dataset: **Food Delivery Dataset** (Kaggle, autor Gaurav Malik).

**Aviso de transparência:** dataset observacional de cidades indianas (Indore, Bangalore, Coimbatore, Chennai, entre outras), não do Rio de Janeiro. Escolhi esse dataset por ser público, real e ter as variáveis certas para este tipo de análise (trânsito, clima, distância, avaliação do entregador). O valor do projeto está no processo analítico — como explorar, limpar e interpretar dados reais — não na origem geográfica. Os resultados descrevem associações neste dataset e não devem ser generalizados para outras cidades, operações ou períodos.

## Estrutura do repositório

```
analise-exploratoria-tempo-entrega/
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

1. Como o tempo de entrega varia entre níveis de trânsito neste dataset?
2. Como o tempo de entrega varia entre condições climáticas neste dataset?
3. Existe correlação entre distância e tempo de entrega?
4. O tempo de entrega varia entre cidades?
5. Entregas múltiplas estão associadas a tempos individuais maiores?
6. Período de festival está associado a tempos maiores?



## Principais conclusões

Nas 45.593 entregas observacionais deste dataset indiano, as variáveis com as maiores diferenças associadas ao tempo de entrega, em ordem de força do efeito, são:

- **Período de festival apresentou a maior diferença isolada**: tempo médio quase dobra em dias de festival (45,5 min contra 25,99 min em dias normais). Ressalva: amostra pequena (886 entregas contra 44.048), então é um sinal forte, não uma certeza estatística robusta.
- **Entregas múltiplas apresentaram associação forte e consistente**: de 22,9 min (nenhuma entrega extra) para 47,8 min (3 entregas simultâneas).
- **Trânsito apresentou associação clara, mas moderada**: mediana sobe de 20 min (trânsito leve) para 31 min (congestionamento).
- **Clima apresentou associação visível, mas menor que a do trânsito**: dias de sol têm mediana de 20 min; a maioria das outras condições fica em 26-29 min.
- **Distância tem correlação fraca (r = 0,32)**: o achado mais contraintuitivo — fatores operacionais pesam mais que distância pura neste dataset.
- **Diferença entre tipos de cidade — achado não confiável**: "Semi-Urban" aparenta ter tempo bem maior, mas representa só 162 das 45.593 entregas (0,36%) — amostra pequena demais pra sustentar conclusão.

## Stack

Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook.

## Limitações

Dataset de cidades indianas, não específico do Rio de Janeiro. Os padrões encontrados (efeito de trânsito, clima, distância) são generalizáveis à logística de entrega, mas números absolutos não representam a realidade local.
