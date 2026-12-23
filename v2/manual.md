# Previsión meteorológica · Manual de usuario

Versión 2 · diciembre 2026. La app pronostica viento, ráfagas, ola, lluvia, visibilidad, corriente y visibilidad bajo el agua para puertos, fondeaderos, rutas de navegación e inspecciones subacuáticas, y organiza el trabajo en operaciones.

## Ingreso y seguridad

### Primer ingreso
1. Entrá con el correo y la contraseña inicial que te pasó el administrador.
2. Activá el segundo factor: escaneá el código QR con una app de autenticación del celular (Google Authenticator, Microsoft Authenticator u otra) y cargá el código de 6 números. Si no podés escanear, cargá a mano la clave que aparece debajo del QR.
3. Elegí tu propia contraseña: 10 caracteres o más, con letras y números, distinta de la inicial. Hasta que la cambies no ves ni guardás datos.

### Ingresos siguientes
Correo, contraseña y el código de 6 números de la app de autenticación. Si el código no entra, esperá el siguiente (cambia cada 30 segundos) y revisá que la hora del celular esté en automático.

### Mantener la sesión
Con «Mantener la sesión en este equipo» la sesión sigue abierta al cerrar el navegador. Sin tildarlo, se cierra al cerrar el navegador. La app cierra la sesión sola después de 8 horas sin uso.

### Perdí el celular o el segundo factor
Pedile al administrador «Nueva contraseña…» con «Reiniciar también el segundo factor». Al volver a entrar activás el segundo factor de nuevo.

### Sin iniciar sesión
«Seguir sin iniciar sesión» permite consultar el pronóstico. Lo que hagas queda solo en ese navegador. Para pasarlo a otro equipo usá Herramientas → Datos y configuración → Exportar configuración.

### Salir
Botón «Salir» arriba a la derecha. Si hay cambios pendientes, la app termina de guardarlos antes de cerrar.

## Pantalla y navegación

- Barra superior: hora de la última actualización, próxima actualización automática (cada hora, a los 2 minutos), estado de la sesión y «Actualizar ahora».
- Menú: Inicio, Operaciones, Consulta rápida, Biblioteca, Herramientas y Ayuda.
- Estado de la sesión: «Conectado», «Guardando…», «Guardado hh:mm», «Cambios sin guardar…» o «Sin conexión: cambios pendientes» (reintenta solo).
- Con la sesión iniciada todo se guarda automáticamente en la base de datos de tu empresa, a los pocos segundos de cada cambio.
- Colores de estado: verde Apto, amarillo Marginal, rojo No apto, gris Sin dato o noche.

## Inicio

La app siempre abre en Inicio. Muestra tu nombre, empresa, plan y rol; las operaciones activas y planificadas (tocá una para abrirla); los lugares guardados (tocá uno para consultar su pronóstico) y el estado de Windguru. Botones «Nueva operación» y «Consulta rápida». Si otra empresa te compartió una operación, Inicio lo avisa: las invitaciones para aceptar o rechazar y lo que recibiste en la última semana, con el botón «Abrir».

## Operaciones

Una operación reúne todo un trabajo: tipo, buque, perfil de límites, derrota, ventanas de tiempo, combustible, seguimiento y cierre.

### Crear una operación
Operaciones → «Nueva operación». Completá nombre, tipo (Remolque, Navegación, Inspección subacuática, Fondeo / maniobra, Otra), perfil de límites, buque y, si querés, una derrota guardada. El tipo sugiere el perfil: remolque y navegación usan el de remolque, inspección el de buceo, fondeo el de fondeo. «Editar datos» cambia todo esto después; «Eliminar operación» la borra.

### Estados
Planificada, Activa, Cerrada o Cancelada. Se cambia con el selector del encabezado. La lista de Operaciones filtra por «Activas y planificadas», «Cerradas» o «Todas».

