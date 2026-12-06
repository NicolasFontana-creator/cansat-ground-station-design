# Telemetría y telecomandos

La GCS se propone como coordinador Zigbee y el CanSat como router. Ambos Digi XBee-PRO ZB S2B intercambian unicast de 64 bits en modo API con UART de 3,3 V a 115200 baud. La solicitud 0x10 origina el envío; 0x90 entrega los datos al receptor. El estado local 0x8B informa el resultado de entrega de radio. APP_ACK devuelve identificador de solicitud y estado de ejecución. La telemetría posterior permite comprobar el efecto de la orden.


La configuración propuesta en XCTU usa AP=1, AO=0, coordinador API 21xx y router API 23xx. Debe comprobarse que NP admite 76 bytes en una sola carga. El PDR cita 84 bytes sin cifrado y 66 con cifrado para las condiciones analizadas.

| Bytes (trama v2) | Contenido |
|---|---|
| 0–15 | Versión, tipo, estado, flags, UTC, tiempo de misión y contador persistente |
| 16–41 | Presión, temperatura, altitud barométrica, aceleración, velocidades angulares, roll y pitch |
| 42–55 | Posición y altitud GNSS, fix y satélites |
| 56–73 | Batería, paneles solares y flags de cámara y eventos |
| 74–75 | CRC16-CCITT-FALSE de los bytes 0–73 |

La telemetría nominal es de 1 Hz. EVENT y MISSION_START señalizan eventos y comienzo de misión. Los estados propuestos son BOOT, LAUNCH_PAD, ASCENT, DESCENT_1, RELEASE, DESCENT_2 y LANDED. Los criterios de transición corresponden al firmware de vuelo.

Un comando sin APP_ACK tras 2 s se reintenta hasta tres veces con el mismo request_id. El receptor debe devolver el ACK previo sin repetir la acción. Para ALT_ZERO la GCS espera el bit de calibración y tres paquetes con |h| < 1 m. ATTITUDE_ZERO usa tres paquetes dentro de ±0,5° y su bit de confirmación. UTC_SYNC verifica la hora aplicada. Estas comprobaciones son especificaciones de diseño.




Fuente: PDR 2.0, §10, Anexo A.
