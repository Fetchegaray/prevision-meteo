# Registro de cambios · Previsión meteorológica

Cada versión indica qué cambió en la **app**, en la **base de datos** (archivos SQL del repositorio `prevision-datos`, que se ejecutan en orden en Supabase → SQL Editor) y en el **servidor** (carpeta `servidor/` del mismo repositorio).

**Numeración `MAYOR.MENOR.CORRECCIÓN`:**
- **MAYOR:** cambia la forma de trabajar o hay que migrar datos.
- **MENOR:** funciones nuevas.
- **CORRECCIÓN:** arreglos y ajustes chicos.

El commit de cada versión figura al final, en «Commits de cada versión».

**Para publicar en el servidor:** `sudo bash /opt/prevision/datos/servidor/actualizar.sh`. Antes, ejecutá en Supabase los SQL que indique la versión. El script avisa si la base está atrasada.

## Base de datos: orden de los SQL

| SQL | Versión de la app | Qué agrega |
|---|---|---|
| 001_esquema | 2.0.0 | Empresas, usuarios, roles, módulos, datos de trabajo, doble factor obligatorio, auditoría |
| 002_ajustes | 2.0.0 | Configuración de empresa, pronósticos externos, contexto de sesión |
| 003_mis_datos | 2.0.0 | Pasaje de los datos de la versión 1 (una sola vez) |
| 004_permisos | 2.0.0 | Permisos de tablas para usuarios con sesión |
| 005_boton_windguru | 2.1.0 | «Descargar ahora» de Windguru |
| 006_usuarios_empresas_camaras | 2.2.0 | Alta y baja de usuarios y empresas, contraseña inicial obligatoria, grupos de cámaras |
| 007_limites_bajo_el_agua | 2.3.0 | Límites de corriente y visibilidad bajo el agua en los perfiles |
| 008_modos_y_ayuda | 2.4.0 | Modos solo lectura y demo, ayuda con asistente que aprende |
| 009_seguridad | 2.5.0 | Aislamiento entre empresas, monitor de ciberseguridad, respuesta a incidentes |
| 010_centro_control | 2.6.0 | Salas, equipos, TV con código, posición en vivo |
| 011_version_esquema | 2.6.1 | Número de versión de la base (la app y el servidor avisan si falta un SQL) |
| 012_control_remoto | 2.7.0 | Control remoto de las pantallas desde la PC principal (elegir y desplazar paneles) |
| 013_compartir_operaciones | 2.8.0 | Compartir operaciones entre empresas (vinculadas o independientes) y permisos por empresa |
| 014_bpcal | 2.8.1 | Base propia de BP-cal (calculadora de bollard pull) con el mismo inicio de sesión; la baja de usuarios y el monitor tienen en cuenta a BP-cal |
| 015_bpcal_ayuda_buques | 2.8.2 | BP-cal: ayuda con IA propia, últimos movimientos e importación de buques de meteo |
| 016_tableros | sin cambios en la app | Módulo «tableros» en el plan Empresa y base propia de Tableros (`Fetchegaray/tableros`). La baja de usuarios, las cuentas compartidas y el monitor tienen en cuenta a Tableros |
| 017_tableros_ayuda | sin cambios en la app | Tableros: ayuda con IA propia (conocimiento, consultas y cupo diario) |
| 018_master | sin cambios en la app | Master de empresas, personas y permisos, etapa 1: copia y compara |
| 019_master_tableros | sin cambios en la app | Master, etapa 2: Tableros toma sus permisos del master |
| 020_master_bpcal_meteo | 2.9.0 | Master, etapas 3 y 4: BP-cal y esta app toman sus permisos del master |

---

## [2.10.0] · 2026-12-23
### Agregado
- **Preguntas sugeridas** en el Asistente, según lo que tenés abierto. Se contestan con el manual y no gastan cupo de IA.
### Cambiado
- El asistente usa **Cloudflare Workers AI** (plan gratuito, modelo Gemma 4 26B). El cupo de la IA es uno solo para Previsión meteorológica, BP-cal y Stab, y se renueva a las 21 h.
- A la IA se le manda lo mínimo: las secciones del manual que tienen que ver con la pregunta, la pantalla resumida y la conversación anterior solo si la pregunta la continúa.
- La búsqueda en el manual entiende sinónimos y da más peso a las palabras que importan. Si no encuentra una respuesta clara, lo dice y sugiere secciones parecidas.
- Las preguntas que ya tienen una respuesta aprendida igual se contestan sin usar la IA. Si la IA no responde, la ayuda busca en el manual.
- Manual: «Centro de control» se dividió en secciones más cortas.
### Seguridad
- A la IA ya no se le mandan nombres de buques, operaciones ni lugares, ni coordenadas.
### Servidor
- Función `ayuda` nueva (repositorio `prevision-datos`), publicada en Supabase. Usa `CF_ACCOUNT_ID` y `CF_API_TOKEN`.
### Base de datos
- Sin cambios.