### Paso 1 · Planificar
Se arma la derrota en la planilla y en la carta.
- Agregar waypoints: tocá la carta en orden, usá el buscador o los lugares guardados. Arrastrá los marcadores para moverlos.
- Planilla de derrota: cada fila es el tramo que llega a ese waypoint, como en OpenCPN. Columnas: marcación °T de carta (si la dejás vacía se usa la calculada loxodrómica), distancia del tramo y total, latitud y longitud, TEC (tiempo estimado del tramo), velocidad, ETA, detención en el waypoint, ETD y notas.
- Coordenadas: acepta 38° 02.4' S o -38.04.
- Velocidad: «General» (una para toda la ruta) o «Individual por tramo»; en individual, un tramo vacío usa la general. Hay velocidad general y velocidad remolcando, y cada tramo tiene su modo (navegando o remolcando). Sin velocidad se ven distancias y marcaciones, pero no TEC, ETA ni pronóstico por hora de paso.
- Detenciones: Fondeo, Inspección subacuática, Espera de ventana, Maniobra o Puerto, con su duración.
- Partida: en hora local o UTC.
- «Invertir ruta» y «Borrar ruta».
- La columna Windguru del waypoint lo suma a los puntos de Windguru.

### Paso 2 · Meteorología
Tiene pestañas. Si la operación tiene menos de dos waypoints se analiza como punto; con ruta, se analiza la travesía.
- Ventanas de tiempo: lapsos con nombre (desde, hasta) evaluados con el perfil. La ventana activa acota el pronóstico de todas las pestañas. «Ventana desde la zarpada actual» crea una desde la partida; «Buscar la primera ventana que cumpla» busca el primer lapso apto.
- Resumen: valores actuales (viento medio, ráfagas, Hs, lluvia, visibilidad por niebla, temperatura de agua y aire), gráfico de viento, ráfagas y ola, y en ruta el resumen de la travesía.
- Pronóstico detallado: tabla hora por hora; en ruta, por hora de paso o por punto de la ruta.
- Fuentes · Windguru y Windy: qué dice cada modelo en la hora elegida, la tabla de Windguru y el mapa de Windy centrados en el waypoint elegido.
- Bajo el agua: corriente y visibilidad bajo el agua (ver «Bajo el agua»). Trabaja sobre un punto: elegí el waypoint y «Analizar este waypoint como punto»; «Volver a la ruta» recupera la travesía.
- Cruce a criterio: tildás qué variables cruzar; el gráfico comparte el eje de tiempo (sombreado: horas no aptas; gris: noche) y la tabla resume cada waypoint. Se guarda en la operación y se exporta.

### Zarpada y mejor hora de salida (ruta)
Con la zarpada y las velocidades, la app ubica al buque hora por hora sobre la derrota y toma el pronóstico ponderado de ese lugar y esa hora (bitácora prevista). «Ventana requerida (h)»: horas seguidas desde la zarpada que tienen que cumplir el perfil; si supera la travesía, el resto se evalúa en el destino. «Buscar primera zarpada que cumpla» la encuentra sola. «Mejor hora de salida» colorea cada hora posible: toda la ruta apta, algún tramo marginal, algún tramo fuera de límite o sin pronóstico.
En la tabla de tramos: Recibido / Ola por indica desde dónde llega respecto de la proa (proa, amura, través, aleta, popa); Coincid. indica cuánto coinciden los modelos.

### Paso 3 · Combustible
Elegí el buque, lo que hay a bordo al zarpar (litros o m³), la reserva mínima al llegar (%), moneda y precio por litro.
- Cálculo: navegando y remolcando = horas del tramo × (máquinas principales del modo + generador); detenciones = horas × generador.
- Ajuste por meteorología: suma un porcentaje a las máquinas principales solo en las horas con viento u ola de proa o amura sobre los umbrales.
- Ajuste del buque por sondajes: multiplica todo por el factor calculado en Biblioteca → Buques.
- La tabla da horas, litros por etapa, total en L y m³, y costo.

### Paso 4 · Seguimiento
Chart plotter con GPS del celular o tablet. «Iniciar GPS» (permití la ubicación), «Detener», «Pantalla completa». Muestra SOG, COG, posición, próximo waypoint, rumbo y distancia al WP, desvío (XTE), ETA y destino. «WP anterior / siguiente», «Borrar estela», «Seguir el buque», «Pronóstico en mi posición» y radio de llegada (nm). Mantiene la pantalla encendida mientras navega. Es una herramienta de apoyo: no reemplaza el equipamiento de navegación reglamentario.

