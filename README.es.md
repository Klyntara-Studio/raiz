# Raíz

[🇺🇸 English](README.md) | 🇪🇸 **Español**

Explorador de archivos con acceso **root** para LG webOS, al estilo de ZArchiver en Android: navegar, abrir y editar, copiar, mover, eliminar, cambiar permisos, comprimir/extraer y buscar — todo desde el control remoto, con mouse/Magic Remote o con teclado.

De [Klyntara Studio](https://github.com/Klyntara-Studio).

> ⚠️ **Estado: experimental, de un solo desarrollador.** Esta app modifica archivos del sistema con permisos de root en una TV rooteada de forma no oficial. Úsala bajo tu propio riesgo: un cambio de permisos o un borrado en la carpeta equivocada puede dejar tu TV sin arrancar. No hay soporte oficial, ni de LG ni de webOS, ni de este repositorio.
>
> Este repositorio publica **documentación, imágenes y la app ya empaquetada** (`.ipk`, con el código JS ofuscado). El código fuente no es público.

## ⚠️ Solo probado en este dispositivo

| | |
|---|---|
| **Modelo** | LG 60UP7750PSB |
| **webOS** | 6.0 (firmware 03.53.46) |
| **Método de root** | Exploit [SlopBro](https://github.com/webosbrew/) |
| **Homebrew Channel** | instalado y funcionando |

No se ha probado en otros modelos, versiones de firmware ni métodos de root (RootMyTV, otros exploits). La arquitectura de carpetas, los puntos de montaje y las rutas protegidas pueden variar entre versiones de webOS. Si lo pruebas en otro equipo, abre un issue contando qué tal te fue — ayuda a saber qué tan portable es esto.

## Capturas

| | |
|---|---|
| ![Explorador de archivos](docs/screenshots/explorer.png) | ![Menú de acciones](docs/screenshots/context-menu.png) |
| ![Editor de texto](docs/screenshots/editor.png) | ![Permisos y propietario](docs/screenshots/permissions.png) |
| ![Instalando un .ipk](docs/screenshots/installipk.png) | ![Visor de imágenes](docs/screenshots/view.png) |

## Qué hace

- **Archivos:** explorar, copiar, mover, eliminar y renombrar, con selección múltiple, progreso en vivo, cancelar, y manejo de conflictos (reemplazar / conservar ambos / omitir).
- **Edición:** editor de texto con guardado seguro (conserva permisos, salto de línea CRLF/LF y codificación Latin-1/UTF-8), visor de imágenes, reproductor de audio/video y visor hexadecimal para binarios.
- **Extra:** permisos y propietario (con aplicación recursiva), comprimir/extraer (zip, tar, tar.gz/bz2/xz), búsqueda con comodines `*`/`?`, y propiedades con tamaño calculado de carpetas.
- **Montajes de solo lectura:** si el sistema de archivos raíz está protegido contra escritura, la app ofrece remontarlo en lectura/escritura al vuelo.
- **Instalar paquetes:** desde el propio explorador puedes seleccionar un `.ipk`/`.deb` y elegir entre tres modos:
  - **Verificado** — pasa por el instalador real de webOS en modo developer (lo mismo que usan `ares-install` y Homebrew Channel). Registra la app correctamente en el launcher sin pasos extra.
  - **Forzado** — lo instala el demonio (que ya corre como root) con `opkg`/`ipkg` directamente. En TVs con `/` de solo lectura (habitual en rooteos como SlopBro), instala automáticamente en `/media/developer/apps` y reinicia `sam.service` al terminar para que el launcher detecte la app sin reiniciar la TV entera.
  - **Personalizada** — si ni "verificado" ni "forzado" funcionan en tu TV concreta, aquí escribes tú mismo el comando que se ejecuta como root, con `$ipk` y `$id` como variables — se guarda en esa TV para la próxima vez.
- **Manejo:** pensado para el control remoto (colores + D-pad + OK), pero funciona igual con Magic Remote/mouse o teclado USB/Bluetooth.
- **Idioma:** español e inglés. Por defecto se usa el idioma del sistema de la TV (`navigator.language`); se puede cambiar en Azul → *Ajustes* → *Idioma*, con opción "automático".
- **Ajustes:** nueva entrada en el menú Azul, junto con *Acerca de*. Desde ahí se cambia el idioma y se puede forzar que la app siempre reintente el aprovisionamiento vía Homebrew Channel al abrir (ver siguiente punto).

## Arranque e inicio persistente

En las primeras versiones el demonio (`tvfilesd`) no sobrevivía a un reinicio de la TV: el gancho que el aprovisionamiento automático escribía en `/var/lib/webosbrew/init.d/50-tvfiles` era un *symlink* directo a `start.sh`, pero Homebrew Channel ejecuta esos scripts **sin argumentos**, y `start.sh` necesita el argumento `start` para hacer algo — así que en cada reinicio la app volvía a depender de Homebrew Channel (lento) para levantar el demonio desde cero. Esto ya está corregido: ahora se escribe un pequeño script wrapper (`#!/bin/sh` + `"$DIR/start.sh" start`), así que el demonio **arranca solo con la TV**, sin volver a tocar Homebrew Channel.

Con esto, el flujo normal es:

1. **Primera vez** (o si borras los datos de la app): no hay token local, así que la app sí usa Homebrew Channel para copiarse a `/home/root/tvfiles`, registrar el init.d y arrancar el demonio — tarda unos segundos.
2. **Reinicios siguientes de la TV**: el init.d ya levanta el demonio solo; la app hace *ping* al servicio y, si responde, no vuelve a tocar Homebrew Channel. Arranque rápido.
3. **Después de actualizar la app** (nueva versión del `.ipk`): la app detecta que su versión cambió desde la última vez y fuerza un reaprovisionamiento una sola vez, para copiar el demonio nuevo — luego vuelve a comportarse como el paso 2.
4. **Si algo falla** (por ejemplo, un firmware update resetea el root): la app detecta que el servicio no responde y vuelve a aprovisionar automáticamente vía Homebrew Channel, como siempre.

Si quieres que la app **siempre** reaprovisione con Homebrew Channel al abrir (por ejemplo, para diagnosticar), hay un interruptor en Azul → *Ajustes* → *Root persistente* → *Forzar reaprovisionar…* (apagado por defecto).

## Requisitos

- Una LG webOS TV **rooteada** (cualquier exploit que te dé una shell root; el servicio en segundo plano solo necesita `/bin/sh`, Node.js y, opcionalmente, `tar`/`zip`/`unzip` para comprimir).
- [Homebrew Channel](https://www.webosbrew.org/) instalado, para poder instalar apps no firmadas (`.ipk`).
- Node.js en la TV (la mayoría de los exploits de root ya lo traen o lo instalan).

## Instalación

### Opción A — agregar este repositorio en Homebrew Channel (recomendada)

1. Abre **Homebrew Channel** en la TV → **Settings** → **Add Repository**.
2. Pega esta URL:

   ```text
   https://raw.githubusercontent.com/Klyntara-Studio/raiz/main/repository.json
   ```

3. **Raíz** aparecerá en el listado de Homebrew Channel. Instálala desde ahí; las actualizaciones futuras llegarán por el mismo camino.

### Opción B — descargar el `.ipk` manualmente

1. Ve a la pestaña **Releases** de este repositorio y descarga el `.ipk` de la última versión.
2. Instálalo con Homebrew Channel (arrastrando el archivo a su instalador, o copiándolo a la TV e instalándolo desde ahí) o con `ares-install` si tienes el SDK de webOS.

En ambos casos, al abrirse por primera vez la app detecta que el servicio en segundo plano no está corriendo y le pide a Homebrew Channel (vía `org.webosbrew.hbchannel.service`, que ya corre como root en una TV rooteada) que lo copie, registre su arranque y lo inicie — tarda unos segundos y no necesitas hacer nada. Ver **Arranque e inicio persistente** arriba para qué pasa en los siguientes reinicios.

> **¿Vienes de una versión anterior?** Las versiones previas a la 1.1.0 usaban un id de app distinto (`com.india.tvfiles` en vez de `com.klyntarastudio.raiz`). webOS las trata como apps diferentes, así que no se reemplaza sola — desinstala la anterior desde el launcher primero.

Instálala tú mismo una vez y confirma (Azul → *Acerca de*) que el servicio responde solo, antes de recomendarla a nadie más. Si algo no arranca, revisa `/tmp/tvfilesd.log` por SSH y abre un issue.

## Controles

| Mando | Acción |
|---|---|
| ▲▼◀▶ | Mover (◀ desde la lista = barra lateral, ▲ en el primero = barra superior) |
| OK | Abrir (si hay elementos seleccionados: marcar/desmarcar) |
| OK mantenido / Verde | Menú de acciones del elemento o de la selección |
| Rojo | Seleccionar el elemento y bajar |
| Amarillo | Pegar / nueva carpeta / nuevo archivo / buscar / seleccionar todo |
| Azul | Orden, ocultos, ir a ruta, remontar, diagnóstico, ajustes, salir |
| INFO | Propiedades |
| CH ± | Página arriba/abajo |
| Atrás | Quitar selección → salir de búsqueda → carpeta superior |

Magic Remote y mouse: clic abre, clic en el círculo selecciona, clic derecho o mantener pulsado = menú. Teclado USB/Bluetooth: Ctrl+A/C/X/V, Supr, F2 renombrar, F5 actualizar, F7 nueva carpeta, Ctrl+F buscar, Ctrl+H ocultos, Ctrl+L ir a ruta, Espacio selecciona. Editor: Verde guardar, Amarillo buscar, Azul opciones, Atrás cierra (pregunta si hay cambios sin guardar).

## Seguridad

- El servicio en segundo plano escucha **solo en 127.0.0.1:8777** y exige un token por cabecera. Cualquier proceso que corra en la propia TV y conozca ese token tiene acceso root a través de él — es el mismo nivel de confianza que ya le das a cualquier app instalada en una TV rooteada.
- `/` y los puntos de montaje nunca se pueden borrar, mover ni renombrar. Carpetas críticas del sistema (`/usr`, `/etc`, `/var`, `/home/root`…) piden una confirmación extra antes de tocarlas.
- El borrado recursivo no cruza puntos de montaje (como `rm --one-file-system`).
- El código JavaScript que se empaqueta en el `.ipk` se distribuye **ofuscado**. Esto dificulta la lectura casual del código, no es una medida de seguridad criptográfica.
- "Instalar (forzado)" ejecuta `opkg install`/`ipkg install` directamente como root, **sin** pasar por el verificador de apps de webOS ni por el de Homebrew Channel. Es deliberado — es lo que permite instalar paquetes que esos verificadores rechazan — pero significa que no hay ninguna comprobación de firma de por medio: instala solo `.ipk`/`.deb` en los que confíes. "Instalar (verificado)" sí pasa por el instalador oficial de webOS en modo developer, así que puede rechazar un paquete que ese modo no acepte. "Instalación personalizada" va un paso más allá: ejecuta como root exactamente el comando que tú escribas (y lo recuerda) — la app te muestra el comando final antes de ejecutarlo, pero la responsabilidad de que ese comando sea seguro es tuya.

## Diagnóstico

Dentro de la app, Azul → *Acerca de* muestra versión del servicio, uid (debe ser `0`) y qué herramientas (`tar`, `unzip`, `zip`, `gzip`…) tiene disponibles la TV. Si necesitas más detalle, por SSH:

```bash
ssh -p 2222 -i ~/.ssh/webos_tv root@127.0.0.1 '/home/root/tvfiles/start.sh status; tail -n 50 /tmp/tvfilesd.log'
```

(ajusta el puerto, la llave y el host SSH a los de tu propia TV).

## Historial de cambios

Ver [CHANGELOG.es.md](CHANGELOG.es.md).

## Licencia

Aún no definida. Hasta que se agregue una, todos los derechos quedan reservados por defecto — si piensas distribuir o modificar este proyecto, confirma antes con [Klyntara Studio](https://github.com/Klyntara-Studio).

## Créditos

Hecho por [Klyntara Studio](https://github.com/Klyntara-Studio), con ayuda de Claude (Anthropic) para el desarrollo.
