# Dicionário de dados

## Identificação da base

- **Produto:** Base Geoespacial da Regionalização da Saúde da Bahia.
- **Arquivo:** `regionalizacao_saude_bahia_ibge2025_pdr2026.gpkg`.
- **Versão:** v1.
- **Referência cartográfica:** IBGE, 2025.
- **Referência da regionalização:** PDR Bahia, 2026.

## 1. Camada municipal (`municipios`)

Contém os limites territoriais dos 417 municípios do Estado da Bahia e suas respectivas vinculações às regiões e macrorregiões de saúde.

| Variável | Tipo | Descrição |
|---|---|---|
| `cod_ibge` | Texto | Código de identificação do município no IBGE, composto por sete dígitos. |
| `municipio` | Texto | Nome do município. |
| `regiao_saude` | Texto | Nome da região de saúde à qual o município pertence. |
| `macrorregiao` | Texto | Nome da macrorregião de saúde à qual o município pertence. |
| `cod_uf` | Texto | Código da Unidade da Federação no IBGE. |
| `uf` | Texto | Nome da Unidade da Federação. |
| `sigla_uf` | Texto | Sigla da Unidade da Federação. |
| `area_km2` | Numérico | Área territorial do município, em quilômetros quadrados, conforme atributo da malha municipal do IBGE. |

## 2. Camada das regiões de saúde (`regioes_saude`)

Contém os limites territoriais das 28 regiões de saúde do Estado da Bahia.

| Variável | Tipo | Descrição |
|---|---|---|
| `regiao_saude` | Texto | Nome da região de saúde. |
| `macrorregiao` | Texto | Nome da macrorregião de saúde à qual a região pertence. |
| `cod_uf` | Texto | Código da Unidade da Federação no IBGE. |
| `uf` | Texto | Nome da Unidade da Federação. |
| `sigla_uf` | Texto | Sigla da Unidade da Federação. |

## 3. Camada das macrorregiões de saúde (`macrorregioes_saude`)

Contém os limites territoriais das nove macrorregiões de saúde do Estado da Bahia.

| Variável | Tipo | Descrição |
|---|---|---|
| `macrorregiao` | Texto | Nome da macrorregião de saúde. |
| `cod_uf` | Texto | Código da Unidade da Federação no IBGE. |
| `uf` | Texto | Nome da Unidade da Federação. |
| `sigla_uf` | Texto | Sigla da Unidade da Federação. |

## 4. Camada estadual (`bahia`)

Contém o limite territorial do Estado da Bahia, obtido a partir da agregação das geometrias municipais.

| Variável | Tipo | Descrição |
|---|---|---|
| `cod_uf` | Texto | Código da Unidade da Federação no IBGE. |
| `uf` | Texto | Nome da Unidade da Federação. |
| `sigla_uf` | Texto | Sigla da Unidade da Federação. |

## 5. Características geométricas

As quatro camadas apresentam as seguintes características:

| Característica | Descrição |
|---|---|
| Tipo de geometria | MultiPolygon |
| Sistema de referência de coordenadas | SIRGAS 2000 |
| Código EPSG | 4674 |

## 6. Identificadores territoriais

Para a vinculação da base geoespacial a outras bases de dados, recomenda-se utilizar os seguintes atributos:

| Nível territorial | Variável de vinculação |
|---|---|
| Município | `cod_ibge` |
| Região de saúde | `regiao_saude` |
| Macrorregião de saúde | `macrorregiao` |
| Unidade da Federação | `cod_uf` |

Os códigos de identificação territorial são armazenados como texto. Para a vinculação por nomes de regiões e macrorregiões de saúde, recomenda-se verificar previamente a compatibilidade da grafia entre as bases de dados.

## 7. Fontes dos atributos

- Instituto Brasileiro de Geografia e Estatística (IBGE): Malha Municipal 2025.
- Secretaria da Saúde do Estado da Bahia (SESAB): Plano Diretor de Regionalização da Bahia, 2026.

**Data de elaboração:** 30 de novembro de 2026.
