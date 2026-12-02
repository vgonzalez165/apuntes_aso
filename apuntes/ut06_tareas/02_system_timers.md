```
----------------- ADMINISTRACIÓN DE SISTEMAS INFORMÁTICOS EN RED ----------------
---------------------------------------------------------------------------------

Módulo:                     ADMINISTRACIÓN DE SISTEMAS OPERATIVOS
Profesor:                   Víctor J. González
Unidad de Trabajo:          UT06. Gestión de tareas
Apartado:                   2.- Programación de procesos con systemd timers
Resultados de aprendizaje:  RA3
```

# UT06: GESTIÓN DE TAREAS

## 2.- Programación de tareas con `systemd timers`

### 2.1.- Introducción

En las distribuciones Linux modernas basadas en `systemd` (como Ubuntu, Debian, RHEL o Fedora), los **systemd timers** (temporizadores) son la alternativa nativa y actual a `cron` y `anacron` para la programación de tareas periódicas.

Aunque `cron` sigue siendo muy utilizado por su sencillez, los temporizadores de `systemd` ofrecen ventajas importantes para la administración de sistemas:

- **Integración con `journald`:** toda la salida y los errores de cada ejecución se registran automáticamente en el log del sistema y pueden consultarse fácilmente con `journalctl`.
- **Control de dependencias:** permiten condicionar una tarea a que la red esté levantada, un disco esté montado o un servicio concreto esté activo.
- **Gestión de tareas perdidas:** si el equipo estaba apagado cuando tocaba ejecutar la tarea, pueden lanzarla automáticamente al arrancar (sin necesidad de instalar `anacron`).
- **Precisión y control de recursos:** permiten programar tareas con precisión de segundos (e incluso microsegundos) y limitar el uso de CPU o memoria mediante *cgroups*.
- **Pruebas sencillas:** al estar vinculados a un servicio, podemos lanzar la tarea manualmente en cualquier momento para probarla sin modificar la programación.


### 2.2.- Arquitectura: unidades `.timer` y `.service`

A diferencia de `cron`, donde todo se define en una única línea, en `systemd` cada tarea programada consta habitualmente de **dos archivos de unidad** con el mismo nombre base:

1. **Archivo `.service`:** Define **qué** se va a ejecutar (el comando o script, el usuario, el entorno, etc.).
2. **Archivo `.timer`:** Define **cuándo** se va a ejecutar el servicio asociado.

Las ubicaciones principales donde se guardan estas unidades son:

- `/etc/systemd/system/`: temporizadores del sistema creados por el administrador.
- `/usr/lib/systemd/system/` (o `/lib/systemd/system/`): temporizadores instalados por los paquetes del sistema (no deben modificarse directamente).
- `~/.config/systemd/user/`: temporizadores propios de un usuario normal.

### 2.3.- Tipos de temporizadores y sintaxis

Dentro de la sección `[Timer]` del archivo `.timer`, podemos definir dos tipos de planificación:

**Temporizadores monotónicos**

Se ejecutan trascurrido un tiempo relativo a un evento del sistema:

- `OnBootSec=`: Tiempo tras el arranque del sistema (ej. `OnBootSec=5min`).
- `OnUnitActiveSec=`: Tiempo tras la última vez que se activó la unidad (ej. `OnUnitActiveSec=1h`).
- `OnStartupSec=`: Tiempo tras el inicio del propio demonio `systemd`.

#### Temporizadores de tiempo real (*Realtime* / Calendario)

Se ejecutan en fechas y horas concretas mediante la directiva `OnCalendar=`, de forma muy similar a `cron`. Su formato estándar es:

```text
DíaSemana Año-Mes-Día Hora:Minuto:Segundo

```

Algunos ejemplos habituales de `OnCalendar=`:

* `*-*-* 04:00:00`: Todos los días a las 04:00:00.
* `Mon..Fri *-*-* 08:30:00`: De lunes a viernes a las 08:30:00.
* `*-*-01 00:00:00`: El día 1 de cada mes a medianoche.
* `*:0/15`: Cada 15 minutos.
* **Atajos predefinidos:** `minutely`, `hourly`, `daily`, `weekly`, `monthly`, `yearly`.

Para comprobar si una expresión de calendario es válida y ver cuándo serán las próximas ejecuciones, podemos usar la herramienta `systemd-analyze`:

```bash
vgonzalez@ubuntu:~$ systemd-analyze calendar "Mon..Fri *-*-* 08:30:00"
  Original form: Mon..Fri *-*-* 08:30:00
Normalized form: Mon..Fri *-*-* 08:30:00
    Next elapse: Tue 2026-12-01 08:30:00 CET
       (in UTC): Tue 2026-12-01 07:30:00 UTC
       From now: 20h left

```

#### Directivas útiles adicionales

