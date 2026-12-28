# 01 — Documentação Executiva (Etapa 6) e Slides (Etapa 7)

**Fontes:**
- `downloads/2025-1/233247_eixo_3_projeto_desenvolvimento_de_projeto_de_business_intelligence_bi_turma_01_2/1078154_entrega_da_tarefa_da_etapa_6/t1_14319500_Grupo Petrópolis - Estratégias de Maximização (1).docx`
- `downloads/2025-1/233247_eixo_3_projeto_desenvolvimento_de_projeto_de_business_intelligence_bi_turma_01_2/1078157_entrega_da_tarefa_da_etapa_7/t1_14399608_BI Fabricante de Bebidas GP.pptx`

---

## 1. Resumo do Documento Executivo (`.docx`, Etapa 6)

### Identificação
- **Disciplina:** Projeto de Extensão, Eixo 3 (Desenvolvimento de Projeto de Business Intelligence).
- **Curso:** Tecnologia em Banco de Dados, PUC Minas (2025/1).
- **Orientação:** Profa. Viviane Cristina Dias.
- **Título:** *Análise para Maximização do Retorno sobre Investimentos e Desempenho Regional no Grupo Petrópolis*.
- **Parceiros registrados:** Grupo Petrópolis e Nielsen (fornecedora das bases de mercado).

### Diagnóstico da Situação-Problema
O Grupo Petrópolis, fundado em Petrópolis (RJ), é apresentado como a maior cervejaria de capital 100% nacional do Brasil. Seu portfólio inclui cervejas (Itaipava, Cabaré, Petra, Crystal, Lokal, Black Princess, Weltenburger e Brassaria Ampolis com Cacildis, Biritis, Ditriguis e Forévis), vodkas (Blue Spirit Ice e Nordka), energéticos (TNT Energy Drink e Magneto), refrigerante (It), isotônico (TNT Sports Drink) e água (Petra).

A operação descrita conta com **8 fábricas** (em estados como São Paulo, Rio de Janeiro, Bahia, Mato Grosso, Pernambuco e Minas Gerais) e **184 centros de distribuição** que atendem pontos de venda pelo país. O desafio central identificado no projeto é **integrar fontes distintas** de vendas, participação de mercado (share), desempenho regional e investimentos publicitários para apoiar avaliações consistentes de retorno sobre investimento (ROI) e alocação de recursos.

### Justificativa, Objetivo Geral, Objetivos Específicos e Metas
- **Justificativa:** unir teoria acadêmica e prática de mercado no formato de extensão universitária, apoiando o Grupo Petrópolis na avaliação de investimentos e oferecendo aos estudantes vivência real em Business Intelligence.
- **Objetivo geral:** desenvolver um sistema de BI que integre vendas, investimentos e participação de mercado em um painel interativo no Power BI para acompanhamento de KPIs e apoio à decisão.
- **Objetivos específicos:** coletar e consolidar bases de vendas, investimentos e share; construir modelo analítico com KPIs; desenvolver dashboard interativo; analisar o impacto dos investimentos nas vendas e na participação de mercado; sugerir recomendações estratégicas de alocação de recursos.
- **Metas:** estruturar o painel em **três abas principais** (`Vendas`, `Investimento` e `Desempenho de Marca`), com filtros por UF, família, segmento e fabricante, apoiado por um modelo dimensional e métricas em DAX (`share` de valor e volume, vendas totais, vendas em litros, investimento por meio e retorno estimado).

### Público-Alvo
- **Público direto:** gerentes e analistas das áreas estratégicas de inteligência de mercado, vendas, marketing e trade do Grupo Petrópolis (25 a 50 anos), com destaque para a unidade de **Boituva (SP)**, que concentra parte relevante das equipes ligadas às análises.
- **Público secundário:** estudantes da PUC Minas envolvidos na construção do projeto (20 a 30 anos).

### Metodologia e Evolução do Plano de Trabalho (Etapas 1 a 6)
A equipe adotou organização ágil baseada em **Scrum** e controle de tarefas no **GitHub Projects**, com reuniões de alinhamento e entregas incrementais. O registro de atividades do documento descreve a participação coletiva de Danielli Modesto de Oliveira, Debora de Oliveira Nunes, Ellen Luiza da Silva Oliveira, Gustavo da Cunha Guedes de Farias, Henrique Antunes Fonseca, Jordan Machado Câmara e Josué Carlos da Silva:

