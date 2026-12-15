# Plan de desarrollo — Proyecto PUDU T300

## 1. Objetivo del proyecto
Desarrollar una aplicación de escritorio en **Python** (entorno **Windows**) para supervisar en tiempo real el robot móvil autónomo **PUDU T300** mediante el protocolo **VDA5050** sobre **MQTT** (broker `10.10.70.180`, puerto `1883`), y disponer de controles autorizados para **elevar** y **descender** su plataforma.

### Alcance funcional
- **Supervisión principal:**
  - Estado de conexión con el broker MQTT (`Conectado` / `Desconectado`) y estado de enlace del robot (`connectionState`).
  - Nivel de batería (`%`).
  - Modo de funcionamiento (`MANUAL` / automático).
  - Estado de ejecución de órdenes (`orderId`, `actionStates`, estado pausado/en marcha, errores).
  - Coordenadas actuales del robot (`X`, `Y` y orientación `theta` si procede).
- **Control de plataforma:**
  - Botón **ELEVAR** y botón **DESCENDER**, deshabilitados por defecto hasta confirmar la comunicación, los parámetros reales del robot y las condiciones de seguridad.
- **Funcionalidades adicionales (ampliaciones posteriores):**
  - Movimiento entre puntos (`order` con `nodes` y `edges`).
  - Operaciones de carga y descarga.
- **Fuera del alcance:**
  - **No se incluirá ningún mapa de navegación** en la interfaz.

---

## 2. Arquitectura del programa
La aplicación seguirá una arquitectura modular dentro de `src/` para separar la interfaz gráfica, la comunicación MQTT, el protocolo VDA5050 y la lógica de control:

- `src/main.py`: punto de entrada de la aplicación. Inicializa la configuración, el cliente MQTT, el controlador del robot y la ventana principal de la interfaz.
- `src/interfaz.py`: interfaz gráfica de escritorio en **Tkinter** basada en la maqueta conceptual de `SpecDriven_PUDU_T300.pdf` (cabecera con estado MQTT, 4 tarjetas de supervisión —Batería, Modo, Órdenes, Posición—, sección de Control de Plataforma con botones `ELEVAR` / `DESCENDER`, barra de avisos y pie con datos del broker).
- `src/mqtt_client.py`: encapsula la conexión al broker `10.10.70.180:1883` con `paho-mqtt`, gestión de callbacks (`on_connect`, `on_disconnect`, `on_message`), reconexión y publicación/suscripción segura de mensajes.
- `src/vda5050.py`: módulo de parseo, validación y construcción de mensajes JSON según el protocolo VDA5050 y el manual `VDA5050 Instruction Manual.pdf` (extracción de `batteryState`, `operatingMode`, `orderId`/`actionStates`, `agvPosition`, `forkState`, `errors`, y construcción de `instantActions`/`order`).
- `src/robot_controller.py`: coordina el estado actual del robot, verifica condiciones previas de seguridad (conexión activa, modo válido, ausencia de carga si aplica, ausencia de errores bloqueantes) y autoriza o bloquea el envío de órdenes hacia la plataforma.

Los tests unitarios y de integración sin robot físico se ubicarán en `tests/`.

---

## 3. Tecnologías necesarias
- **Lenguaje:** Python 3 (versión detectada en el equipo: `Python 3.12.10`).
- **Entorno virtual:** `venv` (aislado dentro del proyecto, excluido en `.gitignore`).
- **Interfaz gráfica:** `tkinter` (incluido en la biblioteca estándar de Python).
- **Comunicación MQTT:** `paho-mqtt` (definida en `requirements.txt`).
- **Protocolo de datos:** VDA5050 sobre mensajes JSON (`json` de la biblioteca estándar).
- **Pruebas:** `unittest` (estándar) o `pytest` para validar el parseo VDA5050 y la lógica de control sin necesidad de conectar al robot real.
- **Control de versiones:** Git y GitHub (`Proyecto-PUDU-T300`).

