# OposiTAI

Plan de estudio, tests y simulacros para la oposición **TAI 2026** (Técnicos Auxiliares de Informática de la Administración del Estado, ingreso libre).

HTML, CSS y JavaScript sin dependencias ni proceso de build. El progreso se guarda en el navegador.

## Cómo funciona

**Portada.** De arriba abajo:

- **Cabecera**: días hasta el examen, páginas y temas leídos, lo leído cada día de la semana y cuándo terminas a tu ritmo. La fecha del examen y el ritmo se cambian pulsándolos; hasta que se publique la oficial, la fecha es una estimación.
- **Pendiente**: los fallos que toca repasar y los tests sin terminar (se guardan hasta seis). Solo aparece si hay algo.
- **Bloques**: cada bloque es una estantería y cada lomo un tema, más alto cuantas más páginas tiene y lleno según lo leído. Pulsar un lomo lleva a su tema.

En cada tema:

- **Número del tema**: al pulsarlo queda como leído, y otra vez lo quita.
- **Por dónde vas**: marcapáginas manual para temas a medias. Se toca el apartado o se escribe la página del PDF; la barra y el progreso se calculan solos.
- **Clase**: visto en la academia.
- **Ficha**: tengo la ficha de la academia.
- **Test**: 20 preguntas con corrección al momento. Si el tema está a medias, solo de las páginas leídas. Primero salen las que no has visto. «Dejar en blanco» pasa la pregunta sin contestarla.

Cada pregunta fallada vuelve a 1, 3, 7, 16 y 35 días; el aviso de repaso aparece en la portada. Los temas se reordenan arrastrando.

**Simulacros.** Completo (120 minutos, 80 preguntas y un supuesto de 20 a elegir entre dos), solo de lo leído, por bloque (40 preguntas, 48 minutos) y los exámenes oficiales de 2025 y 2024. Mínimo del 30 % por parte.

**Corrección**, igual en tests, supuestos y simulacros: cada acierto suma, cada error resta un tercio y en blanco no cuenta. Lo que dejas en blanco no pasa al repaso ni baja tu porcentaje de acierto; en el resultado sale aparte.

Un test o simulacro a medias se guarda solo y se retoma desde la portada. Teclado: `a`-`d` o `1`-`4` para contestar, flechas para moverse.

## Archivos

```
.
├── index.html     # la app completa, con el banco de preguntas dentro
└── README.md
```

Para ampliar o corregir preguntas basta con sustituir `index.html`. Los identificadores de las preguntas salen de su texto, así que las que no cambian conservan su historial.

Se puede abrir `index.html` directamente o publicarlo con GitHub Pages (*Settings → Pages → Deploy from a branch*, rama `main`, carpeta raíz).

## Banco de preguntas

2356 preguntas: 1926 propias sobre los apuntes de los cuatro bloques, 160 de ocho supuestos nuevos y 270 de los exámenes oficiales de 2024 y 2025. Cada una lleva explicación y casi todas, el apartado y la página donde repasarla.

- Las oficiales proceden de los cuestionarios públicos del INAP (modelo A) y se corrigen con su plantilla **provisional**. Las explicaciones son propias.
- El examen de 2025 queda fuera de los tests hasta hacerlo como simulacro, para que ese día sea nuevo.
- El simulacro completo reparte las preguntas por bloques como en las últimas convocatorias (20, 13, 23 y 24 de 80) y ofrece un supuesto de los bloques II y III y otro de los bloques II y IV.
- El reparto por bloques del simulacro está en la constante `SHARE` de `index.html`.

## Datos

No hay backend: todo está en `localStorage`. Se conserva al cerrar o recargar la página, pero cada navegador tiene el suyo: lo del iPad no pasa al Mac. Borrar los datos del sitio borra el progreso.

| Clave | Contenido |
| --- | --- |
| `tai2026-progress-v1` | Por tema: marcapáginas (`pag`, `apt`), visto sin apuntes (`vis`), avance por día (`log`), clase (`tut`/`dtut`) y ficha (`fch`). Los campos de versiones anteriores se conservan |
| `tai2026-q` | Por pregunta: veces vista, aciertos, nivel de repaso, próxima fecha y último resultado |
| `tai2026-tests` | Historial de tests y simulacros |
| `tai2026-run`, `tai2026-paused` | Test abierto y tests apartados a medias |
| `tai2026-flags` | Preguntas marcadas como erróneas |
| `tai2026-order`, `tai2026-deadlines`, `tai2026-pace`, `tai2026-start-apuntes` | Orden de temas, fecha límite, ritmo e inicio |
| `tai2026-ui-v5`, `tai2026-theme`, `tai2026-fichas0` | Bloque abierto, modo claro u oscuro y relleno inicial de fichas |

## Autora

Laura Ateca Vega · [ATKLA](https://github.com/ATKLA) · [atkla.com](https://atkla.com)