### Paso 5 · Cierre
«Exportar informe» y «Cerrar la operación». Una operación cerrada se puede reabrir. Al cierre conviene cargar el sondaje del viaje en el buque para mejorar el ajuste de consumo.

### Archivos de la operación
Panel dentro de cada operación:
- Ruta: abrir, renombrar o eliminar una ruta guardada; guardar la actual; importar GPX, Excel o CSV; exportar GPX (OpenCPN) y KML (Google Earth).
- Informes: exportar PDF o Excel, imprimir el resumen y copiar el enlace.
- Operación completa: exportar e importar en .json (ruta, perfil de límites y datos). Importar crea una operación nueva.

### Cámaras en la operación
Panel «Cámaras»: elegí el perfil de cámaras de la operación y se ven ahí mismo. «Administrar cámaras» lleva a Herramientas → Cámaras.

## Consulta rápida

Pronóstico de un punto sin crear operación. Buscá un puerto, fondeadero, zona o coordenadas (por ejemplo «Puerto Quequén», «-38.58, -58.70» o «34°58' S 055°04' W») o tocá la carta. Cargá la profundidad si vas a usar el análisis bajo el agua. «Guardar en lugares» lo suma a la Biblioteca. «Spot público de Windguru»: vacío usa el más cercano.
Barra de control: perfil de operación; ventana de 72 h, 10 días o personalizada (desde / hasta); criterio Ponderado o Conservador; Exportar PDF / Excel, Copiar enlace e Imprimir resumen.
Muestra veredicto, ventanas operativas (franja de colores; tocá una hora para ver el detalle), gráfico, tabla horaria y comparación de fuentes.

## Perfiles y límites

Cada perfil (por ejemplo buceo, remolque, fondeo) tiene límites: viento máx. (kn), ráfaga máx. (kn), Hs máx. (m), lluvia máx. (mm/h), visibilidad mín. (nm), corriente máx. (kn), visibilidad bajo el agua mín. (m) y «Solo horas de luz».
- Apto: todo dentro del límite.
- Marginal: algún valor llega al 80 % del límite (en mínimos, menos de 1,25 veces el mínimo).
- No apto: algún valor supera el límite. La app dice cuál.
- Noche: con «Solo horas de luz», las horas de noche no cuentan como aptas.
Se editan en Biblioteca → Perfiles de trabajo. «Restaurar valores del perfil» vuelve a los de partida. Los valores de partida son orientativos: ajustalos al buque, al equipo y al plan.

## Cómo se calcula el pronóstico

- Viento, ráfagas, lluvia y visibilidad: 7 modelos de Open-Meteo (ECMWF y otros), MET Norway y NOAA GFS, más Windguru si está habilitado.
- Ola: 4 modelos de oleaje de Open-Meteo Marine, NOAA WaveWatch III y Windguru.
- Ponderado: promedio con más peso a los modelos de mejor desempeño global (ECMWF primero). Conservador: toma el peor valor entre todas las fuentes.
- Rango entre modelos: banda del gráfico que muestra cuánto difieren.
- Confianza: alta hasta 3 días, media hasta 6, baja después. Avisos «Menos exacto» (plazo largo) y «Sin actualizar» (datos viejos o sin conexión).
- Se actualiza solo cada hora; «Actualizar ahora» fuerza la consulta.
- Carta: OpenStreetMap, señalización náutica de OpenSeaMap y batimetría NOAA (solo agua). La regla mide distancia y rumbo entre dos puntos.

## Bajo el agua