## [2.9.0] · 2026-12-22
### Cambiado
- Los permisos salen de la **Consola master**. Todos conservan la empresa, el rol, el modo y los módulos que tenían.
- En Cuenta y usuarios solo se reparten los módulos habilitados para la empresa, y se ven con su nombre completo.
- Las empresas se crean y se cambian solo en la Consola master. Los módulos ya no dependen del plan.
- Una baja quita solo esta app. Estar en esta app ya no da acceso solo a BP-cal ni a Tableros.
- Un compañero que ya usa otra app en la misma empresa se suma con su misma cuenta.
### Seguridad
- Una cuenta bloqueada solo la vuelve a habilitar el administrador de la plataforma.
- Nadie puede crear, borrar ni renombrar empresas por fuera de la consola.
### Servidor
- Sin cambios: la consola es un enlace, no hace falta tocar la política de contenido.
### Base de datos
- **020_master_bpcal_meteo.sql**: ata `memberships` y `bpcal.miembros` al master en los dos sentidos. Suma los topes de módulos de la empresa (`organizations.modulos`) y los módulos por persona en BP-cal.
- Vuelta atrás, cada app por separado: Consola master → Control, o `select master.app_uso('meteo', false);` y `select master.app_uso('bpcal', false);`. Punto de retorno: `2026-12-22-antes-de-bpcal-y-meteo-en-master`.

## Base de datos 019 · 2026-12-22 (la app sigue en 2.8.2, ejecutada)
### Base de datos
- **019_master_tableros.sql** ejecutado: Tableros toma el rol y los módulos de cada persona de la Consola master. Todos conservaron su acceso (0 diferencias).
- En esta app desaparece la casilla «tableros» de Cuenta → usuarios: el acceso a Tableros se da desde Tableros → Cuenta o desde la consola. Quien se dé de alta acá ya no entra solo a Tableros.
- Vuelta atrás: Consola master → Control de la copia, o `select master.app_uso('tableros', false);`. Punto de retorno: `2026-12-22-antes-de-tableros-en-master`.
### Servidor
- Sin cambios.

## Base de datos 018 · 2026-12-22 (la app sigue en 2.8.2, ejecutada)
### Agregado
- **018_master.sql** ejecutado: master de empresas, personas, apps, módulos y accesos. Etapa 1: copia lo que hoy vale en las tres apps y lo compara (0 diferencias). Ninguna app lo usa todavía y no cambió ningún acceso.
- Consola del superadministrador publicada en su propio repositorio: `Fetchegaray/master`, https://fetchegaray.github.io/master/. Solo consulta.
- Función `ayuda` publicada en Supabase (hasta ahora no lo estaba).
### Seguridad
- Funciones `ayuda`, `ayuda-bpcal` y `ayuda-tableros`: apagado «Verify JWT with legacy secret», que solo acepta la firma vieja (HS256) y las sesiones usan ES256. El acceso lo valida la base con el token del usuario y segundo factor.
### Servidor
- Falta cargar `ANTHROPIC_API_KEY` en Supabase → Edge Functions → Secrets para que los asistentes respondan con IA.

## Respaldo completo · 2026-12-22 (la app sigue en 2.8.2)
### Corregido
- La copia diaria no incluía BP-cal ni Tableros, y tampoco los permisos. Ahora copia todos los esquemas propios, y los nuevos entran solos.
### Agregado
- Cada copia se restaura en una base de prueba y se comparan tablas, filas, funciones y reglas de seguridad antes de darla por buena.
- **Puntos de retorno** en `respaldos/puntos/` de `prevision-datos`, que no se borran a los 30 días. Primero: `2026-12-22-antes-del-master`, con ramas `respaldo/2026-12-22-antes-del-master` en los cuatro repositorios. Cómo volver: `respaldos/COMO-RESTAURAR.md`.

