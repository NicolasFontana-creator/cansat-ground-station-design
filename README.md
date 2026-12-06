# Diseño de Estación Terrena y Sistema de Comunicaciones para CanSat

[Español](README.md) · [English](README.en.md)

CanSat Universitario 2026–2027 · Universidad Tecnológica Nacional, Facultad Regional Paraná · CONAE. Revisión preliminar de diseño (PDR), rev. 2.0, 20 de noviembre de 2026.

El equipo de la UTN-FRP diseñó la misión. Nicolás Fontana estuvo a cargo de Ground Station & Communications: análisis RF, presupuesto de enlace, comparación de antenas y diseño de la estación terrena. El objetivo es recibir telemetría durante el descenso, registrar los datos y verificar los comandos enviados desde tierra.

La propuesta utiliza G1 fija, preferentemente a barlovento, a 800–1000 m de la rampa si el sitio lo permite. Con apogeo de 673 m, viento de 5 m/s y +10 dBm, el mínimo modelado sobre 24 direcciones es 9,9 dB a 800 m y 10,1 dB a 1000 m. A 200 m cae a −17,6 dB. El patch es una contingencia de emplazamiento: a 200 m su margen de 5,2 dB tampoco alcanza el umbral. Con deriva de 8 m/s, el modelo requiere 900 m para sostener 6 dB con G1 en todas las direcciones.

Quedan pendientes la identificación de los módulos reales, la potencia y el canal autorizados, la medición de adaptación con VNA, los ensayos de alcance y cobertura, la autonomía, la legibilidad al sol y las pruebas de telemetría y software. El PDR no aporta registros de vuelo ni mediciones de recepción.

![Patrones idealizados y margen mínimo según la distancia](assets/figures/margin.webp)

*Figura 4. Patrones idealizados y margen mínimo según la distancia · PDR 2.0.*

## Documentación técnica

- [Estación terrena y enlace bidireccional](docs/ground-station.md)
- [Presupuesto de enlace y geometría](docs/rf-link-budget.md)
- [Patrones, deriva y selección de antena](docs/antenna-analysis.md)
- [Telemetría y telecomandos](docs/telemetry.md)
- [Software de la GCS](docs/software-architecture.md)
- [Decisión preliminar y ensayos pendientes](docs/validation.md)
- [Requisitos](docs/requirements.md)
- [Fuentes y figuras](references/README.md)
