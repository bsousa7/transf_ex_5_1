# Exercício 5.1 — SQL via Prompt

**Aluno:** Bruno Sousa
**Curso:** IDP-TD 2026

---

## Descrição

Este exercício consiste em escrever prompts em português que orientem um modelo de linguagem (LLM) a gerar consultas SQL corretas, sem escrever SQL diretamente. A base de dados utilizada é a do W3Schools (disponível em https://www.w3schools.com/mysql/trymysql.asp).

## Estrutura do Repositório

- `README.md` — este arquivo
- `.autograde-exercise` — marcador do autoavaliador (conteúdo: `5.1`)

## Validação

De dentro do diretório do repositório:

```bash
autograde validar 5.1
```

## Prompts Utilizados (Referência Pessoal)

1. **ProductName e Price dos produtos com CategoryID = 1:**
   `Na tabela Products, selecione as colunas ProductName e Price apenas para os registros onde CategoryID é igual a 1.`

2. **Contagem de clientes da França:**
   `Na tabela Customers, conte o número total de registros onde Country é igual a 'France'.`

3. **Soma de Price dos produtos com CategoryID = 1:**
   `Na tabela Products, calcule a soma da coluna Price apenas para os registros onde CategoryID é igual a 1.`

4. **Contagem de clientes por país:**
   `Na tabela Customers, para cada valor distinto de Country, conte o número de clientes. Retorne o Country e a contagem.`

5. **Soma de Price por CategoryID:**
   `Na tabela Products, para cada CategoryID, calcule a soma dos valores da coluna Price. Retorne o CategoryID e a soma dos preços.`
