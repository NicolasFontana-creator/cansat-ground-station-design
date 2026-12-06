# Patrones, deriva y selección de antena

La antena de vuelo TE ANT-2.4-CW-RAH tiene 1,6 dBi de ganancia nominal. G1 es una omni vertical de 2 dBi; G2, un monopolo de cuarto de onda con cuatro radiales de unos 30,6 mm y 2 dBi supuestos. Ambos cubren 360° en azimut. El patch fijo G3 supone 8 dBi, polarización lineal y haz de 70° a media potencia. A 600 m de altura y 200 m horizontales, la elevación es 71,6°: el modelo de G1 pierde unos 10 dB en cada extremo. Acercar la estación puede reducir el margen.


La potencia relativa de G1 y de la antena de vuelo sigue $\cos^2\varepsilon$. Para G2 se usa el patrón de monopolo ideal y para G3 un haz frontal $\cos^{3.47}\theta$, con orientación fija por emplazamiento. El ángulo fuera de eje satisface $\cos\theta=\sin\varepsilon\sin\varepsilon_0+\cos\varepsilon\cos\varepsilon_0\cos(Az-Az_0)$. Los patrones tienen un piso de −20 dB relativo al pico. Se excluyen multitrayecto, bloqueo por terreno o fuselaje y despolarización por balanceo.

| Criterio | Peso | G1 | G2 | G3 |
|---|---:|---:|---:|---:|
| Margen mínimo | 20 % | 3 | 3 | 5 |
| Robustez frente a deriva lateral | 25 % | 5 | 5 | 2 |
| Sensibilidad a elevación | 10 % | 2 | 2 | 4 |
| Flexibilidad de emplazamiento | 10 % | 2 | 2 | 5 |
| Operación sin seguimiento | 15 % | 5 | 5 | 4 |
| Operación y polarización | 10 % | 5 | 4 | 3 |
| Disponibilidad y costo | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado / 5** | **100 %** | **4,00** | **3,80** | **3,60** |

Con 673 m de apogeo, 5 m/s y +10 dBm, a 800 m los márgenes mínimos son 9,9 / 9,1 / 17,0 dB (G1/G2/G3). El mayor margen del patch exige acertar el azimut: 520 m de deriva lateral cambian la visual unos 69° desde 200 m y 33° desde 800 m. Su semiancho a media potencia es 35°. El resultado depende del patrón real del modelo que se adquiera.


![Patrones idealizados y margen mínimo según la distancia](../assets/figures/margin.webp)

*Figura 4. Patrones idealizados y margen mínimo según la distancia · PDR 2.0.*

![Margen según el rumbo de la deriva a 200 y 800 m](../assets/figures/drift.webp)

*Figura 5. Margen según el rumbo de la deriva a 200 y 800 m · PDR 2.0.*

Fuente: PDR 2.0, §§7–9.
