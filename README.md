# 📊 Diagnóstico de Eficiência Operacional e Folha Salarial (SQL)

## 📌 Visão Geral do Projeto
Este projeto simula uma análise de dados real para a diretoria financeira e de RH de uma empresa. O objetivo principal foi realizar o diagnóstico e a limpeza de uma base de dados relacional com inconsistências, categorizar custos salariais e gerar métricas de retenção e eficiência operacional.

---

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** SQL (SQLite)
* **Ambiente de Desenvolvimento:** Python / Google Colab
* **Bibliotecas:** `sqlite3`, `pandas`

---

## 🔎 Problemas de Negócio Resolvidos

### 1. Limpeza e Padronização de Dados
* Tratamento de nomes e departamentos com erros de digitação e espaços sobressalentes usando `UPPER()` e `TRIM()`.

### 2. Categorização da Folha Salarial (`CASE WHEN`)
* Criação de regras de negócio para classificar o nível salarial da equipe em:
  * **Executivo / Sênior:** Salários ≥ R$ 10.000,00
  * **Pleno:** Salários entre R$ 5.000,00 e R$ 9.999,00
  * **Júnior / Operacional:** Salários < R$ 5.000,00

### 3. Custo por Departamento e Tratamento de Nulos (`LEFT JOIN` + `COALESCE`)
* Cruzamento das tabelas de colaboradores e departamentos.
* Aplicação de `COALESCE(SUM(salario), 0)` para tratar departamentos sem alocação ativa (ex: Inovação e Marketing), garantindo relatórios sem valores nulos (`NaN`).

### 4. Métrica de Tempo de Casa e Retenção (`JULIANDAY`)
* Cálculo exato do tempo de empresa em dias desde a admissão até a data atual usando funções temporais e arredondamento (`ROUND`).

### 5. Identificação de Custos Acima da Média (`Subqueries`)
* Filtragem avançada usando consultas aninhadas no `WHERE` para identificar profissionais com custo salarial superior à média geral da empresa.

---

## 🚀 Como Executar o Projeto
1. Abra o arquivo `.ipynb` presente neste repositório.
2. Execute o notebook no **Google Colab** ou em seu ambiente Jupyter local.
3. O banco de dados SQLite é gerado e populado automaticamente na primeira célula do script.

---
*Projeto desenvolvido como parte do portfólio de Engenharia e Análise de Dados.*