## Base de datos 017 · 2026-12-22 (la app sigue en 2.8.2, ejecutada)
### Base de datos
- SQL nuevo **017_tableros_ayuda.sql**, después de 016: conocimiento, consultas y cupo de la ayuda de Tableros, en el esquema `tableros`. No cambia nada de esta app ni de BP-cal.
- Función de IA nueva **`ayuda-tableros`** en `supabase/functions/`. Usa la misma clave `ANTHROPIC_API_KEY`.
### Servidor
- Sin cambios.

## Base de datos 016 · 2026-12-22 (la app sigue en 2.8.2)
### Agregado
- **Módulo «tableros»:** cada usuario de la empresa lo tiene habilitado en Cuenta → usuarios, y destildándolo pierde el acceso a la herramienta Tableros en el momento. Se incluye en el plan Empresa.
### Cambiado
- **Baja de un usuario:** si tiene un alta propia en Tableros, su cuenta no se bloquea al darlo de baja acá.
- **Cuentas compartidas:** un usuario que también está en otra empresa de Tableros cuenta como «de otra empresa».
### Seguridad
- El monitor suma los cambios de roles, empresas, contraseñas y borrados masivos de Tableros.
### Base de datos
- SQL nuevo **016_tableros.sql**, después de 015. Crea el esquema `tableros` y las funciones `tableros_*`. Redefine `app.otra_empresa`, `adm_usuario_baja`, `seg_eventos` y cuatro funciones de administración de BP-cal.
### Servidor
- Sin cambios.

## [2.8.2] · 2026-12-17
### Agregado
- **BP-cal puede traer los buques de esta app:** un usuario que está en las dos apps elige buques de sus empresas de acá y los suma a la flota de BP-cal (nombre, tipo y MMSI). Acá no cambia nada.
### Base de datos
- SQL nuevo **015_bpcal_ayuda_buques.sql**, después de 014: ayuda con IA de BP-cal (conocimiento y consultas aparte de los de esta app, en el esquema `bpcal`), últimos movimientos de las empresas de BP-cal y lista de buques para importar (`bpcal_meteo_buques`, solo de las empresas del usuario).
- Función de IA nueva **`ayuda-bpcal`** en `supabase/functions/`. Usa la misma clave `ANTHROPIC_API_KEY`; la función `ayuda` de esta app no cambia.
### Servidor
- Sin cambios.

## [2.8.1] · 2026-12-17
### Agregado
- **Misma cuenta para BP-cal:** los usuarios de Previsión meteorológica entran a BP-cal (calculadora de bollard pull, `Fetchegaray/BP-cal`) con el mismo correo, contraseña y segundo factor. La primera vez que entran, BP-cal les crea su empresa con el mismo rol. Los datos de BP-cal se guardan aparte y no se mezclan con los de esta app.
### Cambiado
- **Baja de un usuario:** si el usuario sigue en alguna empresa de BP-cal, su cuenta no se bloquea al darlo de baja acá; solo deja de ver esta empresa.
- **Cuentas compartidas:** un usuario que también está en otra empresa de BP-cal cuenta como «de otra empresa». Su contraseña y su segundo factor los cambia el administrador de la plataforma, igual que con dos empresas de Previsión meteorológica.
### Seguridad
- El monitor de seguridad no cuenta como «usuarios sin empresa» a los que están solo en BP-cal, y suma los cambios de roles, empresas y contraseñas de BP-cal con los mismos avisos.
### Base de datos
- SQL nuevo **014_bpcal.sql**, después de 013. Crea el esquema `bpcal` (empresas, usuarios, flota, cálculos, preferencias y registro), las funciones `bpcal_*` y el bucket privado `bpcal-certificados`. Redefine `app.otra_empresa`, `adm_usuario_baja` y `seg_eventos`. Esta app no lo necesita para funcionar, pero conviene ejecutarlo antes de usar BP-cal con sesión.
### Servidor
- Sin cambios.

