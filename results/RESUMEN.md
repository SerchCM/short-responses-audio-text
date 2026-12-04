# Resultados en el test oficial

## Tabla principal

| Modelo | macro-F1 | UAR | accuracy | semillas |
|---|---|---|---|---|
| Palabra → función más frecuente | 0,268 | 0,299 | 0,520 | — |
| Clase mayoritaria (continuer) | 0,124 | 0,200 | 0,450 | — |
| BERT: palabra + 3 previos | 0,463 ± 0,012 | 0,517 ± 0,008 | 0,494 ± 0,024 | 3 |
| BERT + WavLM ajustado (propuesta) | 0,535 ± 0,008 | 0,578 ± 0,011 | 0,553 ± 0,015 | 3 |

## Propuesta − línea base (bootstrap pareado por reuniones)

| Modelo | Frente a | Semilla | Modelo F1 | Referencia F1 | Diferencia | IC 95 % |
|---|---|---|---|---|---|---|
| BERT + WavLM ajustado (propuesta) | BERT: palabra + 3 previos | 1 | 0,526 | 0,461 | +0,065 | [+0,052; +0,076] |
| BERT + WavLM ajustado (propuesta) | BERT: palabra + 3 previos | 2 | 0,543 | 0,452 | +0,091 | [+0,075; +0,105] |
| BERT + WavLM ajustado (propuesta) | BERT: palabra + 3 previos | 3 | 0,535 | 0,476 | +0,059 | [+0,043; +0,076] |

## F1 por clase

| Modelo | continuer | acknowledge | accept | check | floor |
|---|---|---|---|---|---|
| BERT: palabra + 3 previos | 0.542 | 0.541 | 0.44 | 0.573 | 0.22 |
| BERT + WavLM ajustado (propuesta) | 0.613 | 0.548 | 0.513 | 0.731 | 0.268 |

## Macro-F1 por palabra

| palabra | n | BERT: palabra + 3 previos | BERT + WavLM ajustado (propuesta) |
|---|---|---|---|
| yeah | 1439 | 0.263 | 0.308 |
| right | 521 | 0.221 | 0.412 |
| okay | 380 | 0.181 | 0.203 |
| yep | 120 | 0.222 | 0.295 |
| yes | 35 | 0.242 | 0.283 |
| sure | 23 | 0.241 | 0.296 |

## Mejor época y tiempo de entrenamiento por corrida

| modelo | semilla | mejor_epoca | val_macro_f1 | test_macro_f1 | min_entrenamiento | dispositivo |
|---|---|---|---|---|---|---|
| texto | 1 | 4 | 0.4329 | 0.4608 | 10.5 | cuda |
| texto | 2 | 4 | 0.4372 | 0.452 | 10.5 | cuda |
| texto | 3 | 1 | 0.4399 | 0.4763 | 10.5 | cuda |
| fusion_ft | 1 | 3 | 0.509 | 0.526 | 19.0 | cuda |
| fusion_ft | 2 | 3 | 0.5194 | 0.5429 | 18.9 | cuda |
| fusion_ft | 3 | 4 | 0.5174 | 0.5351 | 18.9 | cuda |
