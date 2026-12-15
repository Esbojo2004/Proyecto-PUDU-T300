# Checklist — Proyecto PUDU T300

Marca cada tarea cuando esté completada y comprobada.

## Documentación, organización y GitHub (Pasos previos y Paso 4)
- [x] Documento Spec-Driven (`SpecDriven_PUDU_T300.pdf`) guardado en el proyecto.
- [x] Maqueta conceptual de la interfaz revisada (incluida como Figura 1 en `SpecDriven_PUDU_T300.pdf`).
- [x] Manual oficial (`VDA5050 Instruction Manual.pdf`) guardado en el proyecto.
- [x] Estructura base del proyecto (`docs/`, `src/`, `tests/`, `README.md`, `requirements.txt`, `.gitignore`) creada.
- [x] Repositorio GitHub (`Proyecto-PUDU-T300`) creado y versión inicial subida a `main`.
- [x] Plan de desarrollo (`docs/plan_desarrollo.md`), checklist (`docs/checklist.md`) y bitácora (`docs/bitacora.md`) actualizados.
- [ ] *(Opcional)* Guardar archivo independiente `interfaz.png` si se necesita fuera del PDF.

## Validación técnica y seguridad (antes de conectar/enviar órdenes)
- [ ] Confirmar versión VDA5050 activa en el robot (`V2.0.0` vs `v1`/`1.0.23` del manual).
- [ ] Confirmar `manufacturer` y `serialNumber` reales configurados en `config.ini` del robot.
- [ ] Confirmar topics MQTT exactos (`state`, `visualization`, `connection`, `factsheet`, `order`, `instantActions`).
- [ ] Confirmar si el broker `10.10.70.180:1883` requiere usuario, contraseña o certificados.
- [ ] Validar estructura real de los mensajes JSON emitidos por el PUDU T300.
- [ ] Confirmar procedimiento oficial de elevación (`pick`) y descenso (`drop`), `blockingType` y condiciones físicas de seguridad con el profesor/responsable.

## Fase 1. Preparar el entorno Python
- [x] Python instalado y versión comprobada (`Python 3.12.10`).
- [ ] Crear entorno virtual (`.venv`).
- [ ] Activar entorno virtual e instalar dependencias de `requirements.txt` (`paho-mqtt`).
- [ ] Verificar importación de `tkinter` y `paho.mqtt.client`.

## Fase 2. Crear la interfaz gráfica
- [ ] Implementar `src/interfaz.py` con Tkinter según la maqueta (sin mapa de navegación).
- [ ] Mostrar cabecera con título e indicador de estado MQTT (`Desconectado` inicial).
- [ ] Mostrar las 4 tarjetas: Batería (`-- %`), Modo (`Sin datos`), Órdenes (`Sin datos`) y Posición (`X: -- | Y: --`).
- [ ] Añadir sección `CONTROL DE PLATAFORMA` con botones `ELEVAR` y `DESCENDER` deshabilitados por defecto.
- [ ] Añadir barra informativa y pie con broker `10.10.70.180`, puerto `1883` y protocolo `VDA5050 / MQTT`.

## Fase 3. Preparar el cliente MQTT
- [ ] Implementar `src/mqtt_client.py` con `paho-mqtt` para `10.10.70.180:1883`.
- [ ] Configurar callbacks (`on_connect`, `on_disconnect`, `on_message`) y soporte opcional de credenciales.
- [ ] Implementar paso seguro de mensajes hacia la interfaz Tkinter sin bloquear la UI.
- [ ] Probar el cliente MQTT con mocks y gestión de desconexiones.

## Fase 4. Establecer comunicación con el broker
- [ ] Comprobar conectividad de red con `10.10.70.180` y puerto `1883`.
- [ ] Suscribirse en modo solo lectura a los topics confirmados.
- [ ] Actualizar en vivo el indicador `MQTT • Conectado` / `Desconectado` en la interfaz.

## Fase 5. Interpretar los mensajes VDA5050
- [ ] Implementar `src/vda5050.py` para parsear `state`, `visualization`, `connection` y `factsheet`.
- [ ] Extraer de forma segura `batteryState`, `operatingMode`, `orderId`/`actionStates`, `agvPosition`, `forkState` y `errors`.
- [ ] Gestionar JSON inválidos, campos nulos o claves ausentes sin cerrar la aplicación.
- [ ] Crear tests unitarios en `tests/` con los ejemplos del manual VDA5050.

## Fase 6. Mostrar los datos del robot
- [ ] Integrar `src/main.py`, `src/robot_controller.py` y `src/interfaz.py` para refrescar los 4 indicadores.
- [ ] Mostrar estado de carga, errores VDA5050 (`90004`–`90032`) y avisos al operador.
- [ ] Verificar en vivo (solo lectura) que los valores mostrados coinciden con los datos reales del robot.

## Fase 7. Implementar los controles de plataforma
- [ ] Implementar construcción de mensajes oficiales `pick` (elevar) y `drop` (descender) en `src/vda5050.py`.
- [ ] Implementar validaciones de seguridad y confirmación previa en `src/robot_controller.py`.
- [ ] Habilitar botones únicamente con conexión validada y condiciones seguras.
- [ ] *(Ampliación futura)* Diseñar movimiento entre puntos (`order` con `nodes`/`edges`) y funciones de carga/descarga.

## Fase 8. Realizar pruebas y documentar resultados
- [ ] Ejecutar pruebas unitarias de `tests/` y verificar que todas pasan.
- [ ] Probar desconexiones del broker y mensajes erróneos.
- [ ] Realizar pruebas controladas con el robot real bajo autorización y supervisión.
- [ ] Actualizar `docs/bitacora.md`, `docs/checklist.md` y `README.md` con los resultados finales.

## Incidencias y observaciones
- **Bloqueo actual para programación de comunicación y control:** pendiente confirmar con el profesor los parámetros reales del robot (`version`, `manufacturer`, `serialNumber`, topics MQTT, credenciales y condiciones de seguridad para `pick`/`drop`).
