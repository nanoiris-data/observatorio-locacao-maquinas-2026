Página canônica do estudo: https://locadorasdemaquinas.com.br/observatorio

# Observatório da locação de máquinas no Brasil 2026 — dados agregados

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24979988.svg)](https://doi.org/10.5281/zenodo.24979988)

Dados agregados do «Observatório da locação de máquinas e equipamentos no Brasil 2026», estudo feito pela NanoIris em exclusiva para locadorasdemaquinas.com.br. Contém só tabelas agregadas já publicadas na página do observatório: nenhuma razão social, nenhum dado de pessoas.

- **Autoria:** NanoIris (https://nanoiris.com)
- **Data:** 2026-12-06 (dados), 2026-12-08 (publicação)
- **Licença:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Atribuição: «Elaboração NanoIris sobre dados públicos da Receita Federal, IBGE e PNCP (CC BY 4.0)» e link para https://locadorasdemaquinas.com.br/observatorio.
- **DOI:** https://doi.org/10.5281/zenodo.24979988

## Arquivos

### `data/observatorio-locacao-maquinas-2026-estados.csv`

Locadoras de máquinas e equipamentos com CNPJ ativo por estado, por 100 mil habitantes (IBGE 2025) e contratos públicos de locação de máquinas no PNCP (jan/2025 - nov/2026). 28 linhas: 27 UFs e o total Brasil.

| Colunas | |
|---|---|
| Estado; UF; Região | unidade da federação (última linha = Brasil) |
| Locadoras (CNPJ ativo) | estabelecimentos com CNAE principal 7732-2/01, 7732-2/02 ou 7739-0/99 e situação ativa em 29/11/2026 |
| Participação % | participação no total |
| Habitantes 2025 (IBGE) | estimativa da população, tabela 6579 |
| Locadoras por 100 mil hab. | densidade |
| Contratos públicos de locação jan/2025-nov/2026 (PNCP) | contratos de locação de máquinas publicados no PNCP, pela UF do órgão |
| fonte; licenca; atualizado | repetidos em cada linha |

### `data/precos-publicos-locacao-maquinas-pncp.csv`

Quanto o poder público paga (ou orça) pela locação de geradores, plataformas elevatórias e máquinas de construção, por diária, hora, semana ou mês: percentil 25, mediana e percentil 75 em reais, de 226 itens do PNCP (jul/2024 - nov/2026).

| Colunas | |
|---|---|
| categoria; tipo_ou_potencia; unidade | máquina, potência ou tipo, unidade de cobrança (diária, hora, mês…) |
| abrangencia | Brasil ou estado (linha nacional exige itens de pelo menos 2 estados) |
| itens; compras; estados | número de itens, compras e estados (mínimo 8 itens por linha) |
| itens_com_valor_homologado | itens com valor pago; os outros usam o valor estimado pelo órgão |
| p25_brl; mediana_brl; p75_brl | quartis do preço unitário em reais |
| periodo; natureza; fonte; licenza | repetidos em cada linha |

Formato: CSV com separador «;», UTF-8 com BOM, vírgula decimal; valores em reais sem centavos.

## Método

- Diretório Locadoras de Máquinas sobre o cadastro aberto da Receita Federal: 10.173 estabelecimentos com CNAE principal 7732-2/01, 7732-2/02 ou 7739-0/99, situação ativa conferida em 29/11/2026.
- População: IBGE, estimativas 2025 (SIDRA, tabela 6579).
- Contratos públicos: 2.189 contratos de locação de máquinas publicados no PNCP de jan/2025 a nov/2026.
- Preços: 226 itens de compras do PNCP com unidade explícita (diária, hora, semana, mês), jul/2024 a nov/2026; valor homologado quando existe, senão o estimado; duplicatas e valores fora de 1/4-4× a mediana descartados; mínimo 8 itens por linha.

## Limites

- O diretório não é um censo: não inclui empresas com outro CNAE principal nem empresários individuais (EI/MEI).
- Os preços são do setor público, não preços de balcão; não corrigidos pela inflação.
- Em 103 dos 226 itens de preço o PNCP não traz o valor homologado e usamos o estimado.
- Os números da Sobratema e da ANALOC/KPMG citados no estudo NÃO estão nestes arquivos.

## Fontes

- Receita Federal, dados abertos do CNPJ — https://www.gov.br/receitafederal/pt-br/assuntos/orientacao-tributaria/cadastros/consultas/dados-publicos-cnpj
- IBGE, SIDRA tabela 6579 — https://sidra.ibge.gov.br/tabela/6579
- PNCP, Portal Nacional de Contratações Públicas — https://pncp.gov.br

## Como citar

```
NanoIris (2026). Observatório da locação de máquinas no Brasil 2026 — dados agregados (versão 2026.12) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24979988. Estudo: https://locadorasdemaquinas.com.br/observatorio
```

O relatório completo (38 páginas, PDF), com todos os capítulos, rankings e dados em Excel, é gratuito em https://locadorasdemaquinas.com.br/observatorio.

Próxima atualização: edição 2027. Dúvidas e dados sob medida: intelligence@nanoiris.com

## English

Aggregated tables from the 2026 Observatory of machinery and equipment rental in Brazil by NanoIris: 10,173 rental establishments with an active CNPJ by state, per 100,000 inhabitants (IBGE 2025), public rental contracts from PNCP, and the price ranges (quartiles, BRL) paid or budgeted by Brazilian public bodies to rent generators, aerial platforms and construction machines (PNCP, Jul 2024 - Nov 2026). No company or personal names. Data in Portuguese; licence CC BY 4.0.

Canonical page: https://locadorasdemaquinas.com.br/observatorio · DOI: https://doi.org/10.5281/zenodo.24979988 · Cite as: NanoIris (2026), Observatory of machinery and equipment rental in Brazil 2026 — aggregated data, Zenodo, https://doi.org/10.5281/zenodo.24979988
