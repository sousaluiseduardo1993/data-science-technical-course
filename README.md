<div align="center">

# Técnico em Ciências de Dados · Senac DF

**Luis Eduardo de Sousa** · Taguatinga, Distrito Federal · 2025–2026

![Python](https://img.shields.io/badge/Python-306998?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00618A?style=flat&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat)

[Projetos](#projetos-em-destaque) · [Resultados](#resultados) · [Acervo](#guia-do-acervo) · [Execução](#como-executar) · [Formação](#formação)

</div>

Na formação de **1.000 horas** do Senac DF, aprendi a coletar dados, organizar bases relacionais e transformar análises em relatórios e painéis. Reuni aqui meus exercícios e projetos, das primeiras leituras de CSV em Python à análise de estoque, finanças e atendimento.

## Projetos em destaque

### Quais produtos precisam de reposição?

No [projeto de gestão de estoque](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/03%20Gest%C3%A3o%20e%20Auditoria%20de%20Estoque), analisei **120.450 movimentações** de cinco lojas de artigos esportivos. Calculei o saldo por produto e por loja, comparei o total da rede com o estoque mínimo e usei a demanda dos últimos 90 dias para estimar a cobertura.

| Produtos analisados | Abaixo do mínimo | Unidades para reposição | Custo estimado |
| ---: | ---: | ---: | ---: |
| 33 | 12 de 33 (36,36%) | 80 | R$ 2.542,60 |

[![Painel de estoque com criticidade por categoria, necessidade de reposição, cobertura estimada e rupturas por loja](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/03%20Gest%C3%A3o%20e%20Auditoria%20de%20Estoque/saidas/painel_executivo_estoque.png)](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/03%20Gest%C3%A3o%20e%20Auditoria%20de%20Estoque/saidas/painel_executivo_estoque.png)

**O que muda na decisão de compra?** Acessórios concentravam 33 das 80 unidades em falta, distribuídas em apenas dois produtos. Para os calçados, faltavam 30 unidades, mas o custo estimado de reposição era o maior entre as categorias, R$ 1.064,70.

[Ver código Python](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/03%20Gest%C3%A3o%20e%20Auditoria%20de%20Estoque/analise_e_auditoria_estoque.py) · [Conferir resumo executivo](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/03%20Gest%C3%A3o%20e%20Auditoria%20de%20Estoque/saidas/resumo_executivo.csv) · [Comparar categorias](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/03%20Gest%C3%A3o%20e%20Auditoria%20de%20Estoque/saidas/resumo_categoria.csv) · [Abrir projeto em Power BI](./07%20Visualiza%C3%A7%C3%A3o%20de%20Dados%20e%20Power%20BI/05%20Dashboards%20Desenvolvidos/03%20Gest%C3%A3o%20de%20Estoque)

### Outros trabalhos

| Projeto | O que desenvolvi | Ferramentas |
| --- | --- | --- |
| [Terra Viva](./06%20Projeto%20Integrador%20-%20Terra%20Viva) | Modelei o banco de um restaurante vegetariano e desenvolvi consultas sobre pedidos, composição dos pratos e custos. | MySQL, SQL |
| [People Analytics](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/01%20People%20Analytics) | Comparei custos por área, avaliações e horas extras por cargo. | Python, pandas, Seaborn |
| [DRE de 2019](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/02%20An%C3%A1lise%20Financeira%20-%20DRE) | Comparei valores orçados e realizados e identifiquei as contas com maior impacto no lucro. | Python, Excel, Matplotlib |
| [Painéis de gestão](./07%20Visualiza%C3%A7%C3%A3o%20de%20Dados%20e%20Power%20BI/05%20Dashboards%20Desenvolvidos) | Organizei nove painéis temáticos, incluindo produção, compras, finanças e logística. | Power BI, Power Query, DAX |
| [Atendimento e SLA](./09%20Seguran%C3%A7a%20de%20Dados%20em%20Aplica%C3%A7%C3%B5es/01%20Atendimento%20e%20Indicadores%20de%20SLA) | Cruzei chamados, tipos de problema e equipes de suporte para calcular tempos de resolução. | Python, pandas, Excel |
| [Titanic](./02%20Coleta%20e%20Tratamento%20de%20Dados/12%20An%C3%A1lise%20do%20Titanic) | Verifiquei duplicidades e preenchi idades ausentes pela mediana de cada grupo de classe e sexo. | Python, pandas |
| [Veículos seminovos](./02%20Coleta%20e%20Tratamento%20de%20Dados/08%20An%C3%A1lise%20de%20Ve%C3%ADculos%20Seminovos) | Analisei 10.950 vendas e comparei marcas, cidades e distribuição dos preços. | pandas, Matplotlib, Seaborn |
| [Mercado de trabalho — CAGED](./02%20Coleta%20e%20Tratamento%20de%20Dados/09%20Mercado%20de%20Trabalho%20-%20CAGED) | Comparei salários de admissão e desligamento e preparei um painel interativo. | Streamlit, Plotly, Excel |
| [Desenvolvimento humano — IDH](./02%20Coleta%20e%20Tratamento%20de%20Dados/13%20Desenvolvimento%20Humano%20-%20IDH) | Tratei a série brasileira de 1991 a 2021 e explorei a relação entre IDH e expectativa de vida. | pandas, NumPy |

## Resultados

<details>
<summary><strong>Finanças · Como o resultado se distanciou do orçamento?</strong></summary>

Na demonstração do resultado do exercício (DRE) de 2019, a receita líquida ficou **0,82% abaixo do orçamento** e o lucro líquido ficou **1,82% abaixo**. O gráfico permite comparar as duas medidas com os valores planejados.

![Comparação dos valores orçados e realizados para os principais indicadores da DRE de 2019](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/02%20An%C3%A1lise%20Financeira%20-%20DRE/graficos_dre_2019/01_kpis_principais_dre.png)

[Análise em Python](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/02%20An%C3%A1lise%20Financeira%20-%20DRE/analise_dre_2019.py) · [Planilha de resultados](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/02%20An%C3%A1lise%20Financeira%20-%20DRE/saidas_dre_2019/dre_2019_resultados_executivos.xlsx)

</details>

<details>
<summary><strong>Atendimento · Quais chamados levaram mais tempo para resolver?</strong></summary>

Entre os 21 tipos de problema analisados, os chamados de alteração de senha tiveram o maior tempo médio de resolução, **2,43 dias**. Os de falha no Word tiveram o menor, **1,95 dia**. O cálculo considera chamados encerrados com duração válida.

![Tempo médio de resolução em dias por tipo de problema no atendimento](./09%20Seguran%C3%A7a%20de%20Dados%20em%20Aplica%C3%A7%C3%B5es/01%20Atendimento%20e%20Indicadores%20de%20SLA/saida_sac/grafico_sla_medio_por_problema.png)

[Análise em Python](./09%20Seguran%C3%A7a%20de%20Dados%20em%20Aplica%C3%A7%C3%B5es/01%20Atendimento%20e%20Indicadores%20de%20SLA/analise_sac_exercicio.py) · [Médias por tipo de problema](./09%20Seguran%C3%A7a%20de%20Dados%20em%20Aplica%C3%A7%C3%B5es/01%20Atendimento%20e%20Indicadores%20de%20SLA/saida_sac/sla_medio_por_problema.csv)

</details>

## Competências desenvolvidas

- **Qualidade de dados** — validar colunas, tratar valores ausentes e identificar duplicidades antes de calcular indicadores.
- **Modelagem e automação** — relacionar tabelas com SQL, automatizar leituras de planilhas e gerar relatórios em Python.
- **Comunicação de resultados** — escolher gráficos, explicar as premissas de cada indicador e comparar resultados com metas.

## Guia do acervo

Os números indicam a ordem das pastas neste repositório. A formação teve 17 unidades curriculares.

| Pasta | Conteúdo |
| --- | --- |
| [00 · Apostilas e materiais de aula](./00%20Apostilas%20e%20Materiais%20de%20Aula) | Referências didáticas organizadas por assunto e aula. |
| [01 · Fundamentos e impacto social dos dados](./01%20Fundamentos%20e%20Impacto%20Social%20dos%20Dados) | Ética, privacidade, LGPD e estudos de caso. |
| [02 · Coleta e tratamento de dados](./02%20Coleta%20e%20Tratamento%20de%20Dados) | Python, NumPy, pandas, Excel e coleta de dados em JSON com Requests e a API do GitHub. |
| [03 · Armazenamento e banco de dados](./03%20Armazenamento%20e%20Banco%20de%20Dados) | Modelagem relacional, MySQL Workbench, SQL e infraestrutura em nuvem. |
| [04 · Controle de acesso e permissões](./04%20Controle%20de%20Acesso%20e%20Permiss%C3%B5es) | Classificação de tarefas e privilégios em uma loja virtual. |
| [05 · Gestão e ciclo de vida dos dados](./05%20Gest%C3%A3o%20e%20Ciclo%20de%20Vida%20dos%20Dados) | Planejamento, documentação de projetos, consultas e indicadores. |
| [06 · Projeto Integrador — Terra Viva](./06%20Projeto%20Integrador%20-%20Terra%20Viva) | Plano de negócios, estrutura do banco, cargas, funções e relatórios. |
| [07 · Visualização de dados e Power BI](./07%20Visualiza%C3%A7%C3%A3o%20de%20Dados%20e%20Power%20BI) | Power Query, relacionamentos, DAX e painéis. |
| [08 · Estatística e inteligência de negócios](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios) | Análises de pessoas, finanças e estoque. |
| [09 · Segurança de dados em aplicações](./09%20Seguran%C3%A7a%20de%20Dados%20em%20Aplica%C3%A7%C3%B5es) | Exercícios de atendimento, frota, validação de CEP e meteorologia. |
| [10 · Segurança de sistemas](./10%20Seguran%C3%A7a%20de%20Sistemas) | Atividades acadêmicas de segurança da informação. |

## Como executar

<details>
<summary><strong>Python · Reproduzir a análise de estoque</strong></summary>

Abra o PowerShell na raiz do repositório. O exemplo usa Python 3.11 e grava os resultados em uma pasta separada, chamada `saidas_teste`, dentro do projeto.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install pandas numpy matplotlib seaborn openpyxl
.\.venv\Scripts\python.exe ".\08 Estatística e Inteligência de Negócios\03 Gestão e Auditoria de Estoque\analise_e_auditoria_estoque.py" --janela-dias 90 --top 10 --saida saidas_teste
```

Mantenha `BaseDados.xlsx` e `EstoqueMin.csv` junto do script. A planilha contém as abas `fEstoque`, `dLoja` e `dProduto`. O CSV define o mínimo de cada produto para a rede inteira.

Para conferir a execução, compare o novo `resumo_executivo.csv` com o [resultado de referência](./08%20Estat%C3%ADstica%20e%20Intelig%C3%AAncia%20de%20Neg%C3%B3cios/03%20Gest%C3%A3o%20e%20Auditoria%20de%20Estoque/saidas/resumo_executivo.csv).

</details>

<details>
<summary><strong>MySQL · Explorar o banco do Terra Viva</strong></summary>

Use o MySQL Workbench em um ambiente de estudo. Comece pela [estrutura das tabelas](./06%20Projeto%20Integrador%20-%20Terra%20Viva/03%20Estrutura%20do%20Banco%20de%20Dados/01%20Estrutura%20das%20tabelas.sql) e examine as [consultas de pedidos e custos](./06%20Projeto%20Integrador%20-%20Terra%20Viva/05%20Consultas%20e%20Fun%C3%A7%C3%B5es/03%20Consultas%20e%20relat%C3%B3rios.sql). Para montar a base, escolha entre os scripts de criação e carga ou a restauração das exportações. Aplicar os dois caminhos na mesma base pode duplicar dados.

</details>

<details>
<summary><strong>Power BI e disponibilidade das bases</strong></summary>

Abra os arquivos `.pbix` no Power BI Desktop. Ao atualizar um painel, confira as configurações das fontes de dados e selecione os arquivos correspondentes na pasta do projeto. Alguns painéis dependem de fontes externas indisponíveis neste acervo.

Os exercícios de notas, notícias e frota dependem, respectivamente, de `notas.csv`, `TweetsNeutralNews.csv` e `Base Logistica.xlsx`. Essas três bases estão ausentes ou incompletas. Os exercícios de APIs exigem conexão com os serviços utilizados. As dependências variam por projeto. O painel do CAGED, por exemplo, também usa Streamlit, Plotly e XlsxWriter.

</details>

## Formação

| Informação | Detalhes |
| --- | --- |
| **Curso** | Técnico em Ciências de Dados — Senac DF |
| **Unidade** | CEP Jó Rufino e Carlos Aguiar — Taguatinga |
| **Período** | 27/08/2025 a 26/10/2026 |
| **Carga horária** | 1.000 horas · 17 unidades curriculares |
| **Turma** | 2025.08.108 · Matutino |
| **Docentes** | Diego Lohan da Motta Silva e Cleiton Pereira Sousa |

**Autor** · Luis Eduardo de Sousa · Taguatinga, Distrito Federal, Brasil
