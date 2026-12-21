# QA Fintech — Crédito Parcelado em E-commerce

> **Status: 🚧 em andamento** — projeto de portfólio em construção. Ainda não há resultados de execução publicados; esta página será atualizada conforme os testes forem criados.

Projeto de QA sobre uma **fintech/e-commerce fictícia** que oferece compra parcelada no crédito. Todos os dados, regras e cenários são fictícios, criados apenas para estudo e portfólio.

## 🎯 Objetivo

Aplicar, em um mesmo projeto, a experiência de validação de dados, análise de crédito e prevenção a fraudes em testes de qualidade de software: do teste manual e exploratório à automação de API e E2E, com validações em SQL.

## 🔄 Fluxos que serão testados

- Cadastro e validação de dados do cliente (CPF, renda, endereço)
- Análise e aprovação de crédito (limite, score fictício, regras de elegibilidade)
- Simulação de parcelamento (valor, número de parcelas, juros e total)
- Carrinho e checkout com pagamento parcelado
- Aprovação, recusa e pendência do pedido
- Prevenção a fraudes (dados inconsistentes, tentativas repetidas, limites)
- Consulta de pedidos e parcelas (status, vencimento, saldo)

## 🧪 Tipos de teste planejados

- Testes manuais e exploratórios, com casos de teste e registro de bugs
- Cenários BDD em Gherkin
- Testes de API (status, contrato e regras de negócio)
- Testes E2E dos fluxos principais
- Validações de qualidade de dados em SQL

## 🛠️ Stack

- Python + Pytest
- Playwright (E2E e API)
- Cypress (API)
- Postman
- SQL
- GitHub Actions (CI)

## 📌 Status

- [x] Repositório criado e escopo definido
- [ ] Casos de teste manuais
- [ ] Cenários BDD
- [ ] Automação de API
- [ ] Automação E2E
- [ ] Validações SQL
- [ ] CI no GitHub Actions

---

Feito por [Idna Reis](https://github.com/IdnaReis) — QA Júnior | Automação Web e API | Python, Playwright, Cypress, SQL
