# geodata

Dados geoespaciais do Brasil para análise: faixas de CEP por UF, malhas GeoJSON e utilitários geográficos em Python.

## O que é

Base de referência geoespacial usada nas análises de obras e CEPs.

## Conteúdo

- `faixas_cep_uf.csv` — faixas de CEP por UF
- `ceps.xlsx` — planilha de CEPs de referência
- `br_states.json`, `gdf_brasil_corrigido.geojson/.json` — malhas do Brasil
- `geoUtils.py` — utilitários geográficos

## Uso

Importe `geoUtils.py` ou leia os arquivos com pandas/geopandas. Confira a data e a fonte de cada base antes de usar em análise oficial; CEP e malhas mudam com o tempo.
