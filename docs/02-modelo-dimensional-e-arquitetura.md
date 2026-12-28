# 02 — Arquitetura de BI e Modelo Dimensional (Esquema Constelação)

**Fontes:**
- `assets/petropolis-arquitetura.png` (cópia de `t1_13764290_ArquiteturaBI.atualizado.png`, Etapa 3)
- `assets/petropolis-modelo-dimensional.png` (Slide 8 / Etapa 6)
- Extração direta do modelo tabular de `t1_14319501_GrupoPetropolis_BI.pbix` (Etapa 6)

---

## 1. Arquitetura em Três Camadas

O desenho entregue na Etapa 3 organiza a solução de ponta a ponta em três camadas:

1. **Coleta e Integração dos Dados**
   - Fontes externas e internas consolidadas a partir da plataforma Discover (Nielsen) e da base Monitor.
   - Extração prevista por exportação manual em CSV/Excel ou automação via Python (Web Scraping quando aplicável).
2. **Transformação em ETL e Armazenamento**
   - **Python (Pandas):** limpeza, padronização, mapeamento com tabelas `DePara` e preparação dos DataFrames.
   - **SQL Server (`dbProjetoBI`):** armazenamento centralizado do Data Mart modelado em tabelas fato e dimensão.
   - **Power Query (Power BI):** ajustes leves de padronização de texto (maiúsculas/minúsculas) e remoção de coluna não utilizada (`AnoMovel` em `DIM_PERIODO`).
3. **Visualização e Análise**
   - **Power BI:** consumo direto do modelo dimensional para publicação de dashboards interativos aos gestores e analistas.

Tecnologias listadas no diagrama: `SQL Server`, `NIQ Discover | Nielsen`, `Pandas`, `Excel`, `Python`, `Power BI` e `Power Query`.

---

## 2. Evolução para o Esquema Constelação

Na Etapa 4, o documento descrevia inicialmente um modelo estrela único centrado em `FATO_ROI`. Durante a integração real das bases na Etapa 5, a equipe separou os eventos em **duas tabelas fato** com granularidades diferentes, conectadas por **quatro dimensões conformadas** e **três dimensões específicas**, formando um **esquema constelação (Galaxy Schema)**.

- **Dimensões conformadas (compartilhadas entre os dois fatos):** `DIM_AREA`, `DIM_FABRICANTE`, `DIM_PERIODO` e `DIM_PRODUTO`.
- **Dimensão exclusiva de `FATO_NIELSEN`:** `DIM_CANAL`.
- **Dimensões exclusivas de `FATO_MONITOR`:** `DIM_CATEGORIA` e `DIM_INVESTIMENTO`.

A tabela `DIM_AREA` foi adicionada na Etapa 5 para separar adequadamente o recorte de estado (`UF`) do recorte de região/área Nielsen (`Area`).

---

## 3. Tabelas e Schema Real do `.pbix`

| Tabela | Papel | Linhas | Colunas | Campos e tipos |
| :--- | :---: | :---: | :---: | :--- |
| **`FATO_NIELSEN`** | Fato | 154.737 | 11 | `idArea` (Int64), `idCanal` (Int64), `idFabricante` (Int64), `idProduto` (Int64), `idPeriodo` (Int64), `VendasLT` (Float64), `VendasValor` (Float64), `DistribuicaoPonderada` (Float64), `DistribuicaoNumerica` (Float64), `ShareVolume` (Float64), `ShareValor` (Float64) |
| **`FATO_MONITOR`** | Fato | 44.231 | 7 | `idFabricante` (Int64), `idProduto` (Int64), `idPeriodo` (Int64), `idArea` (Int64), `idCategoria` (Int64), `ValorInvestido` (Float64), `idInvestimento` (Int64) |
| **`DIM_AREA`** | Dimensão conformada | 55 | 5 | `idArea` (Int64), `UF` (string), `Area` (string), `UF_Nome` (string), `Regiao` (string, calculada em DAX) |
| **`DIM_FABRICANTE`** | Dimensão conformada | 205 | 3 | `idFabricante` (Int64), `Fabricante` (string), `Anunciante` (string) |
| **`DIM_PERIODO`** | Dimensão conformada | 38 | 6 | `idPeriodo` (Int64), `Ano` (Int64), `Mes` (string), `MesNumero` (Int64, DAX), `ChavePeriodo` (Int64, DAX), `MesAno` (string, DAX) |
| **`DIM_PRODUTO`** | Dimensão conformada | 557 | 5 | `idProduto` (Int64), `Familia` (string), `Marca` (string), `SegmentoFamilia` (string), `Produto` (string) |
| **`DIM_CANAL`** | Dimensão Nielsen | 3 | 2 | `idCanal` (Int64), `Canal` (string) |
| **`DIM_CATEGORIA`** | Dimensão Monitor | 2 | 2 | `idCategoria` (Int64), `Categoria` (string) |
| **`DIM_INVESTIMENTO`** | Dimensão Monitor | 582 | 3 | `idInvestimento` (Int64), `Meio` (string), `Veiculo` (string) |

