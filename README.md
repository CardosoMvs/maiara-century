# CENTURY 30 m — estados e Neossolo Litólico

Página de análise das saídas mensais do modelo **CENTURY** em resolução de **30 m**
para Alagoas, Pernambuco e Sergipe, no estado completo e nos recortes de
**Neossolo Litólico**.

- Período: **jan/1960 a dez/2024** (65 anos, mensal)
- Variáveis: **10** (pools de carbono + respiração)
- Recortes: **6** (3 estados × 2 classes de recorte) + **3 séries pareadas**
  (rodada do estado restrita à área do Neossolo) + **3 séries compostas**
  (estado com a rodada do Neossolo sobreposta na pegada do Neossolo)
- Cenas processadas: **46.800** GeoTIFFs (+ **23.400** cenas pareadas e
  **23.400** cenas compostas)

A página é estática e foi feita para o GitHub Pages. Os rasters originais
(≈ 184 GB) não entram no repositório; aqui ficam apenas os agregados e a análise.

A página funciona como um dashboard: filtros numa **barra lateral** (gaveta no
celular), **um gráfico por variável marcada** e, em cada gráfico, a opção de
**combinar outras variáveis** por checkboxes no topo (normalizadas pela média
quando há mais de uma). Nos modos de comparação, a combinação fica disponível
com um estado selecionado: a cor indica a variável e o tracejado, a rodada. Os filtros são **variáveis** (siglas), **estados**,
**comparação** (Só Estado, Comparar Neossolo ou Comparar Estado), **ano**,
**janela de meses** e **visão** (mensal, anual, distribuição, calor, mapas,
**comparar mapas** — matriz variáveis × anos — ou **sensibilidade**).
Há ainda **somsc em t/ha** (1 t/ha = 100 g/m²), faixa **p5–p95 estimada** na
distribuição, **download PNG/CSV** por gráfico, **dicionário de variáveis** e
**downloads completos** (estatísticas por cena e mapas em zip). Os CSVs por
recorte trazem também a coluna `somsc_t_ha`. A visão **Sensibilidade** resume
Δ, IC95% e p (★ p&lt;0,05) entre as rodadas e os totais de carbono em toneladas;
os filtros ficam na URL e o botão **Imprimir / PDF** gera o relatório da seleção.
As variáveis **nunca são misturadas no mesmo gráfico**: cada uma ganha seu próprio
cartão. As séries de estados são sobrepostas com cor por estado e tracejado para
Neossolo. A seleção fica salva no navegador (localStorage).

## Estrutura

```
index.html                 página de análise (ECharts local)
vendor/echarts.min.js      biblioteca de gráficos (Apache ECharts 5.5.1)
data/meta.json             metadados, séries anuais, climatologia e resumo
data/mensal/<variavel>.json séries mensais completas (780 pontos por variável e recorte)
data/csv/<recorte>.csv     série mensal em CSV (10 variáveis por linha)
data/resumo.csv            resumo estatístico (120 combinações)
data/series_anuais.csv     médias anuais (120 séries)
data/maps/<variavel>/<ano>/<recorte>.png  mapas anuais (1960, 1970, 1980, 1990,
                          2000, 2010, 2020 e 2024)
data/maps/<variavel>/<ano>/diff_neos_<uf>.png  diferença Neossolo − Estado
data/maps/meta_years.json anos e escalas de cor fixas por variável
data/maps/meta_diff.json  escala divergente fixa por variável
data/downloads/stats_30m.csv        estatísticas por cena (46.800)
data/downloads/stats_paired.csv     comparação pareada (23.400)
data/downloads/stats_composite.csv  cenário composto (23.400)
data/downloads/maps/<variavel>.zip  mapas por variável (8 anos + Δ)
```

## Metodologia

Para cada cena (variável × mês), os pixels válidos (não-NaN) foram amostrados de
forma sistemática: **24 bandas horizontais**, **5% das linhas** de cada banda e
passo de 2 colunas (≈ 2,5% dos pixels). A amostragem foi validada contra leituras
integrais, com erro típico abaixo de 1% na média. Sobre a amostra calculam-se
média, desvio, mínimo, máximo e percentis p10/p50/p90.

- **Comparação Neossolo (params.):** três leituras da área de Neossolo —
  (1) **Estado**: rodada do estado inteiro; (2) **Neossolo (params. estado)**: a
  mesma rodada do estado, lida apenas nos pixels do Neossolo; (3) **Neossolo
  (params. próprios)**: rodada separada, com parâmetros próprios. No modo
  Comparação Neossolo (params.), as leituras (2) e (3) são comparadas nos mesmos pixels: sólido = parâmetros do
  estado, tracejado = parâmetros próprios; a diferença isola o efeito dos
  parâmetros do modelo.
- **Cenário composto (Comparação Estado):** o raster do estado recebe, em
  memória, a rodada do Neossolo somente nos pixels da pegada do Neossolo; fora
  dela permanece a rodada do estado. A série “Estado + Neossolo (params.)” é a
  estatística do estado inteiro nesse cenário, comparável à rodada do estado.
  Nenhum raster original é alterado.
- **Série anual:** média dos meses da janela em cada ano. Para `resp.1.`, que é
  acumulada dentro do ano (reinicia em janeiro), o valor anual é o acumulado no
  último mês da janela (dezembro para a janela completa).
- **Mapas anuais:** 1960, 1970, 1980, 1990, 2000, 2010, 2020 e 2024, com média de
  jan–dez (dezembro para `resp.1.`). Cada variável tem uma **escala de cor fixa
  entre todos os anos** (p2–p98 globais) e uma **rampa de cor própria**, o que
  permite comparar anos dentro da variável. Os mapas mostram o formato inteiro do
  estado (continente em PE; Fernando de Noronha fica fora) com o contorno da
  malha municipal do IBGE 2025 (`BR_Municipios_2025`), dissolvida por UF, e
  posicionam a cena dentro dele. A cena cobre 52% da área de AL, 91% de PE e 90%
  de SE; branco dentro do contorno = área do estado sem dado.
  Em **Tipo de mapa** há também o mapa de **diferença Neossolo − Estado** na
  mesma pegada (escala divergente fixa por variável) e o de **mudança temporal**
  (1960→2024 ou década a década).
- **Climatologia mensal:** média de cada mês ao longo de 1960–2024.
- **Tendência:** mínimos quadrados sobre as séries anuais; percentual por década
  relativo à média do período.
- **Δ 1960s→2020s:** média de 2015–2024 menos média de 1960–1969.
- **Área:** pixels válidos × 900 m² (30 × 30 m).

### Unidades e leitura

Os valores estão em **g C m⁻²**. As variáveis são pools de carbono; `resp.1.` é a
respiração anual de CO₂ da decomposição (não marcado), com o raster mensal
acumulando dentro do ano (dezembro = total anual). Não some variáveis diferentes
sem ponderação.

O recorte de Neossolo Litólico é um subconjunto de células do estado, não uma
área equivalente: comparações “Estado × Neossolo” descrevem médias por pixel,
não o efeito isolado do solo. Médias regionais não representam cada talhão.

## Pré-visualizar

A página usa `fetch` para carregar os dados, então precisa de um servidor HTTP
(o GitHub Pages já faz isso):

```bash
python -m http.server 8000
# abra http://localhost:8000
```

## Publicação

O repositório está preparado para o GitHub Pages na branch `main`, servindo a
raiz do projeto (`index.html` na raiz). Basta ativar *Settings → Pages →
Deploy from a branch → main / (root)*.