* `Persistent=true`: Si el sistema estaba apagado en la última ejecución programada, la lanza en cuanto vuelve a encenderse.
* `RandomizedDelaySec=5m`: Añade un retraso aleatorio de hasta 5 minutos para evitar que muchas tareas arranquen exactamente en el mismo segundo y saturen el servidor.

### 2.4.- Creación de un temporizador paso a paso

Vamos a crear una tarea del sistema que limpie el archivo temporal `/tmp/log` cada 2 minutos (equivalente al ejemplo visto en `cron`).

**1. Crear el archivo de servicio (`/etc/systemd/system/limpiar-log.service`)**

```ini
[Unit]
Description=Elimina el fichero temporal /tmp/log si existe

[Service]
Type=oneshot
ExecStart=/bin/sh -c '[ -e /tmp/log ] && rm -f /tmp/log'

```

> **Nota:** `Type=oneshot` indica a `systemd` que es una tarea puntual que termina tras ejecutarse, no un demonio que deba quedarse corriendo en segundo plano. Además, este archivo no necesita sección `[Install]` porque será activado por el `.timer`.

**2. Crear el archivo temporizador (`/etc/systemd/system/limpiar-log.timer`)**

```ini
[Unit]
Description=Ejecuta la limpieza de /tmp/log cada 2 minutos

[Timer]
OnCalendar=*:0/2
Persistent=true

[Install]
WantedBy=timers.target

```

**3. Recargar `systemd` y activar el temporizador**

Cada vez que creamos o modificamos archivos de unidad, debemos recargar la configuración de `systemd` y habilitar el `.timer` (no el `.service`):

```bash
victor@SERVER:~$ sudo systemctl daemon-reload
victor@SERVER:~$ sudo systemctl enable --now limpiar-log.timer
Created symlink /etc/systemd/system/timers.target.wants/limpiar-log.timer → /etc/systemd/system/limpiar-log.timer.

```

### 2.5.- Gestión, monitorización y logs

Para administrar los temporizadores utilizamos `systemctl` y `journalctl`:

* **Listar todos los temporizadores activos** (incluyendo cuándo fue la última ejecución y cuánto falta para la siguiente):

```bash
victor@SERVER:~$ systemctl list-timers --all
NEXT                         LEFT          LAST                         PASSED       UNIT                ACTIVATES
Mon 2026-11-30 12:30:00 CET  1min 12s left Mon 2026-11-30 12:28:00 CET  47s ago      limpiar-log.timer   limpiar-log.service
Tue 2026-12-01 00:00:00 CET  11h left      Mon 2026-11-30 00:00:01 CET  12h ago      logrotate.timer     logrotate.service

```

* **Comprobar el estado del temporizador o del servicio:**
```bash
systemctl status limpiar-log.timer
systemctl status limpiar-log.service

```


* **Probar la tarea manualmente sin esperar al temporizador:**
```bash
sudo systemctl start limpiar-log.service

```


* **Consultar el registro de ejecuciones y posibles errores:**
```bash
journalctl -u limpiar-log.service

```


* **Detener y deshabilitar un temporizador:**
```bash
sudo systemctl disable --now limpiar-log.timer

```



### 2.6.- Temporizadores de usuario

Al igual que con `crontab -e`, los usuarios sin privilegios de administrador pueden crear sus propios temporizadores guardando los archivos `.service` y `.timer` en `~/.config/systemd/user/` y gestionándolos con el modificador `--user`:

```bash
vgonzalez@ubuntu:~$ systemctl --user daemon-reload
vgonzalez@ubuntu:~$ systemctl --user enable --now mi-tarea.timer
vgonzalez@ubuntu:~$ systemctl --user list-timers

```

Por defecto, los temporizadores de usuario solo se ejecutan mientras el usuario tiene una sesión abierta. Si se necesita que funcionen aunque el usuario no esté conectado, el administrador debe habilitar el *lingering*:

```bash
sudo loginctl enable-linger vgonzalez

```

### 2.7.- Comparativa rápida: `cron` vs `systemd timers`

| Característica | `cron` | `systemd timers` |
| --- | --- | --- |
| **Configuración** | Una sola línea en `crontab`. | Dos archivos (`.service` y `.timer`). |
| **Precisión** | Mínimo 1 minuto. | Segundos o microsegundos. |
| **Registro (Logs)** | Envío por correo local o redirección manual. | Integrado en `journalctl`. |
| **Tareas perdidas (equipo apagado)** | Requiere `anacron`. | Nativo con `Persistent=true`. |
| **Dependencias** | No soporta dependencias de red/servicios. | Control completo (`After=`, `Requires=`). |
| **Ejecución manual de prueba** | Hay que copiar y ejecutar el comando aparte. | `systemctl start tarea.service`. |

---

---

[Volver al índice de la unidad](index.md)

[suspicious link removed]