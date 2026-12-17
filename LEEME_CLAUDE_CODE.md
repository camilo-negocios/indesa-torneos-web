# Torneos INDESA 2026 · sitio estático para subir a la web

## Qué es
Sitio estático (HTML, CSS y JS dentro de cada archivo; sin build ni dependencias):
- `index.html`: portada con los dos torneos.
- `futbol9.html`: Torneo INDESA 2026 – Fútbol 9.
- `futsal.html`: Torneo INDESA 2026 – Fútbol de Salón.
Cada página trae el selector de torneos arriba y las fuentes del sistema (Arial); no carga nada externo.

## Qué pedirle a Claude Code
1. Publicar la carpeta tal cual en un hosting estático (Netlify, Vercel, Cloudflare Pages o GitHub Pages) y conectar mi dominio (o subdominio, p. ej. `torneos.midominio.com`) con HTTPS.
2. No cambiar el diseño ni la lógica. La raíz del sitio es esta carpeta.
3. Dejar `index.html` como página de inicio.

## Cómo funcionan los datos
- Los datos viven en el objeto `CFG` al inicio del `<script>` de cada archivo (equipos, grupos, partidos, reglas, textos del reglamento).
- Los resultados que se editan en la página se guardan solo en el navegador de quien los edita (localStorage: `indesa-futbol9-2026-v1` e `indesa-futsal-2026-v1`). **No son compartidos**: otros visitantes no los ven.
- Para que todos vean los resultados: agregar `sc:[goles1,goles2]` (o `wo:'t1'|'t2'|'both'`, donde `t1`/`t2` es el equipo que pierde por W.O.) al partido en `CFG.matches` y volver a publicar. Ejemplo: `{id:1,phase:'grupo',g:'A',j:1,t1:'PDS',t2:'PAL',sc:[3,1]}`. Lo más simple: pedirle a Claude que actualice los resultados en el archivo.

## Reglas implementadas (confirmar con INDESA)
- Puntos: 3 ganar, 2 empatar, 1 perder jugando, 0 por W.O. (W.O. = 3–0).
- Desempate: diferencia de goles, resultado entre sí, goles a favor, partidos ganados, sorteo.
- Fútbol 9: puntos y desempates supuestos (su reglamento no los trae); intergrupos suman a la tabla por defecto (interruptor en Desempates); empates en fase final por penales.
- Fútbol de Salón: sin fechas ni horarios; se muestra por jornada.

## Después de publicar
Revisar en celular (390 px) y escritorio que carguen las seis pestañas de cada torneo.
