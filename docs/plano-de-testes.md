# Plano de testes — LojaCrédito (fintech/e-commerce fictícia)

> Empresa, dados, regras e cenários deste projeto são fictícios, criados para estudo e portfólio de QA. Nenhum dado real de cliente é usado.

## 1. Objetivo

Validar os fluxos críticos de uma loja que vende parcelado com análise de crédito, garantindo que:

- só cliente com dados válidos e crédito aprovado consiga comprar parcelado;
- o valor das parcelas, juros, cupom e frete sejam calculados corretamente;
- tentativas de fraude ou pagamento inválido sejam bloqueadas sem travar o cliente legítimo.

Este plano junta minha experiência anterior em validação de dados, prevenção a fraudes e homologação no varejo com testes manuais e, nas próximas etapas, automação de API/E2E e validações SQL.

## 2. Escopo

Três fluxos, de propósito pequenos e bem testados:

1. **Cadastro e análise de crédito** — CPF válido/inválido, renda, limite aprovado/recusado.
2. **Compra parcelada** — carrinho, parcelamento com juros, cupom e frete.
3. **Pagamento e antifraude** — cartão aprovado/recusado, tentativa repetida, dados divergentes.

### Fora do escopo (nesta etapa)

- Testes de performance e carga.
- Aplicativo mobile nativo.
- Integrações reais com bancos, bureaus de crédito ou gateways de pagamento (tudo simulado).
- Testes de acessibilidade e compatibilidade entre navegadores (entram como melhoria futura).

## 3. Regras de negócio assumidas (fictícias)

| Regra | Descrição |
| --- | --- |
| RN01 | CPF deve ser válido (dígitos verificadores) e único por cadastro. |
| RN02 | Renda mensal mínima de R$ 1.500 para solicitar crédito. |
| RN03 | Limite aprovado = até 30% da renda mensal comprovada. |
| RN04 | Parcelamento de 2x a 12x; até 3x sem juros, de 4x a 12x com juros de 1,99% ao mês. |
| RN05 | Parcela mínima de R$ 30,00. |
| RN06 | Cupom de desconto não acumula com outro cupom e tem validade. |
| RN07 | Frete grátis em compras acima de R$ 199,00. |
| RN08 | Cartão recusado 3 vezes seguidas bloqueia novas tentativas por 24h (antifraude). |
| RN09 | Dados do cartão divergentes do cadastro (nome/CPF) geram análise manual. |
| RN10 | Compra acima do limite aprovado deve ser recusada antes do pagamento. |

## 4. Riscos principais

| Risco | Impacto | Como os testes cobrem |
| --- | --- | --- |
| Aprovar crédito para CPF inválido ou fraudador | Prejuízo financeiro e fraude | Casos negativos de CPF, duplicidade e divergência de dados |
| Calcular parcela/juros errado | Cobrança indevida e reclamação | Conferência de valores em cada opção de parcelamento |
| Permitir compra acima do limite | Inadimplência | Tentativa de compra maior que o limite aprovado |
| Cupom vencido ou duplicado aceitar | Desconto indevido | Cupom expirado, repetido e acumulado |
| Bloquear cliente legítimo | Perda de venda | Cartão válido após uma recusa pontual deve passar |

## 5. Tipos de teste

- **Funcional manual:** 15 casos de teste (ver `casos-de-teste.md`), caminho feliz e cenários negativos.
- **API (próxima etapa):** cadastro, análise de crédito e pagamento, incluindo respostas de erro.
- **E2E (próxima etapa):** um fluxo automatizado por área, com Playwright + Python.
- **Dados/SQL (próxima etapa):** CPF duplicado, pedido sem pagamento, parcela divergente, aprovação acima do limite.

## 6. Critérios de entrada e saída

- **Entrada:** regras de negócio definidas (seção 3) e ambiente/demo disponível para execução.
- **Saída desta etapa:** 15 casos escritos e revisados, com pré-condição, passos e resultado esperado; execução e registro de bugs na etapa seguinte.

## 7. Ambiente e dados de teste

- Dados 100% fictícios (CPFs de teste gerados para validação de formato, sem pertencer a pessoas reais).
- Massas previstas: cliente aprovado, cliente recusado por renda, CPF inválido, CPF duplicado, cartão aprovado, cartão recusado e cartão com dados divergentes.

## 8. Cronograma do projeto

| Semana | Entrega |
| --- | --- |
| 1 | Repositório, este plano e 15 casos manuais |
| 2 | Execução, registro de bugs e testes de API |
| 3 | E2E com Playwright e validações SQL |
| 4 | CI no GitHub Actions e relatório final |

## 9. Limitações honestas

- As regras são simuladas; não há integração real com bureau de crédito ou gateway.
- Resultados de execução só serão publicados depois de executados de verdade — nada aqui é inventado.
