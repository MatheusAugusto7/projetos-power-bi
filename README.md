# Projeto Power BI - Análise de Vendas

Este repositório contém um projeto de análise de vendas desenvolvido no Power BI. O projeto inclui relatórios interativos, modelos de dados e visualizações para explorar métricas de vendas, devoluções, faturamento e clientes.

## Prévia do Projeto

![Captura de Tela do Projeto](Desktop%20Screenshot%202026.04.16%20-%2022.17.03.26.png)

## Conteúdo do Projeto

- **Relatório (.Report)**: Contém as páginas do relatório com visuais como gráficos de vendas, faturamento, devoluções e análises por loja e produto.
- **Modelo Semântico (.SemanticModel)**: Inclui tabelas de dados como:
  - `Basedevendas`: Dados de vendas com medidas como Total Vendas, Faturamento Total, Ticket Médio, etc.
  - `Cadastro Clientes`: Informações dos clientes.
  - `Cadastro Lojas`: Detalhes das lojas (físicas e online).
  - `Cadastro Produto`: Catálogo de produtos.
  - Tabelas de datas para análises temporais.
- **Arquivo Principal**: `projetosdados.pbip` - Arquivo do projeto Power BI.

## Como Abrir o Projeto

1. **Pré-requisitos**:
   - Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito).

2. **Passos**:
   - Baixe ou clone este repositório.
   - Abra o arquivo `projetosdados.pbip` no Power BI Desktop.
   - O relatório e o modelo semântico serão carregados automaticamente.
   - Explore as páginas e interaja com os filtros e visuais.

## Dados

Os dados estão importados e armazenados no modelo semântico, então não é necessário conectar a fontes externas para visualizar o relatório. Se precisar dos dados brutos (Excel), eles podem ser adicionados futuramente.

## Tecnologias Utilizadas

- Power BI Desktop
- Linguagem DAX para medidas e cálculos
- Temas visuais aplicados

Se tiver dúvidas ou sugestões, abra uma issue no repositório!