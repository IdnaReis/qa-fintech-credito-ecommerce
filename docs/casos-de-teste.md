# Casos de teste manuais — LojaCrédito (fictícia)

15 casos cobrindo os 3 fluxos do plano de testes: cadastro e análise de crédito, compra parcelada e pagamento/antifraude. Cada caso tem pré-condição, passos e resultado esperado. A execução e os bugs encontrados serão registrados na próxima etapa — nenhum resultado é afirmado antes de executar.

Legenda: **Prioridade** Alta = bloqueia venda ou gera prejuízo; Média = afeta a experiência ou um cálculo secundário.

---

## Fluxo 1 — Cadastro e análise de crédito

### CT01 — Cadastro com CPF válido e renda suficiente (caminho feliz)
- **Prioridade:** Alta
- **Pré-condição:** CPF de teste válido e ainda não cadastrado.
- **Passos:** 1) Abrir o cadastro. 2) Informar nome, CPF válido, e-mail e renda mensal de R$ 4.000. 3) Enviar.
- **Resultado esperado:** Cadastro criado e crédito aprovado com limite de até R$ 1.200 (30% da renda, RN03), exibido na tela de confirmação.

### CT02 — Cadastro com CPF inválido
- **Prioridade:** Alta
- **Pré-condição:** Nenhuma.
- **Passos:** 1) Abrir o cadastro. 2) Informar CPF com dígito verificador inválido e demais dados válidos. 3) Enviar.
- **Resultado esperado:** Cadastro recusado com mensagem clara de CPF inválido (RN01); nenhum registro criado.

### CT03 — Cadastro com CPF já existente
- **Prioridade:** Alta
- **Pré-condição:** CPF de teste já cadastrado (CT01 executado).
- **Passos:** 1) Abrir o cadastro. 2) Informar o mesmo CPF com outro e-mail. 3) Enviar.
- **Resultado esperado:** Sistema bloqueia a duplicidade e orienta recuperar o acesso da conta existente (RN01).

### CT04 — Crédito recusado por renda abaixo do mínimo
- **Prioridade:** Alta
- **Pré-condição:** CPF válido não cadastrado.
- **Passos:** 1) Cadastrar informando renda mensal de R$ 1.000. 2) Solicitar análise de crédito.
- **Resultado esperado:** Crédito recusado por renda abaixo de R$ 1.500 (RN02), com mensagem explicando o motivo sem expor regra interna sensível.

### CT05 — Limite aprovado respeita 30% da renda
- **Prioridade:** Alta
- **Pré-condição:** Cliente com renda de R$ 3.000 aprovado.
- **Passos:** 1) Consultar o limite aprovado na conta.
- **Resultado esperado:** Limite exibido é de no máximo R$ 900 (RN03), sem arredondamento para cima.

---

## Fluxo 2 — Compra parcelada

### CT06 — Compra parcelada em 3x sem juros
- **Prioridade:** Alta
- **Pré-condição:** Cliente aprovado com limite suficiente; produto de R$ 600 no carrinho.
- **Passos:** 1) Ir ao checkout. 2) Escolher 3x. 3) Confirmar.
- **Resultado esperado:** 3 parcelas de R$ 200, total R$ 600, sem juros (RN04).

### CT07 — Compra parcelada em 12x com juros
- **Prioridade:** Alta
- **Pré-condição:** Cliente aprovado com limite suficiente; produto de R$ 1.200 no carrinho.
- **Passos:** 1) Ir ao checkout. 2) Escolher 12x. 3) Conferir valor da parcela e total antes de confirmar.
- **Resultado esperado:** Parcelas calculadas com juros de 1,99% ao mês (RN04), total maior que R$ 1.200 exibido de forma transparente antes da confirmação.