## [2.8.0] · 2026-12-13
### Cambiado
- La app siempre abre en **Inicio**, para elegir con qué trabajar. Antes volvía a la última pantalla (por ejemplo, la última operación consultada).
### Agregado
- **Herramientas → Compartir operaciones:** se puede pasar una operación completa a otro usuario de la plataforma sin descargar ni mandar archivos. La copia queda en la empresa de ese usuario (si está en varias, se elige cuál):
  - El destinatario se busca por su correo exacto. El administrador de la plataforma ve además la lista de usuarios.
  - Se copian la operación (derrota, ventanas, lugar), el buque, el perfil de límites, los partes de combustible del buque desde la partida y las mediciones de corriente y visibilidad tomadas a menos de 20 km de la derrota en esas fechas. El grupo de cámaras no se copia.
  - **Cambios compartidos:** las dos copias quedan vinculadas y lo que cambia una empresa (operación, buque, perfil, partes, mediciones) pasa a la otra. La app trae esos cambios sola cada minuto y medio, si no hay nada sin guardar.
  - **Cambios independientes:** se copia una vez y cada empresa sigue por su cuenta.
  - Quien compartió puede pasar una vinculada a independiente, o dejar de compartirla. Al dejar de compartir elige si a la otra empresa le queda la operación (sin el buque, el perfil, los partes ni las mediciones que le llegaron) o se la quita.
  - Al cerrar una operación recibida como copia independiente, la app avisa qué buques y perfiles no son de la flota propia y ofrece borrarlos.
  - Las operaciones muestran «Compartida con…», «Vinculada con…» o «Recibida de…». Inicio avisa las invitaciones para aceptar y lo recibido en la última semana.
- **Permisos por empresa** (solo el administrador de la plataforma, en la misma pestaña): si la empresa puede compartir, qué roles pueden, usuarios que se agregan o se sacan, y si lo que comparte lo tiene que aceptar la empresa que recibe (su titular o su administrador). Por defecto ninguna empresa puede compartir, salvo el administrador de la plataforma.
### Seguridad
- Todo pasa por funciones con doble factor; las tablas nuevas son internas, sin acceso directo. Solo quien compartió puede independizar o dejar de compartir. La búsqueda por correo no muestra usuarios de otras empresas salvo al administrador de la plataforma.
- Cada paso queda en la auditoría de las dos empresas (compartir, recibir, aceptar, rechazar, independizar, dejar de compartir, cambios de permisos).
### Base de datos
- SQL nuevo **013_compartir_operaciones.sql**: tablas internas `app.op_share_cfg`, `app.op_shares` y `app.op_share_map`; columna `shared_from` en operaciones, buques, perfiles, partes y mediciones; espejo de cambios entre empresas; funciones `compartir_puedo`, `compartir_destinos`, `compartir_operacion`, `compartir_responder`, `compartir_independizar`, `compartir_terminar`, `compartir_lista`, `adm_compartir_cfg` y `adm_compartir_cfg_guardar`.
### Servidor
- Sin cambios: no hay sitios externos, rutas ni archivos nuevos.

## [2.7.2] · 2026-12-08
### Corregido
- Carta: con la batimetría activada, la posición estimada (aro naranja y tramo punteado) quedaba debajo y casi no se veía. Ahora la batimetría va en una capa propia debajo de todo lo dibujado (ruta, puntos del pronóstico, regla, recorrido), y la posición estimada va en una capa encima de todas, incluso de los waypoints.

## [2.7.1] · 2026-12-08
### Agregado
- Carta y planilla de derrota: si no llega posición del buque (de a bordo o del GPS del equipo en los últimos 30 minutos), se estima dónde está según la hora de partida y la velocidad de la ruta:
  - El último waypoint pasado queda marcado en la carta («Estimado: …») y en la planilla.
  - El tramo en curso se ve punteado, con un punto en la posición estimada.
  - El waypoint siguiente queda resaltado más suave en la planilla.
  - Una nota indica el próximo waypoint y su hora estimada de arribo, o la detención o el arribo final.
  - Se actualiza cada minuto. Cuando llega posición real, la estimación desaparece sola.
  - Funciona también en las pantallas y la TV.

## [2.7.0] · 2026-12-08
### Agregado
- Centro de control: control remoto de las pantallas desde la PC principal. En la tarjeta de cada TV o pantalla de otra PC, el botón «Controlar» abre un dibujo de su mosaico:
  - Tocando un panel, se muestra y queda marcado en la pantalla.
  - Con la rueda del mouse sobre el panel (o con ▲ ▼ y «⤒ Arriba») se desplaza.
  - Mientras se controla, la rotación se detiene 2 minutos. «Seguir con la rotación» la retoma antes.
  - La primera orden puede tardar hasta 4 segundos; después responden en menos de 1 segundo.
