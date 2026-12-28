# 03 — Estrutura do `.pbix`, Medidas DAX e Power Query M

**Fonte:** `downloads/2025-1/233247_eixo_3_projeto_desenvolvimento_de_projeto_de_business_intelligence_bi_turma_01_2/1078154_entrega_da_tarefa_da_etapa_6/t1_14319501_GrupoPetropolis_BI.pbix`  
**Inspeção:** extração direta dos metadados ZIP/JSON (`Metadata`, `Settings`, `Connections`, `DiagramLayout`, `Report/Layout`) e do modelo tabular (`DataModel`, ~2,9 MB) via `pbixray`.

---

## 1. Metadados do Arquivo

| Propriedade | Valor |
| :--- | :--- |
| **Tamanho do arquivo** | 3.001.853 bytes (~2,86 MB) |
| **Tamanho do `DataModel`** | 2.904.831 bytes (formato XPress9, modo Import) |
| **Origem / Release** | `CreatedFrom: Cloud` (`2025.06`) |
| **Tema base** | `CY24SU10.json` |
| **Fonte de dados no Power Query** | `Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI")` |
| **Tabelas no modelo** | 9 tabelas (`FATO_NIELSEN`, `FATO_MONITOR` e 7 dimensões) |
| **Páginas no relatório** | 4 páginas (`1280 x 720` px): `Home`, `Vendas`, `Investimento` e `Desempenho de Marca` |
| **Tabelas calculadas DAX** | Nenhuma |

---

## 2. Medidas DAX Literais (4 medidas)

### `DIM_PERIODO[DataAtualizacaoNielsen]`
```dax
DataAtualizacaoNielsen =
VAR PeriodosNielsen =
    CALCULATETABLE(
        VALUES(DIM_PERIODO[ChavePeriodo]),
        FATO_NIELSEN
    )
VAR ChaveMax = MAXX(PeriodosNielsen, DIM_PERIODO[ChavePeriodo])
VAR AnoMax = INT(ChaveMax / 100)
VAR MesMax = ChaveMax - (AnoMax * 100)
RETURN
"Números Nielsen atualizados até: " & FORMAT(DATE(AnoMax, MesMax, 1), "mmm-yy")
```

### `DIM_PERIODO[DataAtualizacaoMonitor]`
```dax
DataAtualizacaoMonitor =
VAR PeriodosMonitor =
    CALCULATETABLE(
        VALUES(DIM_PERIODO[ChavePeriodo]),
        FATO_MONITOR
    )
VAR ChaveMax = MAXX(PeriodosMonitor, DIM_PERIODO[ChavePeriodo])
VAR AnoMax = INT(ChaveMax / 100)
VAR MesMax = ChaveMax - (AnoMax * 100)
RETURN
"Números Monitor atualizados até: " & FORMAT(DATE(AnoMax, MesMax, 1), "mmm-yy")
```

### `DIM_PRODUTO[shareMarca]`
```dax
shareMarca =
DIVIDE(
    SUM(FATO_NIELSEN[VendasLT]),
    CALCULATE(SUM(FATO_NIELSEN[VendasLT]), ALL(DIM_PRODUTO[Familia]))
)
```

### `DIM_PRODUTO[shareMarca_Valor]`
```dax
shareMarca_Valor =
DIVIDE(
    SUM(FATO_NIELSEN[VendasValor]),
    CALCULATE(SUM(FATO_NIELSEN[VendasValor]), ALL(DIM_PRODUTO[Familia]))
)
```

---

## 3. Colunas Calculadas DAX Literais (4 colunas)

```dax
-- DIM_PERIODO[MesNumero]
SWITCH(
    DIM_PERIODO[Mes],
    "jan", 1,
    "fev", 2,
    "mar", 3,
    "abr", 4,
    "mai", 5,
    "jun", 6,
    "jul", 7,
    "ago", 8,
    "set", 9,
    "out", 10,
    "nov", 11,
    "dez", 12,
    BLANK()
)

-- DIM_PERIODO[ChavePeriodo]
[Ano] * 100 + [MesNumero]

-- DIM_PERIODO[MesAno]
DIM_PERIODO[Mes] & "/" & RIGHT(DIM_PERIODO[Ano], 2)

-- DIM_AREA[Regiao]
DIM_AREA[UF] & " - Brasil"
```