- **Etapa 1:** definição de título, resumo inicial e revisão da entrega.
- **Etapa 2:** objetivos específicos, contexto, diagnóstico da situação-problema, roteiro de perguntas funcionais e não funcionais, além de alinhamento sobre acesso aos dados e disponibilidade via API.
- **Etapa 3:** caracterização do público-alvo e desenho esquemático da arquitetura de BI em três camadas.
- **Etapa 4:** modelagem dimensional inicial (chaves primárias, estrangeiras e metadados) e criação de código Python para leitura e tratamento das planilhas exportadas em Excel (que traziam tabelas dinâmicas).
- **Etapa 5:** transformação das bases Discover (Nielsen) e Monitor em Python para o esquema dimensional, conexão direta com o banco SQL Server e adição da dimensão `DIM_AREA` para separar Estado (`UF`) e Área.
- **Etapa 6:** ajustes nos scripts de carga e depuração da base Monitor, correção de duplicidade de IDs e construção das três páginas analíticas do Power BI (`Vendas`, `Investimento` e `Desempenho de Marca`).

### Integração de Fontes de Dados
A seção 8.3 detalha a consolidação das duas fontes principais com apoio de tabelas auxiliares de `DePara`:
1. **Padronização de dados:** remoção de espaços, caracteres especiais e tratamento de inconsistências.
2. **Mapeamento com `DePara`:** alinhamento de descrições de produtos, fabricantes, canais, períodos e regiões entre Discover e Monitor.
3. **Chave temporal:** padronização de períodos no formato Mês-Ano (ex.: `jan/24`).
4. **Dimensões e fatos:** separação entre `FATO_NIELSEN` (vendas, participação de mercado e distribuição) e `FATO_MONITOR` (investimentos publicitários).
5. **Carga automatizada:** leitura, transformação e carga via Python para o SQL Server (`dbProjetoBI`), seguida de validação cruzada com os painéis no Power BI.

### Resultados Registrados
- **Comunidade acadêmica:** estudo aplicado combinando modelagem dimensional, ETL e Power BI em contexto de mercado real.
- **Parceiro externo:** centralização visual de vendas e investimentos publicitários com recortes por UF, segmento, fabricante e canal para apoiar decisões de marketing, marcas e trade.
- **Divulgação:** proposta de reunir dashboards, indicadores e análises em uma página web de apresentação.

---

## 2. Mapeamento dos 14 Slides (`.pptx`, Etapa 7)

Arquivo: `t1_14399608_BI Fabricante de Bebidas GP.pptx` (14 slides).

| Slide | Título / Conteúdo | Mídia embarcada |
| :---: | :--- | :--- |
| **1** | Capa: *Análise para Maximização do ROI e Desempenho Regional* (equipe, orientadora Profa. Viviane Cristina Dias, disciplina extensionista) | `ppt/media/image2.png` |
| **2** | Diagnóstico da Situação-Problema (histórico do Grupo Petrópolis, portfólio de marcas, modelo de distribuição e oportunidade de integração de dados) | Texto |
| **3** | Justificativa (valor para parceiro, estudantes e universidade) | Texto |
| **4** | Objetivo Geral (sistema de BI integrando vendas, investimentos e share) | Texto |
| **5** | Objetivos Específicos (5 tópicos: coleta, modelo analítico, dashboard, análise de impacto e recomendações) | Texto |
| **6** | Metodologia (Scrum, papel de Scrum Master, coleta, consolidação e apresentação final) | Texto |
| **7** | Arquitetura | `ppt/media/image3.png` |
| **8** | Modelo Multidimensional | `ppt/media/image4.png` (mesmo arquivo de `assets/petropolis-modelo-dimensional.png`) |
| **9** | Resultados (storytelling com dados, operações OLAP/drill-down, DAX, visuais interativos e publicação no Power BI Service) | Texto |
| **10** | Tela do dashboard: `Home` (capa do relatório) | `ppt/media/image5.png`, `ppt/media/image6.png` |
| **11** | Tela do dashboard: `Vendas` | `ppt/media/image7.png` (mesmo arquivo de `assets/petropolis-dashboard-vendas.png`) |
| **12** | Tela do dashboard: `Investimento` | `ppt/media/image8.png` (mesmo arquivo de `assets/petropolis-dashboard-investimentos.png`) |
| **13** | Tela do dashboard: `Desempenho de Marca` | `ppt/media/image9.png` (mesmo arquivo de `assets/petropolis-dashboard-marcas.png`) |
| **14** | Considerações Finais (agradecimentos à professora, ao parceiro, ao grupo e à PUC Minas) | Texto |
