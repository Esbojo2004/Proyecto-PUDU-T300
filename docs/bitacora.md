# Bitácora de trabajo — Proyecto PUDU T300

La bitácora registra el avance real del proyecto. Añadir una nueva entrada al terminar cada sesión de trabajo utilizando la plantilla del final del documento.

---

## Estado actual del proyecto (15/12/2026)
- **Repositorio GitHub:** creado y sincronizado en `https://github.com/Esbojo2004/Proyecto-PUDU-T300` (rama `main`).
- **Documentación y planificación (Paso 4):** completadas (`docs/plan_desarrollo.md`, `docs/checklist.md`, `docs/bitacora.md`).
- **Entorno Python:** `Python 3.12.10` detectado en el equipo; pendiente crear el entorno virtual `.venv` e instalar `paho-mqtt`.
- **Interfaz gráfica:** maqueta conceptual definida en `SpecDriven_PUDU_T300.pdf` (Figura 1); pendiente programar `src/interfaz.py`.
- **Comunicación MQTT y VDA5050:** broker objetivo `10.10.70.180:1883` identificado y manual `VDA5050 Instruction Manual.pdf` analizado; pendiente confirmar los parámetros reales del robot antes de implementar y probar.
- **Control de plataforma:** acciones `pick` y `drop` identificadas en el manual VDA5050; pendiente validación oficial con el profesor/responsable del robot.

---

## Trabajo realizado hasta ahora

### Sesión 1 — 15/12/2026 (Organización y GitHub)
- Se revisó la estructura inicial del proyecto (`docs/`, `src/`, `tests/`, `README.md`, `requirements.txt`, `SpecDriven_PUDU_T300.pdf`, `VDA5050 Instruction Manual.pdf`).
- Se creó `.gitignore` adaptado a Python, entornos virtuales, Visual Studio Code y archivos temporales/credenciales.
- Se configuró Git (`user.name`, `user.email`), el remoto `origin` y se subió el commit inicial (`3ae6e2a`) a la rama `main` de `Proyecto-PUDU-T300`.

### Sesión 2 — 15/12/2026 (Paso 4: Planificación)
- Se analizó en detalle `SpecDriven_PUDU_T300.pdf` (requisitos RF01–RF07, criterios de aceptación y maqueta conceptual de la interfaz).
- Se analizó `VDA5050 Instruction Manual.pdf` (configuración `config.ini`, topics `order`, `instantActions`, `state`, `visualization`, `connection`, `factsheet`, estructura JSON de `state`, códigos de error `90004`–`90032` y acciones `pick`/`drop`).
- Se comprobó la versión de Python disponible en el equipo (`Python 3.12.10`).
- Se elaboró el plan de programación por fases en `docs/plan_desarrollo.md`, la lista de verificación en `docs/checklist.md` y esta bitácora.

---

## Tareas pendientes
1. Confirmar con el profesor/responsable los parámetros reales del PUDU T300:
   - Versión VDA5050 activa.
   - `manufacturer` y `serialNumber` reales.
   - Topics MQTT exactos configurados en `config.ini`.
   - Si el broker `10.10.70.180:1883` requiere usuario, contraseña o certificados.
   - Formato y condiciones de seguridad oficiales para `pick` (elevar) y `drop` (descender).
2. Ejecutar las **Fases 1 a 8** de programación según `docs/plan_desarrollo.md`:
   - Crear `.venv` e instalar `paho-mqtt`.
   - Programar `src/interfaz.py`, `src/mqtt_client.py`, `src/vda5050.py`, `src/robot_controller.py` y `src/main.py`.
   - Crear tests unitarios en `tests/` y validar la comunicación y los controles de forma segura.

---

## Problemas encontrados y bloqueos actuales
- **Parámetros reales del robot sin confirmar:** en `VDA5050 Instruction Manual.pdf` aparecen ejemplos con `majorVersion = V2.0.0` en `config.ini` y `"v1"` / `"1.0.23"` en los JSON de ejemplo, además de valores genéricos (`T300`, `001`, `robot/...`). Hasta confirmar los valores reales del laboratorio no se deben enviar órdenes al robot.
- **Imagen de la interfaz:** no existe un archivo suelto `interfaz.png` en la raíz del proyecto, aunque la maqueta conceptual sí está incluida como Figura 1 dentro de `SpecDriven_PUDU_T300.pdf`.

---

## Plantilla para próximas sesiones

```markdown
### Sesión N — DD/MM/AAAA
- **Objetivo:** ¿Qué se quería conseguir en esta sesión?
- **Trabajo realizado:** ¿Qué archivos, módulos o pruebas se crearon o modificaron?
- **Resultado:** ¿Qué funcionó y qué comprobaciones pasaron?
- **Problemas encontrados:** Describir errores, bloqueos o dudas técnicas.
- **Próximos pasos:** Tareas concretas para la siguiente sesión.
```
