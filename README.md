# Proyecto PUDU T300

## Objetivo
Desarrollar una aplicación en Python para supervisar el robot móvil PUDU T300 mediante VDA5050 y MQTT, y disponer de controles autorizados para elevar y descender su plataforma.

## Contenido
- `SpecDriven_PUDU_T300.pdf`: especificación inicial del proyecto y maqueta conceptual de la interfaz (Figura 1).
- `VDA5050 Instruction Manual.pdf`: manual oficial para consultar el protocolo VDA5050 en el PUDU T300.
- `docs/`: [plan_desarrollo.md](docs/plan_desarrollo.md), [checklist.md](docs/checklist.md) y [bitacora.md](docs/bitacora.md).
- `src/`: código fuente de la aplicación (se completará durante el desarrollo).
- `tests/`: pruebas del proyecto.

## Datos de comunicación conocidos
- Broker MQTT: `10.10.70.180`
- Puerto: `1883`
- Protocolo previsto: VDA5050 sobre MQTT.

**Importante:** `10.10.70.180` es la dirección del broker indicada para el proyecto; no debe asumirse que sea la dirección IP del robot.

## Pendiente antes de implementar la comunicación
Confirmar con el profesor o responsable del robot:
- Versión VDA5050 admitida por el T300.
- `manufacturer` y `serialNumber` que deben usarse.
- Topics MQTT exactos de publicación y suscripción.
- Si se requiere usuario, contraseña o certificados.
- Estructura de los mensajes de estado.
- Acción oficial y condiciones de seguridad para elevar y descender la plataforma.

No se deben inventar topics ni enviar órdenes de movimiento o elevación hasta confirmar la documentación y validar el procedimiento con el responsable del robot.