### Seguridad
- Solo pueden mandar órdenes el titular, el administrador o el planificador de la empresa, con doble factor. Cada TV lee solo sus órdenes con su vinculación; las ventanas de pantalla, solo usuarios de la empresa.
- Las órdenes son cortas y de tipos fijos, tienen un freno de 600 por minuto por sala y se borran solas a los 2 minutos.
### Base de datos
- SQL nuevo **012_control_remoto.sql**: tabla interna `app.sala_mandos` (sin acceso directo) y funciones `cc_mando`, `cc_mandos` y `tv_mandos`.

## [2.6.7] · 2026-12-08
### Corregido
- Pantallas y TV con «Se achica para que entre»: algunos paneles se seguían desplazando solos. Ahora en ese modo nada se desplaza. Las tablas con barra propia (por ejemplo la bitácora) se abren completas y el panel se achica hasta entrar. Se reajusta cada 3 segundos si el contenido crece o llegan datos nuevos.
- Centro de control: al configurar una pantalla, cada vez que otra PC daba señales de vida la página se redibujaba y se perdía lo que no estaba guardado (casillas, listas, nombre). Ahora lo que estás cambiando se mantiene, y el botón avisa «Guardar (hay cambios sin guardar)».

## [2.6.6] · 2026-12-08
### Corregido
- Pantallas y TV: los cambios en los datos (por ejemplo, la corrección del consumo de combustible de una operación, un buque o un perfil) no llegaban a los paneles hasta recargar la página. Ahora la pantalla revisa los datos (la TV cada 15 segundos, la PC cada 20) y, si algo cambió, los paneles se redibujan solos sin recargar.
### Cambiado
- La TV hace una sola consulta para todos sus paneles, en lugar de una por panel.
- La guía de armado aclara que solo se unen PC con usuarios de la misma empresa (lo controla la base de datos).

## [2.6.5] · 2026-12-08
### Agregado
- Pantallas y TV: nueva opción «Si un panel no entra», en la tarjeta de cada pantalla. Puede desplazarse solo (opción inicial: baja despacio, espera, vuelve arriba y se detiene 20 s si alguien lo mueve a mano), achicarse para que entre o dejar la barra para moverlo a mano.
- Control remoto de la TV o teclado: con ← y → se elige un panel (queda marcado) y con ↑ y ↓ se desplaza. La rueda del control con puntero (LG Magic Remote) también desplaza el panel que está debajo.
- Centro de control: guía «¿Cómo lo querés armar?» con los pasos para una PC con monitor o TV por HDMI, una PC con TV por WiFi y varias PC (una principal y otras secundarias).
### Cambiado
- Barras de desplazamiento más anchas en las pantallas, para poder tomarlas con el puntero del control.

## [2.6.4] · 2026-12-08
### Corregido
- Pantallas y TV con rotación: al pasar de un grupo de paneles a otro se volvían a cargar todos desde cero, así que el gráfico, la batimetría y el pronóstico no llegaban a verse antes de la siguiente rotación. Ahora cada panel se carga una sola vez y queda listo en segundo plano.
- La rotación espera a que el grupo siguiente termine de cargar (como máximo 90 segundos) antes de mostrarlo.
- Al cambiar la configuración de una pantalla solo se recargan los paneles que cambiaron.
- Los paneles de una misma pantalla comparten una sola descarga del pronóstico y de la batimetría, en lugar de bajar cada uno lo mismo. Además ya no bajan el pronóstico del lugar de consulta al arrancar.
- La TV revisa la configuración cada 15 segundos (antes, 30).
- Bitácora prevista: error al calcular una ruta sin tramos todavía.

## [2.6.3] · 2026-12-08
### Corregido
- Centro de control: si la PC ya tenía una operación abierta al pasar a ser principal, las pantallas con «La operación abierta en el equipo principal» quedaban sin operación hasta abrir otra. Ahora la operación abierta pasa a las pantallas en el momento y también al volver a entrar a la app.
- La TV y las ventanas de pantalla explican qué falta cuando no hay operación para mostrar (no hay equipo principal o no tiene ninguna operación abierta), en lugar de mostrar paneles vacíos.

