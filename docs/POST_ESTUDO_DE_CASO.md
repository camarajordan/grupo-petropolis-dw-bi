# Grupo Petrópolis — Data Warehouse & Business Intelligence

> **Versão consolidada** (espelha o artigo publicado no `camarajordan.dev`, fiel à entrega de 2025/1).
> **Contexto:** Projeto acadêmico extensionista desenvolvido em equipe na PUC Minas (Tecnologia em Banco de Dados, Eixo 3, 2025/1).

---

## 1) Por que cruzar vendas da Nielsen com investimentos em mídia?

No terceiro eixo de Tecnologia em Banco de Dados na PUC Minas (2025/1), nossa equipe atuou em uma disciplina extensionista voltada ao Grupo Petrópolis, com foco nas equipes de inteligência de mercado, vendas, marketing e trade (especialmente na operação de Boituva, SP). A pergunta prática era direta: como reunir vendas, participação de mercado e investimentos publicitários em um só lugar para acompanhar o retorno das ações no setor cervejeiro?

O painel entregue trabalha sobre bases consolidadas do Discover (Nielsen), atualizadas até fevereiro de 2025, e do Monitor, atualizadas até janeiro de 2025, concentrando os comparativos principais em quatro fabricantes de referência (Ambev, Grupo Petrópolis, Heineken e Cervejaria Cidade Imperial). O escopo não inclui integração em tempo real via API nem custos internos de fábrica ou ERP.

> **Imagem (largura total):** `assets/petropolis-dashboard-vendas.png` (Página de Vendas e Participação de Mercado entregue no Power BI)

---

## 2) Da arquitetura de ETL ao esquema constelação

*(Layout 2 colunas: texto e arquitetura à esquerda, código Power Query M real à direita, seguido do modelo dimensional em largura total.)*

Desenhamos a arquitetura em três camadas: coleta das bases Discover e Monitor (por exportação Excel/CSV ou automação Python), transformação em ETL com Pandas e tabelas auxiliares de DePara para padronizar nomes e o formato Mês-Ano antes da carga no SQL Server (`dbProjetoBI`), e camada analítica no Power BI com ajustes finais no Power Query.

Durante a construção, o modelo evoluiu de uma proposta inicial de estrela única (`FATO_ROI`) para um esquema constelação com duas tabelas fato (`FATO_NIELSEN` com 154.737 linhas e `FATO_MONITOR` com 44.231 linhas). Separar os dois fatos evita misturar granularidades diferentes (vendas por canal versus investimentos por meio e veículo), mantendo quatro dimensões conformadas em comum (`DIM_AREA`, `DIM_FABRICANTE`, `DIM_PERIODO` e `DIM_PRODUTO`).

> **Diagrama (coluna esquerda):** `assets/petropolis-arquitetura.png` (Arquitetura de BI em três camadas, Etapa 3)

Na Etapa 5 também incluímos a dimensão `DIM_AREA` para separar adequadamente o estado (`UF`) do recorte regional da Nielsen (`Area`).

```powerquery
// Power Query M (DIM_PERIODO e DIM_PRODUTO em dbProjetoBI)
let
    Fonte = Sql.Database("localhost\SQLEXPRESS", "dbProjetoBI"),
    dbo_DIM_PERIODO = Fonte{[Schema="dbo",Item="DIM_PERIODO"]}[Data],
    #"Texto em Maiúscula" = Table.TransformColumns(dbo_DIM_PERIODO,{{"Mes", Text.Upper, type text}}),
    #"Texto em Minúscula" = Table.TransformColumns(#"Texto em Maiúscula",{{"Mes", Text.Lower, type text}}),
    #"Colunas Removidas" = Table.RemoveColumns(#"Texto em Minúscula",{"AnoMovel"})
in
    #"Colunas Removidas"
```

> **Diagrama (largura total):** `assets/petropolis-modelo-dimensional.png` (Modelo constelação com as 9 tabelas e 11 relacionamentos ativos)

---

## 3) Vendas, participação de mercado e distribuição de investimentos

Organizamos o relatório Power BI em quatro páginas (`Home`, `Vendas`, `Investimento` e `Desempenho de Marca`), ligadas por uma barra superior de ícones. As duas primeiras páginas analíticas compartilham os filtros de `UF`, `Família` e `Segmento` para guiar a leitura do resultado comercial até a alocação de mídia:

- **Página de Vendas:** reúne totais em valor e volume (litros), equilíbrio entre share de valor e share de volume, ranking dos quatro fabricantes, volume por canal e evolução anual.
- **Página de Investimentos:** destaca o total investido e o ranking entre Heineken, Ambev, Grupo Petrópolis e Cervejaria Cidade Imperial.
- **Recorte geográfico e de mídia:** apresenta o mapa regional, a curva anual de investimentos e o ranking dos onze meios cadastrados (liderados por TV Aberta, Display Desktop, TV por Assinatura, Rádio e OOH).

> **Imagem (largura total):** `assets/petropolis-dashboard-investimentos.png` (Página de Desempenho de Investimentos no Power BI)

---

## 4) Desempenho de marca e medidas DAX no Power BI

*(Layout 2 colunas: texto e dicas de leitura à esquerda, medidas DAX reais à direita, seguido do painel de Desempenho de Marca em largura total.)*

A terceira página (`Desempenho de Marca`) cruza as duas tabelas fato no nível de família de produto. Além dos filtros de UF, família e segmento, ela inclui seletores próprios de `Fabricante` e `Período` (`jan/24` a `jan/25`) para comparar a variação recente de participação e o investimento por marca.

- **Comparativo Dez/24 e Jan/25:** dois rankings lado a lado mostram as Top 10 famílias pela medida `shareMarca`, calculada sobre o volume em litros.
- **Evolução e retorno:** colunas empilhadas acompanham o investimento mensal por família, enquanto o gráfico combinado coloca vendas em valor (`VendasValor`) junto ao investimento (`ValorInvestido`).
- **Meio e veículo:** o treemap final destaca os Top 20 veículos dentro de cada meio de comunicação.

```dax
shareMarca =
DIVIDE(
    SUM(FATO_NIELSEN[VendasLT]),
    CALCULATE(SUM(FATO_NIELSEN[VendasLT]), ALL(DIM_PRODUTO[Familia]))
)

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

> **Imagem (largura total):** `assets/petropolis-dashboard-marcas.png` (Página de Análise de Desempenho de Marca no Power BI)

---

## 5) Próximos passos

A entrega original de 2025/1 está preservada aqui para documentar como o projeto foi construído. Na documentação executiva e na apresentação final, a equipe registrou os próximos passos naturais de evolução:

- Automatizar a coleta recorrente da plataforma Discover (Nielsen) e da base Monitor em Python, reduzindo etapas manuais de exportação em Excel.
- Publicar o modelo no Power BI Service com controle de acesso por papéis (RLS) para as equipes de marketing, marcas e trade.
- Ampliar os indicadores temporais com médias móveis e acompanhamento contínuo de ROI por campanha e região.

> **Embed Power BI (espaço reservado):** reservado para futuro embed sob demanda via *Publish to web* (Microsoft 365 E5 Developer). Enquanto isso, o arquivo original `GrupoPetropolis_BI.pbix` permanece disponível nos downloads da página.