---

## 4. Datos técnicos pendientes de confirmar (Seguridad)
Aunque `VDA5050 Instruction Manual.pdf` describe una configuración de ejemplo (`config.ini` en `/sdcard/pudu/vda`), **no se debe asumir ningún parámetro ni enviar órdenes al robot** hasta confirmar con el profesor o responsable del robot:

1. **Versión VDA5050:** el manual muestra `majorVersion = V2.0.0` en `config.ini` y `"v1"` / `"1.0.23"` en ejemplos JSON; hay que confirmar la versión exacta activa en el T300 del laboratorio.
2. **Identificadores del robot:** confirmar `manufacturer` y `serialNumber` reales (el manual usa `T300` y `001` como ejemplo).
3. **Topics MQTT exactos:** confirmar los nombres reales configurados en `config.ini` para `state`, `visualization`, `connection`, `factsheet`, `order` e `instantActions` (el manual muestra `robot/state`, `robot/instantActions`, etc. como ejemplo).
4. **Autenticación y red:** confirmar si el broker `10.10.70.180:1883` requiere `username`, `password` o certificados, y confirmar la conectividad desde el equipo de desarrollo.
5. **Estructura exacta de mensajes:** validar en tiempo real qué campos envía el T300 en `state` y `visualization` (por ejemplo `batteryState.batteryCharge`, `operatingMode`, `orderId`, `actionStates`, `agvPosition.x`, `agvPosition.y`, `forkState.forkHeight`).
6. **Comandos oficiales de elevación y descenso:** el manual documenta `actionType: "pick"` (elevar) y `actionType: "drop"` (descender), disponibles en `order` e `instantActions`. Debe confirmarse con el profesor qué formato exacto se usará, qué `blockingType` corresponde y qué condiciones de seguridad físicas deben cumplirse antes de ejecutarlos.

---

## 5. Fases de desarrollo ordenadas

### Fase 1. Preparar el entorno Python
- **Qué se programará / configurará:**
  - Comprobación de Python 3.12 en Windows, creación del entorno virtual (`.venv`), activación e instalación de dependencias desde `requirements.txt` (`paho-mqtt`).
  - Verificación de la estructura base de carpetas (`src/`, `tests/`, `docs/`).
- **Cómo se comprobará que funciona:**
  - Ejecutar `python --version`, activar `.venv`, instalar `requirements.txt` sin errores y verificar `python -c "import paho.mqtt.client, tkinter; print('OK')"`.

### Fase 2. Crear la interfaz gráfica
- **Qué se programará:**
  - `src/interfaz.py` con Tkinter replicando la maqueta de `SpecDriven_PUDU_T300.pdf`:
    - Cabecera con título `PUDU T300 • CONTROL` e indicador `MQTT • Desconectado`.
    - 4 tarjetas de datos con valores iniciales seguros (`-- %`, `Sin datos`, `Sin datos`, `X: -- | Y: --`).
    - Sección `CONTROL DE PLATAFORMA` con botones `ELEVAR` y `DESCENDER` deshabilitados inicialmente.
    - Mensaje informativo de estado/seguridad y pie con `Broker: 10.10.70.180 • Puerto: 1883 • Protocolo: VDA5050 / MQTT`.
  - Sin mapa de navegación.
- **Cómo se comprobará que funciona:**
  - Lanzar `src/interfaz.py` y comprobar visualmente que la ventana abre correctamente, es legible, muestra los indicadores en estado inicial y mantiene bloqueados los botones de control.

### Fase 3. Preparar el cliente MQTT
- **Qué se programará:**
  - `src/mqtt_client.py` usando `paho-mqtt` configurado para `10.10.70.180:1883` (y soporte opcional de usuario/contraseña si se confirma).
  - Gestión de eventos de conexión, desconexión, errores de red y cola segura para comunicar mensajes hacia la interfaz Tkinter sin bloquear el hilo gráfico.