## [2.6.2] · 2026-12-08
### Corregido
- Centro de control: con una TV recién vinculada y la PC sin unir a la sala, todas las opciones de las pantallas quedaban grises sin indicar cómo habilitarlas. Ahora, si no sos el equipo principal, aparece un aviso con el botón «Unir y hacer principal a este equipo», que resuelve las dos cosas con un toque.

## [2.6.1] · 2026-12-08
### Agregado
- Número de versión visible en la app (Ayuda y Cuenta) y **Novedades** en la Ayuda, con este registro.
- Aviso al administrador de la plataforma cuando a la base le falta ejecutar un SQL.
- Tabla con el commit de cada versión, para seguir el historial en GitHub.
### Servidor
- `actualizar.sh` también vuelve a aplicar la configuración (nginx, cabeceras de seguridad, fail2ban y servicios). Así cada cambio de configuración llega al servidor con la actualización, sin reinstalar.
- `actualizar.sh` frena si la base está atrasada respecto de la app (se puede forzar).
- La compilación verifica que la versión de la app, el archivo `VERSION` y este registro coincidan. La versión queda en `/version.json` y el monitor la informa.
### Base de datos
- **011_version_esquema** (ejecutar).

## [2.6.0] · 2026-12-08
### Agregado
- **Centro de control** (Herramientas → Centro de control):
  - Pantallas adicionales en otros monitores o en una TV por HDMI.
  - Sala con varias PC y un equipo principal que asigna a cada pantalla operación, paneles, mosaico (1, 2, 4 o 6), rotación y tamaño de letra.
  - TV por WiFi: vinculación con código (24 h, solo lectura) o transmisión a Chromecast / Google TV.
- **Posición en vivo**: el equipo de a bordo la comparte desde Seguimiento cada 30 s, y la sala ve el buque real, su estela y el desvío.
- **Combustible en vivo**: a bordo a la zarpada, consumido hasta ahora según lo navegado, a bordo ahora, estimado al arribo y perfil de consumo.
### Servidor
- Ingreso de TV por código a través del portero. Las pantallas usan marcos de la propia app (cabeceras ajustadas).
### Base de datos
- **010_centro_control** (ejecutar).

## [2.5.2] · 2026-12-08
### Cambiado
- Bitácora prevista: los títulos de las columnas quedan fijos al desplazarse.

## [2.5.1] · 2026-12-08
### Corregido
- La partida aceptaba solo fechas futuras: la app reemplazaba sin avisar una salida pasada por la hora actual. Ahora respeta la fecha cargada.
### Cambiado
- Velocidad y salida se cargan solo en la planilla de derrota (se quitaron los campos repetidos debajo de los waypoints).

## [2.5.0] · 2026-12-08
### Seguridad
- Se corrigió una falla grave: un titular o administrador podía apropiarse de cuentas de otra empresa (sumar un correo existente y cambiarle la contraseña y el segundo factor).
- Roles solo por funciones validadas. Las referencias entre tablas tienen que ser de la misma empresa. Los nombres no aceptan `<` ni `>`, y se escapan textos en pantalla.
- Panel **Herramientas → Seguridad** (administrador de la plataforma): estado del servidor, incidentes con análisis de IA, cierre de sesiones y bloqueo de usuarios.
### Servidor (nuevo)
- Paquete para VPS Linux:
  - Código protegido, que solo se entrega con sesión iniciada y va ofuscado y atado al dominio.
  - Bibliotecas propias y política de seguridad estricta.
  - Portero de sesiones, firewall, SSH solo con clave, fail2ban y actualizaciones automáticas.
  - Monitor de ciberseguridad con IA y avisos por Telegram, correo y la app.
### Base de datos
- **009_seguridad** (ejecutar).

## [2.4.0] · 2026-12-07
### Agregado
- Modos de acceso por usuario: **solo lectura** (usa todo, no guarda nada) y **demo** (elegís qué menús y funciones ve).
- Manual de usuario descargable y **Ayuda** en línea con asistente de IA que aprende con votos y correcciones.
### Base de datos
- **008_modos_y_ayuda** (ejecutar). En Supabase se agrega la función «ayuda».

