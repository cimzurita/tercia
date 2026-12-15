# Tercia

Juego de cartas de memoria para celular: descubre la carta menor o mayor de cada mano, o una del
centro, y junta tercias antes que tus rivales. Modos clásico y picante. Se juega contra la computadora
o en línea con amigos, cada quien en su celular.

Es una aplicación web instalable: un solo `index.html`, sin compilación.

Al abrir muestra un menú (contra la computadora, en línea, ajustes y reglas); la partida no empieza sola.
Durante el juego hay reacciones con frases fijas («¡Noooo!», «Ya casi…», «¡Órale!»…) que en línea ven
todos y que la computadora también usa, con vibración opcional en Android. Al terminar se voltean todas
las cartas y se marcan en verde las tercias que ya se habían visto completas y nadie juntó.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | El juego completo |
| `manifest.webmanifest` | Nombre, ícono y colores al instalarla en el celular |
| `sw.js` | Permite jugar sin conexión |
| `icons/` | Íconos (`icon.svg` es el original; los PNG salen de él) |
| `vendor/peerjs.min.js` | [PeerJS](https://peerjs.com) 1.5.5 (licencia MIT, en `vendor/peerjs-LICENSE.txt`) para el juego en línea; solo se carga al abrir «En línea» |
| `avatar.js` | Avatar de cuerpo completo en SVG con sus premios (el mismo archivo que en Monstruos del Clóset) |
| `cuenta.js` | Jugadores, partidas guardadas, ranking, amigos en línea y visor de repeticiones (vive en el repositorio `juegos`, la página central; el juego lo carga con `../juegos/cuenta.js`) |
| `supabase-config.js` | Dirección y llave pública del proyecto de Supabase (vacío = sin cuentas) |

## Jugadores, partidas y repeticiones

Cada partida terminada se guarda con su repetición: el reparto, quién empezó y cada carta que se
descubrió (1 a 2 KB). En el menú, **Partidas** muestra las últimas y **Ver repetición** la vuelve a jugar
carta por carta con todo a la vista (botones Anterior y Siguiente, barra y reproducción automática).
Funciona sin internet: las últimas 30 quedan en el celular.

Con Supabase, además hay jugador (solo un nombre, sin correo; sirve también para Monstruos del Clóset),
partidas en la nube, **Ranking** (Elo por temporadas trimestrales y por victorias) y **Amigos** (los mismos que en Monstruos del Clóset, con quién
está en línea y en qué sala, para unirte o invitarlo), **Buzón** de solicitudes e invitaciones y **Perfil** con Elo, estadísticas, logros (9 propios de Tercia más los generales), puntos G y trofeos. Es el mismo proyecto de Supabase que el de Monstruos del Clóset:
el esquema y los pasos para configurarlo están en ese repositorio (`supabase/esquema.sql` y su README).
Aquí solo hay que llenar `supabase-config.js` con los mismos datos.

**Modo espectador:** quien entra a una sala con la partida empezada se queda mirando (hasta 8), sin ver
ninguna carta escondida; al terminar pasa a la mesa si hay lugar. El protocolo de la sala subió a 3.
**Tutorial:** «🎓 ¿Primera vez? Aprende a jugar» en el inicio: partida contra dos computadoras olvidadizas
con consejos en el momento justo; la mesa espera mientras hay un consejo abierto y no se guarda.
**Logros:** solo cuentan partidas sin la computadora (las estadísticas sí cuentan todas).
**Avatar:** «🧍 Mi avatar» en tu jugador: cuerpo completo personalizable, compartido con Monstruos del
Clóset, con premios por cada logro (los de Tercia: playera del 7 que crece, collar con chile, orejas de
elefante, lentes de espejo, antifaz y guantes, tenis de rayo, reloj, aura de 12 números, pañuelo y, con el
platino, el juego de Maestro de las Tercias). Su cabeza sustituye a la carita en la mesa y en la sala.

## Juego en línea

- Uno abre **En línea → Crear sala** y comparte el código de 4 letras; los demás lo escriben en **Unirme**.
  También puede tocar **🔗 Compartir enlace**: quien abre el enlace entra directo a la sala.
- Al terminar, los invitados piden **revancha** y el anfitrión reparte otra vez con la misma mesa.
- De 3 a 6 jugadores. El anfitrión completa la mesa con la computadora y elige la memoria de cada una
  (Olvidadiza, Normal o Perfecta) y el modo.
- Los celulares se conectan directo entre sí (WebRTC). El servidor público de PeerJS solo los presenta
  (y retransmite si una red no permite la conexión directa); no guarda partidas.
- El celular del anfitrión lleva la partida: cada invitado recibe solo su mano y las cartas descubiertas,
  así que nadie puede ver cartas ajenas desde su celular. El tiempo por jugada es el del anfitrión.
- Si un invitado se sale o deja de responder 15 s, la computadora juega en su lugar. Si el anfitrión
  sale, la sala se cierra para todos. Quien llega con la partida empezada entra al terminar.
- Necesita internet; sin conexión se sigue jugando contra la computadora.

## Probar en la computadora

```bash
npx http-server -p 8080 .
```

Abre `http://localhost:8080`. La instalación y el modo sin conexión funcionan en `localhost` o con `https`.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (por ejemplo `tercia`) y sube esta carpeta:
   ```bash
   git remote add origin https://github.com/<tu-usuario>/tercia.git
   git push -u origin main
   ```
2. En GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En unos minutos queda en `https://<tu-usuario>.github.io/tercia/`.

## Instalar en el celular

- **Android (Chrome):** abre la dirección y toca **Instalar aplicación** (o menú ⋮ → *Agregar a pantalla principal*).
- **iPhone (Safari):** abre la dirección, toca **Compartir** → *Agregar a inicio*.

## Publicar una versión nueva

Cambia `VERSION` en `sw.js` (por ejemplo `tercia-v2`) antes de subir los cambios; así los celulares
que ya la tienen instalada descargan la versión nueva la siguiente vez que la abran con conexión.
