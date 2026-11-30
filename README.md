# Base Geoespacial da Regionalização da Saúde da Bahia

## Apresentação

Este repositório disponibiliza uma base geoespacial da regionalização da saúde do Estado da Bahia, elaborada a partir da Malha Municipal do Instituto Brasileiro de Geografia e Estatística (IBGE), referente ao ano de 2025, e do Plano Diretor de Regionalização (PDR) da Bahia de 2026.

A iniciativa tem como objetivo facilitar o acesso e a utilização de dados geoespaciais da regionalização da saúde, contribuindo para o desenvolvimento de análises espaciais, estudos epidemiológicos, atividades de vigilância em saúde, planejamento e gestão do Sistema Único de Saúde (SUS).

## Base geoespacial

O arquivo `regionalizacao_saude_bahia_ibge2025_pdr2026.gpkg` reúne quatro camadas territoriais em um único GeoPackage:

| Camada | Descrição | Número de feições |
|---|---|---:|
| `municipios` | Municípios da Bahia | 417 |
| `regioes_saude` | Regiões de saúde | 28 |
| `macrorregioes_saude` | Macrorregiões de saúde | 9 |
| `bahia` | Limite estadual | 1 |

## Download da base geoespacial

A base geoespacial está disponível para download em
formato GeoPackage (.gpkg).

**Versão:** v1

**Tamanho do arquivo:** 28,96 MiB

[Baixar base geoespacial — IBGE 2025 e PDR 2026](https://github.com/TalitaUrpia/geodados_regionalizacao_saude_bahia/releases/download/v1/regionalizacao_saude_bahia_ibge2025_pdr2026.gpkg)

## Características técnicas

- **Abrangência geográfica:** Estado da Bahia, Brasil.
- **Formato:** GeoPackage (.gpkg).
- **Tipo de geometria:** MultiPolygon.
- **Sistema de referência de coordenadas:** SIRGAS 2000.
- **Código EPSG:** 4674.
- **Referência cartográfica:** 2025.
- **Referência da regionalização da saúde:** 2026.
- **Ferramentas utilizadas:** QGIS e R.

## Dicionário de dados

A descrição dos atributos das quatro camadas territoriais, incluindo os nomes das variáveis, tipos de dados e identificadores territoriais, está disponível no [Dicionário de dados](documentacao/dicionario_de_dados.md).

## Fontes dos dados

- **Instituto Brasileiro de Geografia e Estatística (IBGE):** Malha Municipal 2025.
- **Secretaria da Saúde do Estado da Bahia (SESAB):** Plano Diretor de Regionalização (PDR) da Bahia, 2026.

## Metodologia de elaboração

A base geoespacial foi elaborada a partir da vinculação dos municípios da malha territorial do IBGE às respectivas regiões e macrorregiões de saúde, conforme o PDR da Bahia de 2026.

Os limites das regiões de saúde, das macrorregiões de saúde e do estado foram obtidos por meio da agregação das geometrias municipais, utilizando a ferramenta Dissolver do QGIS.

As quatro camadas foram reunidas em um único arquivo GeoPackage, com padronização dos atributos no R.

## Possibilidades de aplicação

- Elaboração de mapas temáticos;
- Análises espaciais e epidemiológicas;
- Monitoramento de indicadores de saúde;
- Produção de boletins epidemiológicos;
- Planejamento e gestão regional do SUS;
- Desenvolvimento de painéis de informações em saúde;
- Pesquisas científicas e atividades acadêmicas.

## Utilização

O arquivo GeoPackage pode ser utilizado em softwares de geoprocessamento e ambientes de análise de dados compatíveis com esse formato, como QGIS, ArcGIS, R e Python.

## Considerações

Esta base geoespacial constitui um produto derivado da Malha Municipal Digital 2025 do IBGE, elaborada mediante integração de informações da regionalização da saúde da Bahia, agregação de polígonos municipais, adequação dos atributos e conversão para o formato GeoPackage.

A Malha Municipal Digital 2025 é disponibilizada pelo IBGE sob licença compatível com a Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), conforme estabelecido nas Notas Metodológicas nº 01/2026.

Os limites territoriais representados são aproximados e não constituem instrumentos legais de demarcação territorial.

Esta base não constitui publicação oficial do IBGE ou da Secretaria da Saúde do Estado da Bahia (SESAB). Sua utilização é de responsabilidade do usuário.

## Licença

As contribuições originais deste projeto são disponibilizadas sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

A licença permite a utilização, adaptação e redistribuição do material licenciado, inclusive para fins comerciais, desde que sejam atribuídos os devidos créditos.

Os dados provenientes de terceiros permanecem sujeitos às respectivas condições de utilização.

Consulte o arquivo [LICENSE](LICENSE) para mais informações.

## Como citar esta base

URPIA, Talita Moreira. Base geoespacial da regionalização da saúde da Bahia: IBGE 2025 e PDR 2026. Versão 1. 2026.
Disponível em: https://github.com/TalitaUrpia/geodados_regionalizacao_saude_bahia.

### Fonte para produtos cartográficos

Fonte: IBGE (Malha Municipal Digital, 2025) e SESAB (Plano Diretor de Regionalização, 2026). Base geoespacial elaborada por Talita Urpia (2026).

## Atualização

- **Versão:** 1.0.0
- **Data de elaboração:** 30 de novembro de 2026.