Módulo para inspecciones subacuáticas, sobre un punto y con su profundidad.
- Corriente corregida: corriente del modelo (incluye marea) × factor local. «Hacia» es hacia dónde fluye.
- Visibilidad bajo el agua = agua limpia ÷ (1 + turbidez). La base de agua limpia sale del satélite (transparencia NOAA VIIRS, 4 km) o, mejor, de lo que reportan los buzos. La turbidez suma: sedimento que levanta la ola según la profundidad (unas 18 h de arrastre; sobre 12 cm/s en el fondo levanta sedimento fino), agua turbia que llega desde un río o estuario («Agua turbia llega desde»; en el Río de la Plata se elige oeste solo) y lluvia de 72 h.
- «Visibilidad de partida» se usa solo si no hay dato satelital ni observaciones.
- Corrección local de corriente: cargá observaciones (fecha, horario, corriente mín./máx., método: cronómetro, correntómetro, buzo con cabo y boya, deriva GPS). Se usan las tomadas a menos de 5 km; el factor es la mediana de medida / modelo; con 3 o más por sentido (este y oeste) calcula uno por sentido. Descarta horarios con menos de 0,3 kn en el modelo. Modos: Automático, Manual o Sin corrección.
- Calibración de visibilidad: cargá la visibilidad observada por los buzos. Con 5 o más observaciones por sitio la estimación empieza a ser confiable. Es una estimación experimental.

## Biblioteca

### Buques
Alta, edición y baja de buques: nombre, tipo (ASD, Convencional, Otro), matrícula o MMSI, unidad de consumo (L/h o m³/h), consumo del generador, de máquinas principales navegando y remolcando, velocidades típicas y notas. «Mostrar buques dados de baja» los vuelve a listar.
Sondajes y consumo real: registros por viaje o parte diario con lo que había a bordo al inicio y al final, la carga recibida y las horas navegando, remolcando y detenido. Consumo real = inicio + carga − final. El ajuste es la mediana de real / estimado. Con 3 o más registros que mezclen modos, la app sugiere consumos por modo y vos decidís si los adoptás. La flota no tiene caudalímetros: el consumo se estima con sondajes.

### Lugares
Lugares guardados con nombre, latitud, longitud, profundidad y casilla Windguru. Se agregan desde Consulta rápida con «Guardar en lugares». Windguru tildado descarga su pronóstico en las coordenadas exactas (máximo 10 puntos).

### Perfiles de trabajo
Límites de cada perfil (ver «Perfiles y límites»). Se guardan en la base de tu empresa.

### Rutas guardadas
Lista con nombre, cantidad de waypoints, distancia y velocidad. Se abren desde una operación (Archivos de la operación) o desde la planilla.

## Herramientas

### Windguru y Windy
Windguru por API (plan PRO): puntos elegidos (lugares tildados, waypoints marcados y «Agregar este punto»), con origen, posición, fecha de descarga y estado. «Peso de Windguru en el ponderado (%)». Cada punto pesa completo hasta 8 MN y pierde peso hasta los 25 MN. Volver a consultar un punto ya usado no gasta ubicaciones del mes. «Descargar ahora» pide la descarga al servidor (tarda 1 o 2 minutos; se puede pedir cada 10 minutos). Un interruptor general activa o desactiva Windguru para toda la empresa.
Windy: mapa con capas de viento, ráfagas, olas, lluvia y corrientes. También el spot público de Windguru más cercano.

### Cámaras
Cargá las cámaras (nombre, buque, tipo de vista, dirección https, notas) y armá perfiles con una o varias. «Un perfil por buque» los crea solos. Tipos de vista: página del grabador o de la nube, flujo HLS o imagen que se refresca cada 5 segundos. El navegador no reproduce RTSP directo: usá la página o el flujo que publica el grabador, la nube del fabricante o un puente de video (go2rtc, MediaMTX). La dirección no puede llevar usuario ni contraseña.
EZVIZ sin equipos extra: en open.ezvizlife.com (mismo usuario de la app EZVIZ) creá una aplicación en «My Application», copiá AppKey y Secret, pegalos y «Conectar». El Secret no se guarda; la dirección de video dura 720 días. Para cortarla, eliminá la cámara y desactivá la aplicación en EZVIZ.

### Exportar PDF / Excel
Elegí qué secciones incluir y la meteorología a exportar. El Excel lleva una hoja por sección; los gráficos van solo en el PDF.

