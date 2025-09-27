# Modelagem Dimensional no Power BI - Projeto de Vendas

Este repositório contém um projeto de modelagem dimensional desenvolvido no Power BI para análise de dados de vendas. O projeto implementa uma estrutura de data warehouse dimensional com tabelas fato e dimensões, seguindo as melhores práticas de BI.

## 📊 Estrutura do Modelo Dimensional

### Tabela Fato Principal
- **F_Vendas**: Tabela fato contendo as métricas principais de vendas
  - Sales (Vendas)
  - Profit (Lucro)
  - Units Sold (Unidades Vendidas)
  - Sale Price (Preço de Venda)
  - COGS (Custo das Mercadorias Vendidas)
  - Gross Sales (Vendas Brutas)

### Tabelas de Dimensão

#### 1. **D_Calendario** (Criada via DAX)
- Tabela de dimensão de tempo criada utilizando linguagem DAX
- Relacionada com a tabela F_Vendas através do campo **Year (Ano)**
- Contém hierarquias temporais completas:
  - Ano → Trimestre → Mês
  - Dia da Semana
  - Número da Semana

#### 2. **D_Produtos**
- Dimensão de produtos com informações detalhadas
- Métricas calculadas:
  - Valor máximo e mínimo de venda
  - Média e mediana do valor de vendas
  - Contagem de produtos
- Relacionada com F_Vendas através de **ID_Produto**

#### 3. **D_Descontos**
- Dimensão específica para bandas de desconto
- Contém informações sobre descontos aplicados
- Relacionada com F_Vendas através de **Discount Band** e **ID_Produto**

#### 4. **D_Detalhes**
- Dimensão adicional com detalhes complementares
- Inclui segmentos de mercado e países
- Fornece contexto adicional para análise

## 🔗 Relacionamentos do Modelo

O modelo dimensional segue uma estrutura estrela (star schema) com:

- **F_Vendas** no centro como tabela fato
- **D_Calendario** relacionada por Ano
- **D_Produtos** relacionada por ID_Produto  
- **D_Descontos** relacionada por Discount Band e ID_Produto
- **D_Detalhes** fornecendo contexto adicional

## 🛠️ Tecnologias Utilizadas

- **Power BI** para modelagem e visualização
- **DAX** para criação da tabela calendário e medidas
- **Power Query** para ETL e transformação de dados
- **Modelagem Dimensional** seguindo padrão Kimball

## 📈 Objetivos da Modelagem

- Criar uma base sólida para análise histórica de vendas
- Permitir drill-down temporal através da dimensão calendário
- Facilitar análise de profitability por produto e segmento
- Prover insights sobre o impacto de descontos nas vendas
- Criar estrutura escalável para futuras expansões

---

Desenvolvido como parte da Formação Suzano - Análise de Dados com Power BI - Digital Innovation One