### Domínios Principais Observados nas Dimensões
- **`DIM_PERIODO`:** 38 meses contínuos, de `202201` (jan/22) a `202502` (fev/25), cobrindo os anos 2022, 2023, 2024 e início de 2025.
- **`DIM_AREA`:** 26 valores de `UF` (incluindo `BR` para total Brasil) e 10 valores de `Area` (`RJ`, `SP`, `T. BRASIL` e `ÁREA I` a `ÁREA VII`).
- **`DIM_CANAL`:** `C&C`, `ON+OFF PREMISE` e `ON+OFF PREMISE+C&C`.
- **`DIM_CATEGORIA`:** `CERVEJA` e `OTHERS`.
- **`DIM_FABRICANTE`:** 10 fabricantes (`AMBEV`, `ARBOR BRASIL`, `CERPA`, `CERVEJARIA CIDADE IMPERIAL`, `GRUPO IMPERIAL`, `HEINEKEN`, `HIJOS DE RIVERA`, `OTHERS`, `PETROPOLIS`, `T. CERVEJA`) e 190 anunciantes.
- **`DIM_INVESTIMENTO`:** 11 meios (`CINEMA`, `DISPLAY DESKTOP`, `JORNAL`, `OOH`, `RADIO`, `REVISTA`, `SEARCH`, `TV ABERTA`, `TV ASSINATURA`, `TV MERCHANDISING`, `VIDEO DESKTOP+DISPLAY MOBILE`) e 561 veículos.
- **`DIM_PRODUTO`:** 42 famílias, 448 marcas, 557 produtos e 6 segmentos (`ESPECIAIS`, `LOW`, `MAINSTREAM`, `OTHERS`, `PREMIUM`, `T. CERVEJA`).

---

## 4. Relacionamentos (11 ativos, todos `M:1`, filtro único)

| Tabela origem | Coluna origem | Tabela destino | Coluna destino | Cardinalidade | Filtro cruzado | Ativo | Chaves distintas na fato |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `FATO_NIELSEN` | `idFabricante` | `DIM_FABRICANTE` | `idFabricante` | `M:1` | `Single` | Sim | 10 |
| `FATO_NIELSEN` | `idArea` | `DIM_AREA` | `idArea` | `M:1` | `Single` | Sim | 32 |
| `FATO_NIELSEN` | `idCanal` | `DIM_CANAL` | `idCanal` | `M:1` | `Single` | Sim | 6 |
| `FATO_NIELSEN` | `idPeriodo` | `DIM_PERIODO` | `idPeriodo` | `M:1` | `Single` | Sim | 41 |
| `FATO_NIELSEN` | `idProduto` | `DIM_PRODUTO` | `idProduto` | `M:1` | `Single` | Sim | 166 |
| `FATO_MONITOR` | `idFabricante` | `DIM_FABRICANTE` | `idFabricante` | `M:1` | `Single` | Sim | 201 |
| `FATO_MONITOR` | `idArea` | `DIM_AREA` | `idArea` | `M:1` | `Single` | Sim | 29 |
| `FATO_MONITOR` | `idCategoria` | `DIM_CATEGORIA` | `idCategoria` | `M:1` | `Single` | Sim | 5 |
| `FATO_MONITOR` | `idInvestimento` | `DIM_INVESTIMENTO` | `idInvestimento` | `M:1` | `Single` | Sim | 585 |
| `FATO_MONITOR` | `idPeriodo` | `DIM_PERIODO` | `idPeriodo` | `M:1` | `Single` | Sim | 40 |
| `FATO_MONITOR` | `idProduto` | `DIM_PRODUTO` | `idProduto` | `M:1` | `Single` | Sim | 397 |
