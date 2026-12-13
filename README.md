# Raíz

Explorador de archivos con acceso **root** para LG webOS, al estilo de ZArchiver en Android: navegar, abrir y editar, copiar, mover, eliminar, cambiar permisos, comprimir/extraer y buscar — todo desde el control remoto, con mouse/Magic Remote o con teclado.

De [Klyntara Studio](https://github.com/Klyntara-Studio).

> ⚠️ **Estado: experimental, de un solo desarrollador.** Esta app modifica archivos del sistema con permisos de root en una TV rooteada de forma no oficial. Úsala bajo tu propio riesgo: un cambio de permisos o un borrado en la carpeta equivocada puede dejar tu TV sin arrancar. No hay soporte oficial, ni de LG ni de webOS, ni de este repositorio.
>
> Este repositorio publica **documentación, imágenes y la app ya empaquetada** (`.ipk`, con el código ofuscado). El código fuente no es público.

## ⚠️ Solo probado en este dispositivo

| | |
|---|---|
| **Modelo** | LG 60UP7750PSB |
| **webOS** | 6.0 (firmware 03.53.46) |
| **Método de root** | Exploit [SlopBro](https://github.com/webosbrew/) |
| **Homebrew Channel** | instalado y funcionando |

No se ha probado en otros modelos, versiones de firmware ni métodos de root (RootMyTV, otros exploits). La arquitectura de carpetas, los puntos de montaje y las rutas protegidas pueden variar entre versiones de webOS. Si lo pruebas en otro equipo, abre un issue contando qué tal te fue — ayuda a saber qué tan portable es esto.

## Capturas

*(sección pendiente — se agregarán capturas reales de la app en funcionamiento)*

## Qué hace

- **Archivos:** explorar, copiar, mover, eliminar y renombrar, con selección múltiple, progreso en vivo, cancelar, y manejo de conflictos (reemplazar / conservar ambos / omitir).
- **Edición:** editor de texto con guardado seguro (conserva permisos, salto de línea CRLF/LF y codificación Latin-1/UTF-8), visor de imágenes, reproductor de audio/video y visor hexadecimal para binarios.
- **Extra:** permisos y propietario (con aplicación recursiva), comprimir/extraer (zip, tar, tar.gz/bz2/xz), búsqueda con comodines `*`/`?`, y propiedades con tamaño calculado de carpetas.
- **Montajes de solo lectura:** si el sistema de archivos raíz está protegido contra escritura, la app ofrece remontarlo en lectura/escritura al vuelo.
- **Manejo:** pensado para el control remoto (colores + D-pad + OK), pero funciona igual con Magic Remote/mouse o teclado USB/Bluetooth.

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

En ambos casos, al instalarse un script de post-instalación (el mecanismo estándar que usan las apps de Homebrew Channel con servicios en segundo plano, que corre como root) genera un token propio de tu TV, deja el servicio en `/home/root/tvfiles` y lo registra para arrancar con el sistema. Abre **Raíz** desde el launcher cuando termine.

> Instálala tú mismo una vez y confirma (Azul → *Acerca de*) que el servicio responde solo, antes de recomendarla a nadie más. Si algo no arranca, revisa `/tmp/tvfilesd.log` por SSH y abre un issue.

## Controles

| Mando | Acción |
|---|---|
| ▲▼◀▶ | Mover (◀ desde la lista = barra lateral, ▲ en el primero = barra superior) |
| OK | Abrir (si hay elementos seleccionados: marcar/desmarcar) |
| OK mantenido / Verde | Menú de acciones del elemento o de la selección |
| Rojo | Seleccionar el elemento y bajar |
| Amarillo | Pegar / nueva carpeta / nuevo archivo / buscar / seleccionar todo |
| Azul | Orden, ocultos, ir a ruta, remontar, diagnóstico, salir |
| INFO | Propiedades |
| CH ± | Página arriba/abajo |
| Atrás | Quitar selección → salir de búsqueda → carpeta superior |

Magic Remote y mouse: clic abre, clic en el círculo selecciona, clic derecho o mantener pulsado = menú. Teclado USB/Bluetooth: Ctrl+A/C/X/V, Supr, F2 renombrar, F5 actualizar, F7 nueva carpeta, Ctrl+F buscar, Ctrl+H ocultos, Ctrl+L ir a ruta, Espacio selecciona. Editor: Verde guardar, Amarillo buscar, Azul opciones, Atrás cierra (pregunta si hay cambios sin guardar).

## Seguridad

- El servicio en segundo plano escucha **solo en 127.0.0.1:8777** y exige un token por cabecera. Cualquier proceso que corra en la propia TV y conozca ese token tiene acceso root a través de él — es el mismo nivel de confianza que ya le das a cualquier app instalada en una TV rooteada.
- `/` y los puntos de montaje nunca se pueden borrar, mover ni renombrar. Carpetas críticas del sistema (`/usr`, `/etc`, `/var`, `/home/root`…) piden una confirmación extra antes de tocarlas.
- El borrado recursivo no cruza puntos de montaje (como `rm --one-file-system`).
- El código JavaScript que se empaqueta en el `.ipk` se distribuye **ofuscado**. Esto dificulta la lectura casual del código, no es una medida de seguridad criptográfica.

## Diagnóstico

Dentro de la app, Azul → *Acerca de* muestra versión del servicio, uid (debe ser `0`) y qué herramientas (`tar`, `unzip`, `zip`, `gzip`…) tiene disponibles la TV. Si necesitas más detalle, por SSH:

```bash
ssh -p 2222 -i ~/.ssh/webos_tv root@127.0.0.1 '/home/root/tvfiles/start.sh status; tail -n 50 /tmp/tvfilesd.log'
```

(ajusta el puerto, la llave y el host SSH a los de tu propia TV).

## Licencia

Aún no definida. Hasta que se agregue una, todos los derechos quedan reservados por defecto — si piensas distribuir o modificar este proyecto, confirma antes con [Klyntara Studio](https://github.com/Klyntara-Studio).

## Créditos

Hecho por [Klyntara Studio](https://github.com/Klyntara-Studio), con ayuda de Claude (Anthropic) para el desarrollo.