### CT08 — Parcela abaixo do valor mínimo
- **Prioridade:** Média
- **Pré-condição:** Produto de R$ 90 no carrinho.
- **Passos:** 1) Ir ao checkout. 2) Tentar escolher 6x.
- **Resultado esperado:** Opção de 6x indisponível ou recusada, pois a parcela de R$ 15 fica abaixo do mínimo de R$ 30 (RN05); opções válidas continuam disponíveis.

### CT09 — Cupom válido aplicado uma única vez
- **Prioridade:** Média
- **Pré-condição:** Cupom fictício de 10% dentro da validade; produto de R$ 200 no carrinho.
- **Passos:** 1) Aplicar o cupom. 2) Tentar aplicar o mesmo cupom de novo. 3) Tentar aplicar um segundo cupom.
- **Resultado esperado:** Desconto de R$ 20 aplicado uma vez (total R$ 180); reaplicação e acúmulo recusados com mensagem clara (RN06).

### CT10 — Cupom vencido recusado
- **Prioridade:** Média
- **Pré-condição:** Cupom fictício com validade expirada.
- **Passos:** 1) Informar o cupom vencido no checkout. 2) Aplicar.
- **Resultado esperado:** Cupom recusado por validade, total sem desconto e mensagem explicando o motivo (RN06).

### CT11 — Frete grátis acima de R$ 199 e cobrado abaixo
- **Prioridade:** Média
- **Pré-condição:** Dois carrinhos de teste: um de R$ 250 e outro de R$ 100.
- **Passos:** 1) Conferir o frete do carrinho de R$ 250. 2) Conferir o frete do carrinho de R$ 100.
- **Resultado esperado:** Frete grátis no primeiro e frete cobrado no segundo (RN07), valores somados corretamente ao total.

### CT12 — Compra acima do limite aprovado
- **Prioridade:** Alta
- **Pré-condição:** Cliente com limite aprovado de R$ 900; produto de R$ 1.500 no carrinho.
- **Passos:** 1) Ir ao checkout. 2) Tentar finalizar parcelado no crédito da loja.
- **Resultado esperado:** Compra recusada antes do pagamento por exceder o limite (RN10), com orientação para reduzir o valor ou pagar a diferença por outro meio.

---

## Fluxo 3 — Pagamento e antifraude

### CT13 — Pagamento com cartão aprovado
- **Prioridade:** Alta
- **Pré-condição:** Cliente aprovado; cartão de teste válido em nome do cliente.
- **Passos:** 1) Finalizar a compra informando o cartão válido. 2) Confirmar.
- **Resultado esperado:** Pagamento aprovado, pedido criado com número e status "pago/aprovado", e limite disponível reduzido no valor da compra.

### CT14 — Cartão recusado três vezes bloqueia novas tentativas
- **Prioridade:** Alta
- **Pré-condição:** Cartão de teste configurado para recusa.
- **Passos:** 1) Tentar pagar e receber recusa. 2) Repetir mais duas vezes. 3) Tentar uma quarta vez.
- **Resultado esperado:** Após a terceira recusa, novas tentativas bloqueadas por 24h com mensagem de segurança (RN08), sem criar pedido.

### CT15 — Cartão com dados divergentes do cadastro vai para análise
- **Prioridade:** Alta
- **Pré-condição:** Cliente cadastrado; cartão de teste com nome/CPF diferentes do cadastro.
- **Passos:** 1) Finalizar a compra com esse cartão. 2) Confirmar.
- **Resultado esperado:** Compra não aprovada automaticamente; pedido fica em análise manual (RN09) e o cliente é avisado do prazo de retorno.

---

## Resumo

| Fluxo | Casos | Altas | Médias |
| --- | --- | --- | --- |
| Cadastro e crédito | CT01–CT05 | 5 | 0 |
| Compra parcelada | CT06–CT12 | 3 | 4 |
| Pagamento e antifraude | CT13–CT15 | 3 | 0 |
| **Total** | **15** | **11** | **4** |

Próxima etapa: executar os casos, registrar bugs com evidência e severidade, e automatizar API/E2E dos fluxos principais.
