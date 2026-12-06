# Escapada (base)

Una sola base para todas las apps de viaje: una escapada de un día, un fin de semana o unas vacaciones de varias ciudades. Todo lo que cambia de un viaje a otro está en **viaje.js**; el resto (index.html) no se toca. Lo que no se pone en viaje.js, no aparece.

- **1 día** (sin `DIAS`): se ve como «Escapada a Banyoles», con el plan por horas y «Hoy».
- **Varios días** (con `DIAS`): «Día a día» con una tira de días arriba del plan; «Hoy» dice qué toca ahora y, por la noche, qué viene mañana.
- **Varias ciudades** (con 2 o más `CIUDADES`): las fotos grandes de la portada pasan a ser tarjetas de ciudad, y el mapa tiene «Ciudades» con el recorrido.

Para ver un viaje de varios días con todo encendido: abrir la app con **?ejemplo=vacaciones** (usa `ejemplo-vacaciones.js`, que sirve de modelo para copiar).

## Hacer una app nueva
1. Copiar esta carpeta con el nombre de la nueva app (se puede borrar `ejemplo-vacaciones.js`).
2. **viaje.js**
   - `PFX`: prefijo propio (por ejemplo `"tol-"`). Cada app el suyo, porque todas comparten javierov.github.io.
   - `APP`, `STATS`, `NOMBRE` (saludo; `""` = sin nombre), `ESTILO` (estilo por defecto, por ejemplo `"luminoso"`) y los textos de `T`.
   - `TRANSPORTE`: `"coche"` (ruta por carretera, «Coche aparcado» y «Carretera» en el mapa) o `"tren"`.
   - `ANF`: casa a la que se va (título, hora, nota) o `null`.
   - Un día: `ST` (paradas), `Y`, `M` (mes desde 0), `DIA`, `FIN`.
   - Varios días: `DIAS = [{f:"2026-12-11", c:"Ciudad", t:"Título", w:"Subtítulo", st:[paradas como ST], fin:minutos}]`. La ciudad es donde se duerme ese día.
   - `CIUDADES = [{n:"Girona", f:"foto", ll:[lat,lon], pais:"España", noches:2, norm:[máx,mín]}]` (`norm` = tiempo normal del mes, se ve si aún no hay previsión).
   - `RN` (rincones: el tercer dato es el número de la parada o el nombre de la ciudad), `R` (comer; el noveno dato es la ciudad), `RT`, `PLATOS` (el tercer dato, la ciudad), `LLUVIA`, `TAREAS`, `TREN` (el viaje de ida), `BN` (banner; sin `BN` se usan las fotos de las ciudades), `CARS` (fotos grandes de 1 ciudad), `VIA0`, `CAJA`, `BANY`/`BDN`.
3. **Módulos de vacaciones** (en viaje.js; si no se ponen, no aparecen):
   - `TRAYECTOS`: trenes, vuelos, buses… con fecha, horas, número y consejo. Salen en «Útil», en el día y en «Hoy». Los vuelos tienen «Estado del vuelo».
   - `RESERVAS`: alojamientos, trenes y entradas para marcar como hechos y apuntar el código (se guarda en el teléfono).
   - `GASTOS`: presupuesto por día, moneda y nota. Pestaña propia si caben (máximo 6 pestañas); si no, dentro de «Útil».
   - `MONEDAS`: conversor; la primera es la moneda del lugar. Tasas del día con internet, y las de viaje.js sin internet.
   - `EMERGENCIAS`: teléfonos que se marcan al tocarlos (y WhatsApp si se pone el cuarto dato).
   - `FOTOS_MAX`: cuántas fotos caben (por defecto 40 en un día y 300 en varios días).
4. **Diseño «Álbum de viaje»** (opcional, en viaje.js; sin esto la app se ve como siempre):
   - `DISENO="album"`: papel, polaroids, pase de abordar y timbres, como los brochures. Letras Archivo Black y DM Sans (fonts/).
   - `PORTADA={kicker:"Familia X · Feb 2027", titulo:"¡A|zarpar!", sello:["Los","Ángeles","2027"], polas:[[foto, texto, ciudad], …]}` (lo que va después de `|` sale en color; hasta 3 polaroids, que llevan a la ciudad).
   - El pase de abordar sale solo del primer vuelo de `TRAYECTOS` (`cod:["SCL","LAX"]` para las siglas) y cambia al vuelo de vuelta después de la ida; abajo, la cuenta atrás («64 días para despegar», «Día 6 de 11», «¡Hoy despegan!»).
   - Los timbres son las `CIUDADES`: `s` = sigla del timbre, `col` = color.
   - Va con cualquier `ESTILO`; pensado sobre todo para `"mar"` (Mar Mediterráneo).
