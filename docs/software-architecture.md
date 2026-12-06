# Software de la GCS

El diseño separa la recepción serie (pyserial), el parser API y el decodificador de aplicación del modelo de datos y la interfaz PySide6. El modelo alimenta gráficos pyqtgraph con ventanas de 300 s. El checksum API y el CRC de aplicación protegen niveles distintos. Se cuentan paquetes válidos únicos y saltos de secuencia. El log crudo conserva bytes para reproducir sesiones y cada fila CSV se sincroniza en ambos destinos. La pantalla de la figura 8 contiene datos ficticios.



![Recepción, decodificación y salidas del software](../assets/figures/software.webp)

*Figura 7. Recepción, decodificación y salidas del software · PDR 2.0.*

![Prototipo de pantalla con datos ficticios](../assets/figures/gui.webp)

*Figura 8. Prototipo de pantalla con datos ficticios · PDR 2.0.*

Fuente: PDR 2.0, §11.
