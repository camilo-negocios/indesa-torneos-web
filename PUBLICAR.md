# Publicar los torneos INDESA 2026

El sitio está en `public/` (portada, Fútbol 9 y Fútbol de Salón). El público solo ve; el administrador
entra con «Acceso administrador» (al final de cada torneo) y sus cambios le llegan a todos.

## Direcciones y cuentas

| Qué | Dónde |
|---|---|
| Sitio | https://indesa.torneosindesa.com (`/futbol9.html`, `/futsal.html`) |
| Código | https://github.com/camilo-negocios/indesa-torneos-web |
| Hosting | Netlify, proyecto `indesatorneos` (equipo Total Sport Colombia) |
| Usuarios y marcadores | Firebase, proyecto `comunales-voleibol-sabaneta` (compartido con voleibol y baloncesto) |
| Documentos de marcadores | `torneos/indesa-futbol9-2026` y `torneos/indesa-futsal-2026` |
| Dominio | GoDaddy, `torneosindesa.com`: CNAME `indesa` → `indesatorneos.netlify.app` |

## Cambiar marcadores

Desde la web: «Acceso administrador». No hay que volver a publicar. El administrador es el mismo de
voleibol y baloncesto. Los marcadores que están en `CFG.matches` (campo `sc`) son la base; lo que el
administrador cambia en la web los reemplaza, y «Volver al original» en un partido los restaura.

## Lo que puede hacer el administrador (desde la web, sin volver a publicar)

- **Puntaje de cada torneo:** pestaña Desempates → «Puntaje del torneo» (ganar, empatar, perder jugando, perder por W.O.). Las tablas se recalculan; «Volver al original» restaura el del reglamento.
- **Fecha, hora y lugar de cada partido:** en Resultados, «Editar» o «Cargar resultado» → bloque «Programación del partido». Las semifinales y la final se programan en la pestaña Fase final con «Programar fecha, hora y lugar».
- **Tarjetas rojas:** pestaña Estadísticas → «Tarjetas rojas» (equipo, jugador, partido y observación opcionales). Se ven en Estadísticas, en el partido y en el detalle del equipo.
- **Reglamento:** pestaña Reglamento → cada sección tiene «Ocultar» / «Mostrar». Las ocultas no las ve el público; el administrador las ve marcadas. «Mostrar todas» las restaura.
- **Semifinales ocultas:** hasta que todos los partidos de la fase de grupos tengan resultado, el público solo ve los cruces (1.º A vs 2.º B…). Al cargar el último resultado aparecen los equipos solos.

## Volver a publicar

Solo si cambias el diseño, el calendario o los equipos (`public/*.html`).

    # con GitHub conectado a Netlify: se publica solo
    git add -A && git commit -m "Describe el cambio" && git push

    # sin GitHub: publicar directo
    npx netlify-cli deploy --prod --no-build --dir=public --site 75cf867f-3cbd-4f6f-adea-223b6ddafac6

## Reglas de la base de datos

`firestore.rules` contiene las reglas de voleibol, baloncesto y los dos torneos INDESA. No se publican con
`git push`: se pegan en Firebase → Firestore → Reglas → Publicar.

## Agregar otro administrador

Firebase → Authentication → Usuarios → Agregar usuario (copia su UID). Luego Firestore → colección `admins`
→ Agregar documento con ese UID como ID y un campo `correo`.
