# Plan de desarrollo — PUDU T300

## Objetivo
Construir por etapas una interfaz de escritorio en Python que permita supervisar el PUDU T300 mediante VDA5050/MQTT y, cuando se hayan confirmado las órdenes oficiales y las condiciones de seguridad, controlar la elevación y el descenso de la plataforma.

## Fases

### Fase 1. Preparación del proyecto
- [ ] Organizar los documentos y el manual en la carpeta del proyecto.
- [ ] Comprobar la versión de Python instalada.
- [ ] Crear un entorno virtual.
- [ ] Instalar las dependencias necesarias.
- [ ] Crear el repositorio Git y guardar la primera versión.

### Fase 2. Revisión de VDA5050 y datos del robot
- [ ] Identificar la versión VDA5050 utilizada por el robot.
- [ ] Confirmar `manufacturer` y `serialNumber`.
- [ ] Confirmar los topics MQTT exactos.
- [ ] Confirmar los requisitos de autenticación y red.
- [ ] Identificar los campos del mensaje de estado que contienen batería, modo, estado de órdenes y posición.
- [ ] Confirmar en documentación oficial la forma autorizada de solicitar elevación y descenso.

### Fase 3. Interfaz gráfica
- [ ] Crear la ventana principal en Python.
- [ ] Mostrar batería, modo de funcionamiento, estado de órdenes y coordenadas.
- [ ] Añadir botones visuales de elevar y descender.
- [ ] Mostrar claramente el estado de conexión.
- [ ] Mantener deshabilitados los controles hasta validar comunicación, permisos y seguridad.

### Fase 4. Comunicación MQTT
- [ ] Configurar el cliente MQTT con el broker `10.10.70.180` y puerto `1883`.
- [ ] Comprobar conectividad de red y acceso al broker.
- [ ] Suscribirse únicamente a los topics confirmados.
- [ ] Validar y procesar mensajes recibidos.
- [ ] Mostrar los datos válidos en la interfaz.
- [ ] Gestionar desconexiones y mensajes incorrectos.

### Fase 5. Funciones de control
- [ ] Revisar el procedimiento oficial de elevación y descenso.
- [ ] Confirmar las condiciones de seguridad con el responsable del robot.
- [ ] Implementar las órdenes autorizadas, con confirmación y tratamiento de errores.
- [ ] No ejecutar órdenes si el estado del robot o las condiciones de seguridad no son válidos.

### Fase 6. Pruebas y documentación
- [ ] Probar primero sin enviar órdenes al robot.
- [ ] Verificar la lectura de los datos.
- [ ] Realizar pruebas físicas únicamente con autorización y supervisión.
- [ ] Registrar resultados, incidencias y cambios.
- [ ] Actualizar la checklist, la bitácora y el README.

## Fuera del alcance actual
El mapa de navegación no forma parte de la interfaz solicitada actualmente.
