# Presupuesto de enlace y geometría

El modelo usa 2450 MHz, 0,4 dB de pérdidas en conectores, sensibilidad de −102 dBm y potencias alternativas de +10 y +18 dBm según la variante S2B. Con equipos distintos limita el sentido de transmisión de menor potencia. La pérdida de espacio libre usa la distancia oblicua; la elevación depende de la altura y de la separación horizontal. El margen mínimo de diseño es 6 dB y el objetivo es 10 dB.


$$R_{\rm km}=\sqrt{h^2+d^2}/1000,\qquad \varepsilon=\arctan(h/d)$$

Para altura $h$ y separación horizontal $d$ en metros:

$$L_{\rm FS}[\mathrm{dB}]=32.44+20\log_{10}(f_{\rm MHz})+20\log_{10}(R_{\rm km})$$

$$P_{\rm RX}[\mathrm{dBm}]=P_{\rm TX}+G_{\rm TX}(\varepsilon)+G_{\rm RX}(\varepsilon,Az)-L_{\rm FS}-L,\qquad M[\mathrm{dB}]=P_{\rm RX}-S$$

Las ganancias se expresan en dBi, las pérdidas en dB y la sensibilidad $S$ en dBm. Referencia MATLAB R2022b del equipo, sin deriva, a 600 m de altura (PDR p. 12):

| Separación | Elevación | G1 a +18 dBm | G1 a +10 dBm |
|---:|---:|---:|---:|
| 200 m | 71,6° | 6,96 dB | −1,04 dB |
| 500 m | 50,2° | 17,38 dB | 9,38 dB |
| 1000 m | 31,0° | 18,97 dB | 10,97 dB |
| 1200 m | 26,6° | 18,49 dB | 10,49 dB |

La envolvente amplía la referencia a apogeos de 600 y 673 m, separaciones de 150–1600 m y vientos de 0, 3, 5 y 8 m/s en 24 direcciones. El descenso cambia de 15 a 5 m/s al alcanzar el 80 % del apogeo. Se evalúa una posición por segundo. El porcentaje de posiciones con margen suficiente es una métrica de simulación. No mide recepción de paquetes. El PDR deja pendiente reproducir la envolvente en el script MATLAB del equipo (§14, pendiente 11).


![Separación horizontal, elevación y trayectoria de descenso](../assets/figures/geometry.webp)

*Figura 3. Separación horizontal, elevación y trayectoria de descenso · PDR 2.0.*

Fuente: PDR 2.0, §6, Anexo B.
