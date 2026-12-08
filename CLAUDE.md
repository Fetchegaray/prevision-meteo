# Previsión meteorológica · reglas del proyecto

App web de pronóstico marino y operaciones (remolque, navegación, inspección subacuática) de Fernando Etchegaray. Hoy se publica en GitHub Pages (`/v2/`). Se va a migrar a un **VPS propio** con el paquete `servidor/` del repositorio privado `Fetchegaray/prevision-datos`, para dar acceso a otras empresas.

**Todo cambio tiene que funcionar en las dos versiones, GitHub Pages y servidor, y quedar registrado.**

## Repositorios
- `prevision-meteo` (este, hoy público; pasa a privado con la migración): la app en `v2/index.html` (un solo archivo), `v2/manual.md`, `CHANGELOG.md` y `VERSION`.
- `prevision-datos` (privado):
  - `supabase/NNN_*.sql`: migraciones, en orden.
  - `supabase/functions/ayuda`: función de IA de la ayuda.
  - `servidor/`: instalación del VPS, portero, monitor de seguridad y armado protegido.
  - `.github/`: recolector de Windguru y respaldos.

## Checklist de cada cambio
1. **Versión:** subir `VERSION` y `APP_VERSION` en `v2/index.html` (MAYOR.MENOR.CORRECCIÓN). `build.mjs` frena si no coinciden.
2. **Registro:** agregar la entrada `## [x.y.z] · AAAA-MM-DD` en `CHANGELOG.md`, con secciones Agregado / Cambiado / Corregido / Seguridad / Servidor / Base de datos.
3. **Base de datos:** si el cambio la toca, crear el SQL nuevo con el número siguiente (`012_...`).
   - Tiene que poder ejecutarse de nuevo sin romper nada.
   - Termina con `select app.esquema_marcar(NN, 'NNN_nombre');`.
   - Subir `ESQUEMA_REQ` en la app, sumar el archivo a `ESQ_ARCH` y a la tabla del CHANGELOG.
   - Probarlo en Postgres local con los SQL anteriores.
4. **Servidor:** revisar si el cambio necesita algo de lo siguiente.
   - Un sitio externo nuevo: agregarlo a `servidor/conf/csp.txt` (si no, el servidor lo bloquea).
   - Una ruta pública nueva: tocar el portero (`gate.py`) y `nginx-sitio.conf`.
   - Un archivo nuevo que haya que publicar: tocar `build.mjs`.
   - Una biblioteca nueva: sumarla a `VENDOR` en `build.mjs` y a `package.json`, sin CDN en el servidor.
   - Un evento nuevo de seguridad: sumarlo a `monitor.py`.
   `actualizar.sh` vuelve a aplicar toda la configuración en cada publicación.
5. **Seguridad:**
   - Escapar con `esc()` todo texto de usuario que vaya a HTML. No usar código en línea nuevo (`onclick=`, `<script>` extra).
   - Las tablas nuevas llevan seguridad por fila, la política `mfa_obligatorio` y nada para `anon`.
   - Las funciones nuevas llevan `security definer`, `search_path=''` y `revoke` de `public` y `anon`.
6. **Probar:**
   - Sintaxis del script.
   - Navegador automático (Playwright con Supabase simulado) para la versión de Pages.
   - `build.mjs` y la versión protegida con la CSP del servidor.
7. **Publicar:**
   - Commit con la atribución.
   - Push a `main`.
   - Agregar la fila de la versión con su commit en «Commits de cada versión» del CHANGELOG. Las etiquetas de GitHub las crea Fernando, porque desde este entorno no se pueden subir.
   - Esperar el deploy de Pages y verificar en la pestaña de Fernando.
8. **Manual:** actualizar `v2/manual.md` si cambia algo que el usuario ve. El asistente de ayuda lo usa.

## Estilo
- Textos de la app, del manual, del registro y de los mensajes en **español rioplatense**, claros y sin jerga.
- Fernando prefiere ver y validar antes de cambiar algo que funciona. Ante decisiones de diseño, preguntar.
