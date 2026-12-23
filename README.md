# Teste de Carga - BlazeDemo (JMeter)

Exercicio de performance do curso EBAC: simular multiplos usuarios navegando no fluxo de compra
de passagens do [BlazeDemo](https://blazedemo.com/), com o Apache JMeter.

## Fluxo testado

1. **Home Page** - `GET /` - pagina inicial, escolha de origem/destino
2. **Find Flights** - `POST /reserve.php` - lista de voos disponiveis (`fromPort`, `toPort`)
3. **Choose Flight** - `POST /purchase.php` - escolhe um voo e abre o formulario de compra
4. **Confirm Purchase** - `POST /confirmation.php` - envia os dados de pagamento e finaliza a compra

Cada requisicao tem uma `Response Assertion` validando um texto esperado na resposta, e a massa de
dados (origem, destino, voo, dados do passageiro e do cartao) vem do `dados-teste.csv`.

## Parametros de carga

| Parametro | Valor |
|---|---|
| Usuarios virtuais | 50 |
| Ramp-up | 3 minutos (180s) |
| Hold (execucao em carga plena) | 5 minutos (300s) |
| Ramp-down | 2 minutos (120s) |
| Duracao total | 10 minutos (600s) |

Para ter ramp-up/hold/ramp-down explicitos (o Thread Group padrao do JMeter so tem ramp-up +
duracao), o plano usa o plugin **Ultimate Thread Group** (`jpgc-casutg`, do JMeter Plugins
Manager). A programacao de carga (`spawn(50,0s,180s,300s,120s)`) e passada via parametro de linha
de comando `-Jthreads_schedule`, entao o arquivo `.jmx` funciona tanto pela GUI (apos instalar o
plugin) quanto no modo `--non-gui` usado na automacao.

## Arquivos

- `blazedemo-load-test.jmx` - plano de teste do JMeter
- `dados-teste.csv` - massa de dados (20 combinacoes de origem/destino/voo/passageiro/cartao)
- `.github/workflows/jmeter-load-test.yml` - executa o teste automaticamente no GitHub Actions
- `resultados/` - gerado automaticamente pelo workflow: `results.jtl`, `resumo.md` e o relatorio
  HTML completo fica disponivel como artefato da execucao (aba *Actions*)

## Como foi executado

O teste roda no GitHub Actions (nao precisei instalar o JMeter localmente): o workflow baixa o
Apache JMeter 5.6.3, instala o plugin Ultimate Thread Group via Plugins Manager, e executa

```
jmeter -n -t blazedemo-load-test.jmx -Jthreads_schedule="spawn(50,0s,180s,300s,120s)" \
  -l resultados/results.jtl -e -o resultados/report
```

Veja a aba **Actions** deste repositorio para o historico de execucoes e os resultados coletados.

## Rodar localmente (opcional)

```
jmeter -n -t blazedemo-load-test.jmx -Jthreads_schedule="spawn(50,0s,180s,300s,120s)" \
  -l results.jtl -e -o report
```

Requer o plugin **Ultimate Thread Group** instalado (JMeter Plugins Manager > Custom Thread Groups).