### Datos y configuración
Exportar o importar toda la configuración en un archivo, y cerrar sesión. Con sesión, todo vive en la base de tu empresa.

### Centro de control
Para mostrar la app en pantallas adicionales: el monitor externo de una PC, una TV por HDMI o una TV por WiFi. Hace falta el módulo «Centro de control». Funciona mejor en Chrome o Edge.

**En cada PC:**
1. Herramientas → Centro de control → «Unir este equipo a la sala de control». Poné un nombre al equipo, por ejemplo «PC puente».
2. «Detectar pantallas»: el navegador pide permiso para ver las pantallas. Una TV conectada por HDMI aparece como una pantalla más.
3. «Abrir pantalla en …» abre una ventana en esa pantalla. Adentro tocá «Pantalla completa» (o F11). «Abrir todas» abre una por pantalla.

**Equipo principal:** solo el principal decide qué muestra cada pantalla de cada PC y de cada TV. «Hacer principal a este equipo» le pasa el rol (pueden hacerlo titulares, administradores y planificadores). El principal puede permitir o no que otras PC se unan. Si una pantalla muestra «La operación abierta en el equipo principal», cambia sola cuando el principal abre otra operación. Si el principal no tiene ninguna operación abierta, la pantalla lo avisa: abrí una en la PC principal o elegí una operación fija para esa pantalla.

**Si las opciones de las pantallas aparecen en gris:** este equipo no es el principal. Tocá «Unir y hacer principal a este equipo» en el aviso de «Pantallas» (o «Hacer principal a este equipo» si ya está unido) y se habilitan.

### Configurar una pantalla de la sala
En «Pantallas», solo desde el principal:
- Contenido: la operación abierta en el principal, una operación fija o la consulta rápida de un lugar.
- Paneles: se tildan de la lista. Operaciones activas; clima (veredicto, condiciones actuales, gráfico, pronóstico hora por hora, ventanas y mejor salida, fuentes, Windy, bajo el agua, cruce a criterio); navegación (carta con la ruta y el buque, seguimiento en vivo, bitácora prevista, planificación); flota (combustible en vivo, combustible por tramo, cámaras) y consulta rápida.
- Mosaico: 1, 2, 4 o 6 paneles a la vez.
- Rotación: si hay más paneles que lugares, los muestra por grupos cada 15 s, 30 s, 1 o 2 minutos. Todos los paneles se cargan al abrir la pantalla y la rotación espera a que el grupo siguiente esté listo, así que la primera vuelta puede tardar un poco más.
- En TV con poca memoria conviene usar 1 o 2 paneles a la vez.
- Si un panel no entra: «Se desplaza solo» (baja despacio, espera abajo y vuelve arriba; si lo movés a mano se detiene 20 segundos), «Se achica para que entre» (nada se desplaza; con mucho contenido, como una bitácora larga en un lugar chico, la letra puede quedar muy chica) o «Queda la barra para moverlo a mano».
- Si mientras configurás una pantalla otra PC se conecta o da señales de vida, lo que estabas cambiando no se pierde; el botón avisa «Guardar (hay cambios sin guardar)».
- Tamaño de letra: de 80 % a 200 %, para leer de lejos.
Al tocar «Guardar», la pantalla se actualiza en el momento (la TV, en hasta 15 segundos). Si cambian los datos (una operación, la corrección de combustible, un buque), las pantallas también se actualizan solas: la TV en hasta 15 segundos y las PC en hasta 20, sin recargar. Las pantallas solo muestran: no guardan cambios.

### Mover y controlar las pantallas
**Con el control remoto o el teclado:** con ← y → elegís un panel (queda marcado con un borde) y con ↑ y ↓ lo desplazás. Con el control con puntero (LG Magic Remote), poné el puntero sobre el panel y usá la rueda.

