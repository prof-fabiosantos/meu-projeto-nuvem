# Qualidade da Água — Rio Negro e Afluentes

## Sobre o Projeto

Análise de dados de qualidade da água em estações de monitoramento
ao longo do Rio Negro e afluentes, desenvolvida no **Encontro 01**
da disciplina *Infraestrutura em Nuvem para Projetos com Ciência dos Dados*.

**Instituição:** UEA / EST / LSI
**Curso:** Pós-Graduação em Ciência dos Dados
**Data:** Março de 2025

## Stack Utilizada

| Ferramenta | Função |
|------------|--------|
| Google Colab | Ambiente de desenvolvimento na nuvem |
| Supabase (PostgreSQL) | Armazenamento dos dados de monitoramento |
| DuckDB | Análise analítica avançada em SQL |
| pandas | Manipulação e transformação de dados |
| GitHub | Versionamento e entrega do projeto |

## Estrutura do Projeto

```
.
├── data/
│   └── raw/
│       └── qualidade_agua_rio_negro.csv
├── notebooks/
│   └── Encontro01_Demonstracao_Didatica.ipynb
├── results/
│   ├── classificacao_qualidade.csv
│   ├── estatisticas_por_estacao.csv
│   ├── evolucao_mensal.csv
│   ├── indice_qualidade.csv
│   └── metadados.json
└── README.md
```

## Como Reproduzir

1. Abra o notebook no Google Colab
2. Configure as credenciais do Supabase nas células indicadas
3. Crie a tabela `qualidade_agua` no SQL Editor do Supabase
4. Execute as células em ordem (Runtime → Run all)

## Principais Achados

- O pH médio varia entre estações, refletindo a acidez natural do Rio Negro
- Estações mais próximas às nascentes tendem a ter pH mais baixo
- O Índice de Qualidade calculado combina oxigênio dissolvido e turbidez