5. **Cajas propias en «Útil»**: `UTIL_EXTRA=[[id, título, icono, html], …]` (el auto, el hotel, el barco, una guía para leer…). Dentro del html, `{{ic:boat}}` pone un icono de la app.
6. **Módulos de «¡A zarpar!»** (dic 2026; en viaje.js, todos opcionales — modelo en `ejemplo-vacaciones.js`):
   - `RELOJ={casa:"Santiago",tzCasa:"America/Santiago"}`: dos relojes en la portada álbum (hora del lugar y de casa; la ciudad puede llevar `tz` y `corto`).
   - `ESPECIAL=[{f, t, s}]`: saludo en la portada ese día (cumpleaños…).
   - `MALETA=[[grupo,[[id,texto],…]],…]`: lista para marcar; antes del viaje sale arriba con «Antes de salir». `TAREAS` acepta un tercer dato (fecha o nota).
   - `COSTOS={fecha:[[texto, número o "se paga allá"],…]}`: «Lo que se paga este día», en la moneda de `GASTOS`.
   - `SECRETOS={fecha:[título, texto, lat, lon, búsqueda]}` + `SECRETOS_FOTO={fecha:"foto"}` + `SECRETOS_CRED`: pestaña «Secretos» (foto borrosa y candado hasta su día) y caja en el día. Sin `SECRETOS` no hay pestaña. **Mi video** vive ahora dentro de «Fotos» (`#video` lleva ahí).
   - `LLUVIA_DIA={fecha:texto}`: plan B de ese día, arriba de «Si llueve».
   - `AUDIOS=[{id,n,src,ok,stop}]`: botón «▶ Audioguía» en la parada y caja en Útil (`ok:false` = «se está grabando»).
   - `OPINION={desde,hora,wa,quien,usos}`: «¿Cómo les fue?» desde el último día; se manda por WhatsApp.
   - `AUTO={n:"la SUV",btn:"📍 Estacioné aquí"}`: panel «¿Dónde quedó…?» con el GPS, dentro de la caja del viaje (necesita `TREN`).
   - Vuelos: `live:"LAN602"` en un vuelo de `TRAYECTOS` pone «Vuelo en vivo: retraso y puerta» (FlightAware) ese día.
   - `PORTADA.video={mp4:"video/portada-loop.mp4",foto:"fotos/portada-loop.jpg"}`: video en loop detrás del título (diseño álbum). Sin movimiento o sin internet, la foto quieta. Sumar la foto a `FILES` de sw.js (el mp4 no se guarda: va por streaming).
   - Siempre: «Cerca de mí» en Útil (farmacia, baño, cajero, café; con GPS e internet) y la ventana «Cómo instalar la app» (sale sola en el celular la primera vez; `escInst()` la abre, por ejemplo desde un botón en `UTIL_EXTRA`).
7. `T.platosTit`: otro título para la caja «Qué probar» de Comer.
8. **fotos/**: las fotos de los lugares y las ciudades con los nombres que usa viaje.js.
9. **sw.js**: cambiar `V` y `T` al prefijo nuevo y el `startsWith(...)` igual al prefijo.
10. **manifest.json** e iconos: nombre e icono de la app.
11. Antes de entregar, revisar la lista obligatoria (checklist del proyecto).

## Siempre incluido
Plan con «Hoy», mapa (**Mapbox Outdoors**, clave «Apps de viaje» en `MBK` de viaje.js (y en el `return` de VIAJE; la clave está en index.html de la-asz-q4n); solo funciona en viajes-a-la-medida.pages.dev y javierov.github.io; sin `MBK`, en otro sitio o con `MAPA:"esri"` en viaje.js, usa Esri; `?mapbox` lo fuerza para probar) con «Dónde estoy», tiempo (una previsión por ciudad, unos 15 días antes), comer, **Mis fotos** (el usuario sube las suyas, quedan en su teléfono; en un viaje largo se ordenan por día y se marcan ⭐ favoritas) y **Mi video** (se crea en el teléfono con música, de 30 a 60 s; en un viaje largo: resumen con las favoritas, o una ciudad o un día).

**Buscador con sugerencias** (desde el 6 dic 2026) en el Plan, bajo las fotos grandes: desde 2 letras y sin tildes busca paradas, ciudades y sitios para comer; al tocar uno abre la parada, el día o el punto del mapa. Es una «mejora común»: ver la nota «Mejoras comunes de las apps» en el Drive de Javier.

## Prueba de fecha
`#prueba-21-12` = día 21 a las 12:00 (`#prueba-21-1230` = 12:30). En un viaje de varios días, el número es el día del mes.

## Estadísticas
GoatCounter cuenta en github.io y en pages.dev (`?yo` deja fuera un equipo; `?de=nombre` marca una demo).

## Al cambiar algo
Subir la versión `V` de sw.js (viaje.js y las fotos se guardan en el teléfono).
