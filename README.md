# Desafio Técnico Indicium Lighthouse - Cientista de Dados

## Descrição
Projeto com análise de dataset do IMDB para resolução de problemas de negócio; inclui análise exploratória, gráficos, modelagem e previsão de notas do IMDB.


## Instalação
1. Criar ambiente virtual (recomendado):
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
2. Instalar pacotes:
   ```bash
    pip install -r requirements.txt


## Como Usar

* Consulta ao relatório PDF para verificar análises anteriores;
* Abrir model_pipeline.ipynb para reproduzir análises e previsões;
* Para fazer novas previsões, importar o modelo:
   ```bash
   import joblib
   pipeline = joblib.load("imdb_model.pkl")
   # Incluir dados de novos filmes para previsão
   predict_rating = pipeline.predict(new_movie_dataframe)

Espero que seja proveitoso (;
