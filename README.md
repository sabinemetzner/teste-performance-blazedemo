# Teste de Carga - BlazeDemo (JMeter)

Teste de performance do site [BlazeDemo](https://blazedemo.com/), simulando o fluxo completo de
compra de passagens com multiplos usuarios simultaneos.

## Fluxo testado

1. **Home Page** - `GET /` - pagina inicial, escolha de origem/destino
2. **Find Flights** - `POST /reserve.php` - lista de voos disponiveis
3. **Choose Flight** - `POST /purchase.php` - escolhe um voo e abre o formulario de compra
4. **Confirm Purchase** - `POST /confirmation.php` - envia os dados de pagamento e finaliza a compra

Cada requisicao tem uma Response Assertion validando o conteudo esperado na resposta. A massa de
dados (origem, destino, voo, dados do passageiro e do cartao) vem do `dados-teste.csv`.

## Parametros de carga

| Parametro | Valor |
|---|---|
| Usuarios virtuais | 50 |
| Ramp-up | 3 minutos |
| Tempo de execucao (hold) | 5 minutos |
| Ramp-down | 2 minutos |
| Duracao total | 10 minutos |

## Arquivos

- `blazedemo-load-test.jmx` - plano de teste do JMeter
- `dados-teste.csv` - massa de dados
- `resultados/` - resultados coletados da execucao (resumo e dados brutos)