- **Cómo se comprobará que funciona:**
  - Pruebas unitarias con mocks de `paho-mqtt` y verificación de manejo de excepciones/desconexiones sin que la aplicación se bloquee.

### Fase 4. Establecer comunicación con el broker
- **Qué se programará:**
  - Integración del cliente MQTT con la red real del laboratorio (`10.10.70.180:1883`) y suscripción exclusivamente de solo lectura a los topics confirmados (`state`, `visualization`, `connection`, `factsheet`).
  - Actualización automática del indicador `MQTT • Conectado` / `Desconectado` en la interfaz.
- **Cómo se comprobará que funciona:**
  - Conectar con el broker real (o un broker local de pruebas si aún no hay acceso al laboratorio), verificar el cambio de estado en la interfaz y comprobar la recepción de payloads en consola/log.

### Fase 5. Interpretar los mensajes VDA5050
- **Qué se programará:**
  - `src/vda5050.py` para decodificar los JSON recibidos y extraer de forma segura (con validación de claves y tipos):
    - Batería (`batteryState.batteryCharge`, `charging`).
    - Modo (`operatingMode`).
    - Estado de órdenes (`orderId`, `actionStates`, `paused`, `driving`, `errors`).
    - Posición (`agvPosition.x`, `agvPosition.y`, `agvPosition.theta`).
    - Estado de plataforma (`forkState.forkHeight`).
  - Tolerancia ante campos nulos, ausentes o JSON malformados.
- **Cómo se comprobará que funciona:**
  - Tests unitarios en `tests/` usando los JSON de ejemplo del `VDA5050 Instruction Manual.pdf` (páginas 13, 16, 17 y 18) y casos con datos incompletos o erróneos.

### Fase 6. Mostrar los datos del robot
- **Qué se programará:**
  - Conexión entre `vda5050.py`, `robot_controller.py` e `interfaz.py` para refrescar en tiempo real las 4 tarjetas principales y mostrar avisos o errores VDA5050 (`errors`, códigos `90004`–`90032`).
- **Cómo se comprobará que funciona:**
  - Publicar mensajes de prueba (o recibir datos reales en modo solo lectura del PUDU T300) y comprobar que batería, modo, órdenes y coordenadas se actualizan fielmente en la ventana.

### Fase 7. Implementar los controles de plataforma según el procedimiento oficial
- **Qué se programará:**
  - En `src/vda5050.py` y `src/robot_controller.py`: construcción de las órdenes oficiales de elevación (`pick`) y descenso (`drop`) con `headerId`, `timestamp`, `version`, `manufacturer`, `serialNumber` y `actionId` únicos, según lo confirmado con el profesor.
  - Reglas de seguridad: confirmación previa del operador, habilitación de botones solo con conexión MQTT válida y modo compatible, bloqueo si hay carga eléctrica/charging o error activo, y feedback visual del resultado.
  - *(Ampliación futura tras validar plataforma)*: diseño de órdenes de movimiento entre puntos (`order` con `nodes`/`edges`) y ciclos de carga/descarga.
- **Cómo se comprobará que funciona:**
  - Primero mediante tests unitarios inspeccionando el JSON generado y verificando los bloqueos de seguridad sin enviar nada al robot; después, pruebas supervisadas con el robot real en entorno controlado.

### Fase 8. Realizar pruebas y documentar resultados
- **Qué se programará / ejecutará:**
  - Batería completa de pruebas: interfaz, desconexiones de red, JSON inválidos, supervisión en vivo y pruebas controladas de plataforma (con autorización).
  - Registro detallado de incidencias, capturas/resultados y actualización final de `docs/checklist.md`, `docs/bitacora.md` y `README.md`.
- **Cómo se comprobará que funciona:**
  - Todos los tests en `tests/` pasan sin errores, la checklist queda verificada y la bitácora documenta los resultados obtenidos con el robot.