**Controlar una pantalla desde la PC principal:** en la tarjeta de una TV o de una pantalla de otra PC, tocá «Controlar». Aparece un dibujo de su mosaico:
- Tocá un panel para mostrarlo y marcarlo en la pantalla.
- Con la rueda del mouse sobre el panel, o con ▲ ▼, lo desplazás. «⤒ Arriba» lo vuelve al principio.
- Mientras lo controlás, la rotación se detiene 2 minutos; «Seguir con la rotación» la retoma antes.
- La primera orden puede tardar hasta 4 segundos; después responde enseguida.
- Lo pueden usar el titular, el administrador o el planificador. Necesita el SQL 012 en la base.
- Para usar un solo mouse en varias PC con Windows, también sirve «Mouse without Borders» (gratis, dentro de PowerToys de Microsoft): pasás de una PC a otra llevando el mouse al borde de la pantalla.

### Posición estimada por horario
Si no llega posición del buque (de a bordo o del GPS del equipo) desde hace 30 minutos, la carta y la planilla de derrota muestran dónde debería estar según la partida y las velocidades de la ruta:
- El último waypoint pasado queda marcado en la carta («Estimado: …») y en la planilla; el siguiente, resaltado más suave.
- El tramo en curso se ve punteado, con un punto en la posición estimada.
- Una nota indica hacia qué waypoint navega y a qué hora llegaría, o si está en una detención o ya arribó.
- Se actualiza cada minuto. Cuando vuelve a llegar posición real, la estimación desaparece.

### Guía de armado de la sala
En Herramientas → Centro de control, «¿Cómo lo querés armar?» muestra los pasos para cada caso: una PC con monitor extra o TV por HDMI, una PC con una o varias TV por WiFi, y varias PC con una principal y otras secundarias. Solo pueden unirse PC con un usuario de la misma empresa: desde otra empresa no se ve ni se puede tocar la sala. Las PC secundarias no necesitan estar en la misma red: se conectan a través de la app.

### TV por WiFi
Vale para el Centro de control.
- Cualquier TV con navegador: abrí en la TV la dirección que muestra el centro de control (termina en «?tv»). Aparece un código de 6 números; escribilo en «Vincular TV». La TV queda vinculada 24 horas, solo para ver, sin usuario. Después hay que vincularla de nuevo. «Desvincular TV» la corta antes.
- Chromecast, Google TV o Android TV: «Transmitir a Chromecast / Google TV» elige la TV desde Chrome y la vincula sola. Otra forma: abrí una pantalla y usá el menú de Chrome ⋮ → Transmitir… → Transmitir pestaña.

### Posición en vivo del buque
En el paso Seguimiento, el equipo de a bordo (tablet o celular con GPS) tilda «Compartir mi posición con la sala de control». Mientras el GPS esté activo y la operación abierta, manda posición, velocidad y rumbo cada 30 s; con Starlink a bordo alcanza. En tierra, la carta y el seguimiento de esa operación muestran el buque real, su estela y el desvío. Las posiciones se guardan 14 días.

### Combustible en vivo
Paso Combustible y panel de pantalla: a bordo a la zarpada, consumido hasta ahora, a bordo ahora (estimado), estimado al arribo y el perfil de consumo del buque. Lo consumido se calcula con la posición de a bordo: horas navegando, remolcando (según el modo del tramo) y detenido, por el consumo del buque y el ajuste por sondajes. Si todavía no llegan posiciones, se calcula con la planilla y la hora.

### Seguridad
Solo para el administrador de la plataforma. Muestra el estado del servidor que informa el monitor de ciberseguridad (disco, memoria, certificado, actualizaciones, IPs bloqueadas, integridad de los archivos) y los incidentes, con su gravedad, el análisis de la IA y lo que el monitor ya hizo solo, por ejemplo bloquear una IP. Cada incidente se marca como resuelto o como falsa alarma. En «Respuesta a incidentes» se pueden cerrar las sesiones de un usuario o bloquearlo. Si una cuenta parece robada: cerrale las sesiones o bloqueala, y después ponele una contraseña inicial nueva y reiniciale el segundo factor desde Cuenta y usuarios.

### Cuenta y usuarios
Tus datos, rol, plan y módulos; cambio de contraseña (12 caracteres o más). Para titulares y administradores, la administración de usuarios (ver «Usuarios, roles y modos»). Para el administrador de la plataforma, también las empresas. Al pie, los últimos movimientos (auditoría).

