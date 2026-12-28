# Grupo Petrópolis — Data Warehouse & Business Intelligence

> **Status:** Estudo de caso implementado no portfólio (`scripts/app.js` e prancha `003` em `index.html`). Artigo consolidado em [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md).
> **Origem:** Projeto acadêmico extensionista desenvolvido em equipe na PUC Minas (Curso de Tecnologia em Banco de Dados, Eixo 3, 2025/1), em parceria com o Grupo Petrópolis.

---

## Metadados do Projeto

| Campo | Valor |
| :--- | :--- |
| **ID no portfólio** | `eixo3-bi` |
| **Título** | Grupo Petrópolis — Data Warehouse & Business Intelligence |
| **Período** | `2025/1` (Eixo 3: Projeto de Business Intelligence, PUC Minas) |
| **Área** | `BI & Dashboards` |
| **Stack** | `Power BI, DAX, Power Query, SQL Server, Python, Pandas, Modelagem Dimensional` |
| **Status** | Concluído (entregue em 2025/1) |
| **Tipo de dados** | Bases consolidadas Discover (Nielsen) e Monitor (período de jan/22 a fev/25) |
| **Orientação** | Profa. Viviane Cristina Dias (disciplina extensionista) |

---

## Arquivos-Fonte Originais (somente referência, sem cópia binária)

Nenhum arquivo binário (`.docx`, `.pptx`, `.pbix`) foi copiado para esta pasta. Todos permanecem nos caminhos originais abaixo dentro de `downloads/2025-1/233247_eixo_3_projeto_desenvolvimento_de_projeto_de_business_intelligence_bi_turma_01_2/`:

| Etapa | Artefato | Caminho relativo | Tamanho | Papel no projeto |
| :---: | :--- | :--- | :---: | :--- |
| **3** | Arquitetura atualizada | `1078162_entrega_da_tarefa_da_etapa_3/t1_13764290_ArquiteturaBI.atualizado.png` | 301.571 B | Diagrama em 3 camadas copiado para `assets/petropolis-arquitetura.png` |
| **3** | Arquitetura inicial | `1078162_entrega_da_tarefa_da_etapa_3/t2_13764800_ArquiteturaBI.jpeg` | 97.870 B | Versão anterior do desenho de arquitetura |
| **3** | Documento (versão t1) | `1078162_entrega_da_tarefa_da_etapa_3/t1_13764289_Grupo Petrópolis - Análise Estratégica de Vendas-2.docx` | 270.856 B | Definição inicial de escopo e análise estratégica |
| **3** | Documento (versão t2) | `1078162_entrega_da_tarefa_da_etapa_3/t2_13764799_Grupo Petrópolis - Estratégias de Maximização.docx` | 271.605 B | Evolução do documento executivo |
| **4** | Documento Etapa 4 | `1078165_entrega_da_tarefa_da_etapa_4/t1_13878709_Grupo Petrópolis - Estratégias de Maximização-1.docx` | 276.524 B | Modelagem inicial do Data Mart e metadados |
| **5** | Documento Etapa 5 | `1078152_entrega_da_tarefa_da_etapa_5/t1_14154584_Grupo Petrópolis - Estratégias de Maximização-2.docx` | 213.087 B | Integração Discover e Monitor e adição de `DIM_AREA` |
| **6** | Documento Executivo Final | `1078154_entrega_da_tarefa_da_etapa_6/t1_14319500_Grupo Petrópolis - Estratégias de Maximização (1).docx` | 243.260 B | Documento consolidado com arquitetura, integração e plano de trabalho |
| **6** | Relatório Power BI Final | `1078154_entrega_da_tarefa_da_etapa_6/t1_14319501_GrupoPetropolis_BI.pbix` | 3.001.853 B | Modelo constelação (9 tabelas), DAX, Power Query M e 4 páginas |
| **7** | Apresentação Final | `1078157_entrega_da_tarefa_da_etapa_7/t1_14399608_BI Fabricante de Bebidas GP.pptx` | 2.153.215 B | Deck de 14 slides com contexto, arquitetura, modelo e telas |
| **7** | Template de Extensão | `1078157_entrega_da_tarefa_da_etapa_7/t1_14399609_TemplateProjetoExtensão.docx` | 51.534 B | Modelo estrutural exigido pela disciplina extensionista |

---

## Imagens Publicadas em `assets/`

| Arquivo | Origem | Uso no estudo de caso |
| :--- | :--- | :--- |
| `assets/petropolis-arquitetura.png` | `t1_13764290_ArquiteturaBI.atualizado.png` (Etapa 3) | Seção `2)` (coluna esquerda) |
| `assets/petropolis-modelo-dimensional.png` | Diagrama do modelo constelação (Slide 8 / Etapa 6) | Seção `2)` (largura total) |
| `assets/petropolis-dashboard-vendas.png` | Página `Vendas` do Power BI (Slide 11) | Seção `1)` (visão geral em largura total) e prancha `003` da home |
| `assets/petropolis-dashboard-investimentos.png` | Página `Investimento` do Power BI (Slide 12) | Seção `3)` (largura total) |
| `assets/petropolis-dashboard-marcas.png` | Página `Desempenho de Marca` do Power BI (Slide 13) | Seção `4)` (largura total) |

---

## Resumo da Entrega

O projeto integra duas bases do setor cervejeiro, **Discover (Nielsen)** com vendas e participação de mercado e **Monitor** com investimentos publicitários, em um Data Warehouse em esquema constelação no SQL Server (`dbProjetoBI`). A solução foi entregue com ETL apoiado em Python/Pandas e Power Query M, quatro medidas DAX e três colunas calculadas adicionais de período e região, culminando em um relatório Power BI com página inicial (`Home`) e três páginas analíticas (`Vendas`, `Investimento` e `Desempenho de Marca`).

---

## Documentos desta Pasta

1. [`01-documentacao-e-slides.md`](./01-documentacao-e-slides.md): resumo fiel do documento executivo da Etapa 6 (`.docx`) e mapeamento dos 14 slides da apresentação da Etapa 7 (`.pptx`).
2. [`02-modelo-dimensional-e-arquitetura.md`](./02-modelo-dimensional-e-arquitetura.md): arquitetura de BI em 3 camadas, esquema constelação com 9 tabelas, contagem de linhas e 11 relacionamentos `M:1`.
3. [`03-estrutura-pbix-dax-m.md`](./03-estrutura-pbix-dax-m.md): metadados do `.pbix`, expressões literais DAX, scripts Power Query M e inventário das 4 páginas e seus visuais.
4. [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md): versão consolidada do artigo publicado no site.
