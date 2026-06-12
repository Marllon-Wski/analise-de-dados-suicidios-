# Banco de Dados de Óbitos por Suicídio no Brasil (2010-2019)

Projeto acadêmico de banco de dados relacional, utilizando dados públicos sobre óbitos por suicídio no Brasil entre 2010 e 2019.

Aviso: este projeto trabalha com dados estatísticos de saúde pública, com finalidade exclusivamente acadêmica.

## Estrutura do projeto

- `db_suicidio.sql` - Script de criação do banco, tabelas, dados e views
- `suicidios_2010_a_2019.csv` - Dataset bruto utilizado como fonte dos dados
- `banco_suicidio.pdf` - Documentação/diagrama do modelo de banco de dados
- `README.md` - Este arquivo

## Objetivo

Estruturar os dados brutos (CSV) em um banco de dados relacional normalizado, criando tabelas auxiliares para estado, estado civil, escolaridade e causa do óbito, além de views para consultas e relatórios.

## Modelo de dados

- `Suicidios` - tabela principal: id, ano, idade, sexo, estado_id, estado_civil_id, escolaridade_id, causa_id
- `Estados` - id_estado, sigla_estado
- `Estado_civil` - id_estado_civil, estciv
- `Escolaridade` - id_escolaridade, esc
- `Causas` - id_causa, causabas, causabas_o

A tabela `Suicidios` se relaciona com as demais por meio de chaves estrangeiras (estado_id, estado_civil_id, escolaridade_id, causa_id).

O diagrama completo do modelo está em `banco_suicidio.pdf`.

## Views

- `vw_idade_sexo_estado` - idade, sexo e estado de cada óbito
- `vw_total_suicidios_estado` - total de casos por estado
- `vw_top10_estados_suicidios` - top 10 estados com mais casos
- `vw_casos_escolaridade` - casos por nível de escolaridade
- `vw_casos_estado_civil` - casos por estado civil
- `vw_media_idade_estado` - média de idade por estado
- `vw_relatorio_completo` - relatório agregando estado, estado civil, escolaridade, causa e quantidade de casos

## Requisitos

- MySQL ou MariaDB

## Como executar

1. Abra um terminal na pasta do projeto.
2. Execute o script SQL:

```bash
mysql -u seu_usuario -p < db_suicidio.sql
```

O script cria o banco `suicidio`, as tabelas, insere os dados e cria as views.

## Exemplos de consultas

Top 10 estados com mais casos:
```sql
SELECT * FROM vw_top10_estados_suicidios;
```

Total de casos por estado:
```sql
SELECT * FROM vw_total_suicidios_estado ORDER BY total_casos DESC;
```

Média de idade por estado:
```sql
SELECT * FROM vw_media_idade_estado ORDER BY media_idade DESC;
```

Relatório completo:
```sql
SELECT * FROM vw_relatorio_completo ORDER BY quantidade_casos DESC LIMIT 50;
```

## Fonte dos dados

O arquivo `suicidios_2010_a_2019.csv` contém os registros brutos, com colunas como ano, mês, data do óbito, data de nascimento, sexo, raça/cor, estado civil, escolaridade, ocupação, município de residência, causa do óbito (CAUSABAS) e local de ocorrência.

## Próximos passos sugeridos

- Validar e tratar inconsistências do CSV original
- Criar scripts em Python para análise exploratória
- Adicionar análises por faixa etária e tendência temporal
- Comparar dados entre regiões do país

## Autores

Projeto desenvolvido como trabalho acadêmico de banco de dados.

## Licença

Projeto de uso exclusivamente educacional.