### Compartir operaciones
Pasa una operación completa a otro usuario de la plataforma, sin descargar ni mandar archivos. La copia queda en la empresa de ese usuario y la ve todo su equipo.

1. Elegí la operación y escribí el correo exacto del destinatario. Tocá «Buscar destinatario». Si está en varias empresas, elegí a cuál va.
2. Elegí los cambios:
   - **Compartidos:** las dos empresas trabajan sobre la misma operación. Lo que cambia una (derrota, ventanas, estado, buque, perfil, partes de combustible, mediciones) le llega a la otra. La app trae los cambios sola cada minuto y medio, cuando no tenés nada sin guardar.
   - **Independientes:** se hace una copia y cada empresa sigue por su cuenta.
3. Tocá «Compartir». Si la empresa tiene que esperar aceptación, al otro le llega una invitación (la acepta su titular o su administrador). Si no, la copia aparece directamente.

Se copian la operación, el buque, el perfil de límites (con el nombre de tu empresa entre paréntesis), los partes de combustible del buque desde un día antes de la partida y las mediciones de corriente y visibilidad tomadas a menos de 20 km de la derrota o del lugar en esas fechas. El grupo de cámaras no se copia.

En la tabla de abajo están las operaciones que compartiste y las que recibiste. Si la compartiste vos:
- **Pasar a independiente:** se corta el vínculo y cada empresa sigue con su copia.
- **Dejar de compartir:** elegís si a la otra empresa le dejás la operación (sin tu buque, tu perfil, tus partes ni tus mediciones) o se la quitás. Ojo: si el otro cargó partes en tu buque, se van con el buque.

Una operación recibida vinculada solo la puede compartir la empresa que la creó. Si borrás una operación vinculada en tu empresa, se corta el vínculo y la otra conserva la suya.

Al cerrar una operación que recibiste como copia independiente, la app te avisa qué buques y perfiles vinieron con ella y no son de tu flota, y te ofrece borrarlos. Si borrás un buque, también se borran sus partes.

**Permisos por empresa** (solo el administrador de la plataforma): para cada empresa se define si puede compartir, qué roles pueden hacerlo, excepciones por usuario («Puede compartir» o «No puede compartir» aunque su rol diga otra cosa) y si lo que comparte lo tiene que aceptar la empresa que recibe. Por defecto ninguna empresa puede compartir. El administrador de la plataforma siempre puede.

## Usuarios, roles y modos

### Roles
- Titular: todo, incluso administrar a otros titulares.
- Administrador: todo, y administra usuarios salvo titulares.
- Planificador: crea y edita operaciones, buques, lugares, perfiles, rutas y cámaras.
- Capitán: consulta todo y carga sondajes, observaciones y capturas.
- Lectura: solo consulta.
- Administrador de la plataforma: además maneja las empresas, en la Consola master.

### Alta, cambios y baja de usuarios
Herramientas → Cuenta y usuarios → Alta de usuario: correo, nombre, rol y contraseña inicial («Generar contraseña»). Pasale los datos por un canal seguro. Un compañero que ya usa otra app en la misma empresa se suma con su cuenta de siempre. Un correo de otra empresa solo lo puede sumar el administrador de la plataforma, y tampoco podés cambiar la contraseña ni el segundo factor de un usuario que pertenece también a otra empresa. En la tabla podés cambiar nombre, rol, modo y módulos, poner una contraseña inicial nueva (y reiniciar el segundo factor) y dar de baja. Dar de baja le quita solo Previsión meteorológica: en BP-cal y Tableros sigue igual. Si no le queda ninguna app, la cuenta queda bloqueada pero no se borra. La empresa tiene que tener al menos un titular.

La misma cuenta sirve para BP-cal, la calculadora de bollard pull, y para Tableros: se entra con el mismo correo, contraseña y segundo factor. El acceso a cada app se da por separado: estar en una no da entrada a las otras.

