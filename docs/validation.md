# Decisión preliminar y ensayos pendientes

La propuesta utiliza G1 fija, preferentemente a barlovento, a 800–1000 m de la rampa si el sitio lo permite. Con apogeo de 673 m, viento de 5 m/s y +10 dBm, el mínimo modelado sobre 24 direcciones es 9,9 dB a 800 m y 10,1 dB a 1000 m. A 200 m cae a −17,6 dB. El patch es una contingencia de emplazamiento: a 200 m su margen de 5,2 dB tampoco alcanza el umbral. Con deriva de 8 m/s, el modelo requiere 900 m para sostener 6 dB con G1 en todas las direcciones.


| Ensayo propuesto | Criterio o evidencia requerida |
|---|---|
| T1–T2 | Identificar variante y potencia por etiqueta/XCTU. Comprobar NP ≥76 B. |
| T3–T5 | Parser con 10 000 tramas, 5 % corruptas. En banco: 1 h a 1 Hz, PRR ≥99 % y latencia <200 ms. Veinte envíos por comando, sin acciones duplicadas. |
| T6–T8 | Desconexión del respaldo y corte de energía. Autonomía objetivo ≥3 h con brillo máximo (G9 exige 2 h). Legibilidad exterior a 1 m. |
| T9–T11 | Adaptación con VNA y S11 ≤−10 dB en 2400–2483,5 MHz. Alcance a 500, 1000 y 1500 m, RSSI dentro de ±6 dB del modelo. En el sitio: margen ≥6 dB y PRR ≥99 %. |
| T12–T13 | Continuidad de contador y calibraciones tras reset; ensayo integrado con eventos, comandos y registros. |

También quedan pendientes la potencia permitida y el canal, el emplazamiento autorizado, las hojas de datos de las antenas definitivas, el patrón en el CanSat cerrado, el control de flujo UART, el acuerdo de trama y estados con el equipo de vuelo y la reproducción de la envolvente extendida. No hay registros de alcance, autonomía, operación en vuelo ni aceptación institucional adjuntos.




Fuente: PDR 2.0, §§12–14.
