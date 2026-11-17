# Versiones y publicación

## Hitos de versión

| Versión | Hito | Estado |
|---|---|---|
| **1.0.0** | Cierre de la parte estática del frontend y todas sus optimizaciones | **Publicada** (31-oct-2026) |
| **2.0.0** | Todos los apartados de carga cuyos archivos se convierten a SQL: **pivotes, formaciones, investigación, escuelas y carreras** (Fase 4, Gestor de Bases) | Pendiente |
| **3.0.0** | El **mapa interactivo** (dinámico, respaldado por SQL) funcionando | Pendiente |

Las versiones `0.x` fueron incrementos de trabajo hasta llegar al primer hito.

**Numeración.** Tres números (`MAYOR.MENOR.CORRECCIÓN`): el mayor cambia con cada hito de la tabla, el menor con cada función nueva y el último con cada corrección. Hasta el 05-dic-2026 se usaron cuatro números; se pasaron a tres quitando el primer cero (`0.1.x.y` → `1.x.y` y `0.0.x.y` → `0.x.y`), así que la `0.1.21.0` es la `1.21.0`. Ese día se reorganizó la historia de Git en un commit por versión, cada uno con su etiqueta `vX.Y.Z`.

### Qué incluye la 1.0.0

Mapa estático optimizado (canvas para marcadores, Web Worker para los CSV, vista por municipios con niveles de detalle, tamaños/bordes/zoom por dispositivo), copias de lectura comprimidas, plantillas y diccionario de variables descargables, copias de seguridad con historial, panel rediseñado con Dashboard real, personalización de colores y botones, tabla plegable y tooltips con formato. Detalle en [`CHANGELOG.md`](../CHANGELOG.md) y [rendimiento-mapa.md](rendimiento-mapa.md).

### Hacia la 2.0.0 y la 3.0.0

1. Reunir las reglas de los **archivos crudos de INEGI** y de las bases completas (pivotes, formaciones, escuelas, investigación, carreras) del proyecto hermano; documentarlas en [formatos-de-datos.md](formatos-de-datos.md).
2. Diseñar el esquema SQL y el **Gestor de Bases**: importación por lotes (50–100 filas) con AJAX (nonce y permisos), progreso, reanudación, reporte de validación y bitácora; reutilizando el componente de carga y `validate_csv_file()`.
3. Adaptar el mapa para que sea compatible con el mapa de **RHEMX**.
4. Mapa dinámico: agregación en SQL (por ejemplo por celdas hexagonales a zoom nacional) en lugar de dibujar millones de puntos.

## Procedimiento para publicar

1. **Probar** en WordPress y en los dispositivos (PC y móvil, vertical y horizontal, pantalla completa).
2. **Leer la versión actual** en `siarhe-dataviz/siarhe-dataviz.php`. Está declarada **dos veces** (cabecera `Version:` y constante `SIARHE_VERSION`) y debe coincidir; el número puede haberse ajustado a mano.
3. **Cambiar ambas** con `sed` (no con `Set-Content` de PowerShell, que agrega un BOM). Comprobar que el archivo empieza con los bytes `3c3f70` (`<?p`).
4. **Verificar:** `node --check` de cada `.js`, `php -l` de cada `.php` cambiado y las pruebas de [`tests/`](../tests/LEEME.md); después se prueba en el sitio.
5. **Commit** con prefijo y la versión al final (`feat: … (1.22.0)`), **etiqueta anotada** en ese commit (`git tag -a v1.22.0 -m "1.22.0"`) y push de los dos (`git push origin main --tags`).
6. **Empaquetar** (opcional): `.\build.ps1` desde la raíz del repositorio; lee la versión de `SIARHE_VERSION` y genera `builds\…zip` (el script `build.ps1` sí se versiona; la carpeta `builds\` y los `.zip` no se suben al repositorio).
7. En el sitio: actualizar el plugin, **entrar a una pantalla del panel** (crea el `.htaccess` y las copias de lectura que falten), **vaciar la caché de LiteSpeed y la de Cloudflare**, y revisar el Dashboard (compresión de los datos, salud del sistema).
8. Agregar la entrada a [`CHANGELOG.md`](../CHANGELOG.md).

## Convenciones

- Numeración y formato de los commits según las reglas generales («🏷️ Versiones»): un commit por versión con prefijo y número al final (`feat: … (1.21.0)`, `fix: … (1.19.2)`), resumido en una línea, y su etiqueta anotada `vX.Y.Z`.
- No se nombran carpetas `vendor/` (git las ignora y `build.ps1` las excluye del zip): las librerías locales están en `public/js/libs/` y `admin/libs/`.
- Los datos reales (`*.csv`, `*.json`, `*.geojson`, `*.xlsx`) **no se versionan** (`.gitignore`); las muestras de trabajo van en `gitignore/` (carpeta ignorada).