### Módulos
Los módulos son: pronóstico, operaciones, derrota, carta, combustible, flota, subacuático, Windguru, informes, centro de control, video, asistente y administración. El administrador de la plataforma define cuáles tiene cada empresa. En la columna Módulos, el titular o administrador destilda lo que un usuario no debe ver: solo aparecen los habilitados para la empresa.

### Modos de acceso
Columna «Modo» de cada usuario. Se aplica en su próximo ingreso.
- Normal: guarda según su rol.
- Solo lectura: ve y usa todas las funciones (crear operaciones, mover waypoints, cambiar límites, exportar), pero no se guarda nada: ni en la base ni en el navegador. Al salir o cerrar el navegador se descarta todo y la sesión no queda guardada en el equipo.
- Demo: igual que solo lectura, y además solo ve los menús, pestañas y funciones tildados en «Funciones de la demo» («Todas» y «Ninguna» ayudan). Una demo nueva trae todo menos Cuenta y usuarios, Datos y configuración, importaciones y descargas de archivos.
En ambos modos el usuario no puede administrar usuarios ni pedir descargas de Windguru, aunque su rol lo permita. Nadie puede cambiar su propio modo, el administrador de la plataforma siempre es normal y la empresa necesita un titular en modo normal. Arriba de la pantalla, el usuario ve un aviso con su modo.

### Empresas (administrador de la plataforma)
Las empresas, su límite de personas y las apps y módulos que tienen habilitados se manejan en la Consola master. Una empresa dada de baja deja sin acceso a sus usuarios y conserva sus datos.

## Ayuda y asistente

Botón «Ayuda» del menú o «?» abajo a la derecha. Tiene tres partes:
- Asistente: escribí tu pregunta. Responde con el manual, con lo aprendido y con lo que estás viendo en pantalla, y puede ofrecer botones para ir directo a la sección. Con 👍 la respuesta pasa a lo aprendido; con 👎 podés escribir qué esperabas y queda para revisar. Hay un límite de 60 preguntas por día por usuario y un cupo general de la IA que se renueva a las 21 h. Las preguntas sugeridas se contestan con el manual y no gastan cupo. Si el asistente con IA no está disponible o se terminó el cupo, responde buscando en el manual.
- Manual: este manual, con índice y buscador, y «Descargar manual».
- Aprendizaje (solo administrador de la plataforma): consultas con 👎 para corregir, conocimiento aprendido para editar, activar o desactivar, y alta manual de preguntas y respuestas.
En modo solo lectura o demo las consultas no se guardan ni se votan.

## Problemas frecuentes

- «Sin conexión: cambios pendientes»: no hay internet; la app reintenta sola cada 30 segundos. No cierres la pestaña hasta ver «Guardado».
- «No se pudo guardar: la sesión venció o falta permiso»: salí y volvé a entrar; si sigue, tu rol o modo no permite guardar eso.
- El código de 6 números no entra: poné la hora del celular en automático y usá el código siguiente.
- No veo un menú: los módulos de tu empresa, los tuyos o tu modo demo no lo incluyen. Consultá al administrador.
- El pronóstico dice «Sin dato»: alguna fuente no respondió; probá «Actualizar ahora».
- «Falta ejecutar …sql en Supabase»: el administrador tiene que correr ese archivo en Supabase → SQL Editor.
- La cámara no se ve: la dirección tiene que ser https y sin usuario ni contraseña; RTSP directo no funciona en el navegador.
- El GPS no arranca: permití la ubicación al navegador y usá https.

## Glosario

- Hs: altura significativa de ola (m). Tp: período pico (s).
- kn: nudos. MN o nm: millas náuticas.
- TEC: tiempo estimado del tramo. ETA: hora estimada de llegada. ETD: hora estimada de salida.
- SOG / COG: velocidad y rumbo sobre el fondo. XTE: desvío lateral de la derrota.
- Loxodrómica: derrota de rumbo constante, recta en la carta Mercator.
- Proa, amura, través, aleta, popa: de dónde llega el viento o la ola respecto del buque.
- Estoa: momento de corriente casi nula al cambiar la marea.
- ROB: combustible a bordo.