---

## 4. Scripts Power Query M (9 tabelas)

Todas as tabelas conectam ao banco `dbProjetoBI` em `localhost\SQLEXPRESS`:

### `FATO_NIELSEN`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_FATO_NIELSEN = Fonte{[Schema="dbo",Item="FATO_NIELSEN"]}[Data]
in
    dbo_FATO_NIELSEN
```

### `FATO_MONITOR`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_FATO_MONITOR = Fonte{[Schema="dbo",Item="FATO_MONITOR"]}[Data]
in
    dbo_FATO_MONITOR
```

### `DIM_PERIODO`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_PERIODO = Fonte{[Schema="dbo",Item="DIM_PERIODO"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_PERIODO,{{"Mes", Text.Upper, type text}}),
    #"Texto em Minúscula" = Table.TransformColumns(#"Texto em Maiúscula",{{"Mes", Text.Lower, type text}}),
    #"Colunas Removidas" = Table.RemoveColumns(#"Texto em Minúscula",{"AnoMovel"})
in
    #"Colunas Removidas"
```

### `DIM_PRODUTO`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_PRODUTO = Fonte{[Schema="dbo",Item="DIM_PRODUTO"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_PRODUTO,{{"Familia", Text.Upper, type text}, {"Marca", Text.Upper, type text}, {"SegmentoFamilia", Text.Upper, type text}})
in
    #"Texto em Maiúscula"
```

### `DIM_FABRICANTE`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_FABRICANTE = Fonte{[Schema="dbo",Item="DIM_FABRICANTE"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_FABRICANTE,{{"Fabricante", Text.Upper, type text}})
in
    #"Texto em Maiúscula"
```

### `DIM_AREA`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_AREA = Fonte{[Schema="dbo",Item="DIM_AREA"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_AREA,{{"UF", Text.Upper, type text}, {"Area", Text.Upper, type text}})
in
    #"Texto em Maiúscula"
```

### `DIM_CANAL`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_CANAL = Fonte{[Schema="dbo",Item="DIM_CANAL"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_CANAL,{{"Canal", Text.Upper, type text}})
in
    #"Texto em Maiúscula"
```

### `DIM_CATEGORIA`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_CATEGORIA = Fonte{[Schema="dbo",Item="DIM_CATEGORIA"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_CATEGORIA,{{"Categoria", Text.Upper, type text}})
in
    #"Texto em Maiúscula"
```

### `DIM_INVESTIMENTO`
```powerquery
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_INVESTIMENTO = Fonte{[Schema="dbo",Item="DIM_INVESTIMENTO"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_INVESTIMENTO,{{"Meio", Text.Upper, type text}, {"Veiculo", Text.Upper, type text}})
in
    #"Texto em Maiúscula"
```

---

## 5. Inventário das 4 Páginas do Relatório (`1280 x 720` px)

Todas as páginas analíticas compartilham uma barra superior de navegação com quatro ícones (`PageNavigation`) ligando `Home`, `Vendas`, `Investimento` e `Desempenho de Marca`.

### Página `Home`
- Tela de abertura (*DASHBOARD CORPORATIVO Grupo Petrópolis*) com três botões de imagem levando diretamente para `Vendas`, `Investimento` e `Desempenho de Marca`.