## [2.3.0] · 2026-12-07
### Agregado
- Meteorología por pestañas, ventanas con nombre y cruce a criterio, guardados en la operación.
- Motivo del no apto o marginal en franjas, tablas e informe. Límites de corriente y visibilidad bajo el agua en el perfil.
- Rutas guardadas: guardar con el nombre de la operación, renombrar y eliminar.
- Asistente para cámaras EZVIZ.
- Informes PDF más claros (leyendas, títulos, días).
### Corregido
- La ruta en edición queda atada a la operación abierta.
- Batimetría con servidor de respaldo.
### Base de datos
- **007_limites_bajo_el_agua**.

## [2.2.0] · 2026-12-07
### Agregado
- Alta, baja y cambios de usuarios y empresas desde la app, con contraseña inicial de cambio obligatorio.
- Archivos de la operación (GPX, KML, Excel, PDF, operación completa) y perfiles de cámaras.
- Windguru en coordenadas exactas con todo el horizonte.
### Base de datos
- **006_usuarios_empresas_camaras**.

## [2.1.0] · 2026-12-04
### Agregado
- Pronóstico de Windguru en coordenadas exactas, «Descargar ahora», lugares guardados automáticos e interruptores visibles.
### Base de datos
- **005_boton_windguru**.

## [2.0.0] · 2026-12-04
### Cambiado
- Versión 2: ingreso con contraseña y doble factor, base de datos (Supabase) con empresas, roles y módulos, y organización por operaciones (Inicio, Operaciones, Consulta rápida, Biblioteca, Herramientas).
- Windguru (API PRO) integrado en el ponderado.
### Base de datos
- **001 a 004** y pasaje de datos de la versión 1.

## [1.2.0] · 2026-12-01
### Agregado
- Buques, sondajes y combustible de la operación, detenciones y modo por tramo.
- Zarpada y ventana meteorológica sobre la derrota.
- Cinco servicios de pronóstico independientes y menos consultas a Open-Meteo.

## [1.1.0] · 2026-11-25
### Agregado
- Planilla de derrota tipo OpenCPN, GPX, exportación PDF/Excel, chart plotter con GPS y regla.
- Batimetría NOAA solo sobre el agua.
### Quitado
- AIS en vivo (el servicio de AISStream no respondía).

## [1.0.0] · 2026-11-25
- Primera versión: pronóstico de un punto con varios modelos, ventanas y comparación de fuentes.

---

## Commits de cada versión

En GitHub, cada commit se ve en `https://github.com/Fetchegaray/prevision-meteo/commit/<commit>`. Para etiquetarlas en GitHub: **Releases → Draft a new release → Choose a tag** (por ejemplo `v2.6.1`) **→ Target: el commit de la tabla**.

| Versión | Commit | Fecha |
|---|---|---|
| 1.0.0 | a934b96 | 2026-11-25 |
| 1.1.0 | 5d357fd | 2026-11-25 |
| 1.2.0 | e6e0ba6 | 2026-12-01 |
| 2.0.0 | 154f663 | 2026-12-04 |
| 2.1.0 | 3a65faf | 2026-12-04 |
| 2.2.0 | c194440 | 2026-12-07 |
| 2.3.0 | d10f9ba | 2026-12-07 |
| 2.4.0 | 26a1e4c | 2026-12-07 |
| 2.5.0 | 652ebe3 | 2026-12-08 |
| 2.5.1 | 68d48b4 | 2026-12-08 |
| 2.5.2 | 8f279be | 2026-12-08 |
| 2.6.0 | 473065a | 2026-12-08 |
| 2.6.1 | 29bd4bc | 2026-12-08 |
| 2.6.2 | af59c1a | 2026-12-08 |
| 2.6.3 | c2ec731 | 2026-12-08 |
| 2.6.4 | 96d5f64 | 2026-12-08 |
| 2.6.5 | 3eae2c0 | 2026-12-08 |
| 2.6.6 | 5cfb930 | 2026-12-08 |
| 2.6.7 | fb30579 | 2026-12-08 |
| 2.7.0 | 2bf47ee | 2026-12-08 |
| 2.7.1 | e23459e | 2026-12-08 |
| 2.7.2 | 652827d | 2026-12-08 |
| 2.8.0 | a02a38f | 2026-12-13 |
| 2.8.1 | c5c1bb1 (base: prevision-datos fc76218) | 2026-12-17 |
| 2.8.2 | 8c12cb2 (base: prevision-datos 0368633) | 2026-12-17 |
| 2.9.0 | 7059969 (base: prevision-datos 72901bb) | 2026-12-22 |
