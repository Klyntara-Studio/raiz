# Changelog

[🇺🇸 English](CHANGELOG.md) | 🇪🇸 **Español**

Todo lo nuevo desde la **1.0.0** hasta la **1.1.0**.

## 1.1.0

### Nuevo

- **Ajustes.** Nuevo botón (ícono de engranaje) junto a la barra de direcciones, y también disponible en Azul → *Ajustes*. Desde ahí:
  - **Idioma**: Automático (según el idioma del sistema de la TV) / Español / English.
  - **Root persistente**: interruptor para forzar que la app siempre reintente el aprovisionamiento vía Homebrew Channel al abrir (apagado por defecto — ver más abajo).
- **Español / Inglés.** Toda la interfaz está traducida: menús, diálogos, confirmaciones, editor de texto, visor de imágenes, reproductor, visor hexadecimal, mensajes de error, etc. Por defecto se usa el idioma del sistema (`navigator.language`); se puede fijar manualmente desde Ajustes.
- **Arranque persistente sin depender de Homebrew Channel.** Antes, cada reinicio de la TV volvía a pasar por el aprovisionamiento completo vía Homebrew Channel (lento). Ahora:
  1. **Primera vez** (o si se borran los datos de la app): usa Homebrew Channel para copiarse e instalarse, como siempre.
  2. **Reinicios siguientes de la TV**: el demonio arranca solo (corregido el bug de abajo); la app hace *ping* primero y, si responde, no vuelve a tocar Homebrew Channel. Arranque rápido.
  3. **Después de actualizar la app** (nueva versión del `.ipk`): se detecta el cambio de versión y se fuerza un reaprovisionamiento una sola vez, para copiar el demonio nuevo — luego vuelve al comportamiento normal.
  4. Si el servicio no responde por cualquier otro motivo, sigue cayendo en el aprovisionamiento automático vía Homebrew Channel como respaldo.
  - El interruptor en Ajustes permite forzar siempre el paso por Homebrew Channel, para quien prefiera ese comportamiento o quiera diagnosticar.

### Corregido

- **"Instalar (verificado)" se quedaba "en loop" aunque la instalación ya hubiera terminado en la TV.** La causa: el progreso se leía parseando la salida de `luna-send -f` asumiendo un objeto JSON por línea, pero `luna-send -f` imprime cada evento en formato JSON *pretty-printed* repartido en varias líneas — así que el parser nunca detectaba el `statusValue: 30` (éxito) y el trabajo se quedaba esperando hasta el timeout de 120 s. Se reemplazó por un parser que extrae objetos JSON contando llaves `{ }`, sin depender de saltos de línea.
- **El demonio no sobrevivía a un reinicio de la TV.** El aprovisionamiento automático registraba el arranque en `/var/lib/webosbrew/init.d/50-tvfiles` como un *symlink* directo a `start.sh`, pero Homebrew Channel ejecuta esos scripts **sin argumentos**, y `start.sh` necesita el argumento `start` para hacer algo — así que en la práctica el demonio nunca quedaba arrancando tras un reinicio. Ahora se escribe un pequeño script *wrapper* (`#!/bin/sh` + `start.sh start`), igual que ya hacía la instalación manual (`install.sh`).

### Sin cambios (ya funcionaba bien)

- "Instalar (forzado)" — opkg contra `/media/developer/apps` + reinicio de `sam.service`. Confirmado funcionando en ~10 s en la TV real.

### Nota para quien venga de la 1.0.0

El id de la app cambió de `com.india.tvfiles` a `com.klyntarastudio.raiz`. webOS las trata como apps distintas, así que la 1.1.0 no reemplaza sola una instalación previa de la 1.0.0 — desinstala la anterior desde el launcher primero.

---

## 1.0.0

Primera versión funcional: explorador de archivos con acceso root (Raíz / `com.klyntarastudio.raiz`), navegación, copiar/mover/eliminar/renombrar con progreso y manejo de conflictos, editor de texto, visor de imágenes, reproductor de audio/video, visor hexadecimal, permisos y propietario (con recursividad), comprimir/extraer, búsqueda con comodines, remontar particiones de solo lectura, instalación de `.ipk`/`.deb` (verificado/forzado/personalizado), auto-aprovisionamiento vía Homebrew Channel, y ofuscación del código JS empaquetado.