### Página `Vendas` (`ANÁLISE DE VENDAS E PARTICIPAÇÃO DE MERCADO`)
- **Filtros (slicers):** `DIM_AREA.UF`, `DIM_PRODUTO.Familia`, `DIM_PRODUTO.SegmentoFamilia`.
- **Atualização:** cartão com medida `DIM_PERIODO.DataAtualizacaoNielsen` (*Números Nielsen atualizados até: fev-25*).
- **Visuais:**
  - `card`: `Vendas Total` (`Sum(FATO_NIELSEN.VendasValor)`).
  - `card`: `Vendas LT Total` (`Sum(FATO_NIELSEN.VendasLT)`).
  - `donutChart`: `SHARE VALOR E SHARE VOLUME` (`Sum(FATO_NIELSEN.ShareValor)` e `Sum(FATO_NIELSEN.ShareVolume)`).
  - `clusteredBarChart`: `VENDAS POR FABRICANTE` (`DIM_FABRICANTE.Fabricante` filtrado em `AMBEV`, `HEINEKEN`, `PETROPOLIS` e `CERVEJARIA CIDADE IMPERIAL`, `Sum(FATO_NIELSEN.VendasValor)`).
  - `ribbonChart`: `VENDAS LT POR CANAL` (`DIM_CANAL.Canal`, `Sum(FATO_NIELSEN.VendasLT)`).
  - `lineChart`: `VENDAS LT ANUAL` (`DIM_PERIODO.Ano`, `Sum(FATO_NIELSEN.VendasLT)`).

### Página `Investimento` (`DESEMPENHO DE INVESTIMENTOS`)
- **Filtros (slicers):** `DIM_AREA.UF`, `DIM_PRODUTO.Familia`, `DIM_PRODUTO.SegmentoFamilia`.
- **Atualização:** cartão com medida `DIM_PERIODO.DataAtualizacaoMonitor` (*Números Monitor atualizados até: jan-25*).
- **Visuais:**
  - `card`: `Investimento Total` (`Sum(FATO_MONITOR.ValorInvestido)`).
  - `clusteredBarChart`: `INVESTIMENTO POR FABRICANTE` (filtrado nos mesmos 4 fabricantes, `Sum(FATO_MONITOR.ValorInvestido)`).
  - `map`: `REGIÕES DE INVESTIMENTO` (projeção registrada no layout como `DIM_AREA.RegiaoAjustada`, correspondendo à coluna calculada de região no formato `"UF - Brasil"`).
  - `lineChart`: `VALOR ANUAL INVESTIDO` (`DIM_PERIODO.Ano`, `Sum(FATO_MONITOR.ValorInvestido)`).
  - `lineStackedColumnComboChart`: `VALOR INVESTIDO POR MEIO` (`DIM_INVESTIMENTO.Meio`, `Sum(FATO_MONITOR.ValorInvestido)`).

### Página `Desempenho de Marca` (`ANÁLISE DE DESEMPENHO DE MARCA`)
- **Filtros (slicers):** `DIM_AREA.UF`, `DIM_PRODUTO.Familia`, `DIM_PRODUTO.SegmentoFamilia` (`ESPECIAIS`, `LOW`, `MAINSTREAM`, `PREMIUM`), `DIM_FABRICANTE.Fabricante` (4 fabricantes) e `DIM_PERIODO.MesAno` (`jan/24` a `jan/25`).
- **Visuais:**
  - `barChart`: `Share por Familia | Dez/24` (Top 10 famílias por `shareMarca`, filtro `MesAno = dez/24`).
  - `barChart`: `Share por Familia | Jan/25` (Top 10 famílias por `shareMarca`, filtro `MesAno = jan/25`).
  - `lineStackedColumnComboChart`: `Valor Investido por Família` (Top 10 famílias por `shareMarca`, série `DIM_PERIODO.MesAno` de `jan/24` a `fev/25`, `Sum(FATO_MONITOR.ValorInvestido)`).
  - `lineStackedColumnComboChart`: `Retorno vendas valor x Investimento` (Top 10 famílias, colunas `Sum(FATO_NIELSEN.VendasValor)` e linha `Sum(FATO_MONITOR.ValorInvestido)`).
  - `treemap`: `Valor Investido por Meio/Veículo` (Top 20 veículos por `Sum(FATO_MONITOR.ValorInvestido)`, hierarquia `Meio` e `Veiculo`).
