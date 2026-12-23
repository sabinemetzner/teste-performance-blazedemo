# Resumo do Teste de Carga - BlazeDemo

Parametros: 50 usuarios virtuais | ramp-up 3min | hold 5min | ramp-down 2min

| Requisicao | Amostras | Erros % | Media (ms) | Min (ms) | Max (ms) | p90 (ms) | Throughput (req/s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| 03 - Choose Flight (purchase.php) | 2587 | 0.00 | 166 | 123 | 890 | 196 | 4.40 |
| 01 - Home Page | 2608 | 0.00 | 183 | 140 | 730 | 214 | 4.39 |
| 02 - Find Flights (reserve.php) | 2598 | 0.00 | 162 | 117 | 817 | 192 | 4.43 |
| 04 - Confirm Purchase (confirmation.php) | 2572 | 0.00 | 167 | 122 | 627 | 202 | 4.39 |
| **Total** | 10365 | 0.00 | 169 | 117 | 890 | 203 | 17.45 |
