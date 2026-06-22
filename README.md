# Dashboard de Patrocinadores · Espresso Matutino

Dashboard de los ads/sponsors del newsletter diario. Lee la pestaña **Ad CTR** de tu Google
Sheet, la guarda en caché **una vez por semana**, y muestra KPIs, gráficas y un Q&A para
preguntarle a los datos. Todo corre en el navegador — sin servidor, sin costo, sin mantenimiento.

**Link en vivo:** se llena al activar GitHub Pages (Settings → Pages).

## Cómo conectar tu Google Sheet

1. Abre el dashboard y haz clic en **Conectar Sheet** (arriba a la derecha).
2. En tu Google Sheet: pestaña **Ad CTR** → `Archivo → Compartir → Publicar en la web`.
3. Elige la hoja **Ad CTR** y formato **Valores separados por comas (.csv)**, y publica.
4. Copia ese link y pégalo en el dashboard. Listo.

Mientras no conectes una hoja, verás **datos de ejemplo** (del screenshot inicial).

## Cómo se actualiza

- El dashboard lee tu Sheet **una sola vez por semana** y guarda los datos en el navegador.
  No vuelve a leer en cada apertura: solo cuando empieza una nueva semana (lunes).
- El botón **Actualizar** fuerza una relectura inmediata cuando quieras.
- Como el Sheet se publica como CSV, cualquier cambio que hagas en la hoja se refleja en la
  siguiente lectura automática.

## Qué columnas espera

Mapea automáticamente por nombre de columna (en español o inglés): `Date`, `Company`,
`Unique Clicks`, `Unique Opens`, `Ad CTR`, `Industry`, `Spot`, `Newsletter Link`.
Si renombras o reordenas columnas, las sigue encontrando mientras el nombre contenga la
palabra clave (ej. "Industria", "CTR", "Empresa").

## Editar el diseño

Todo vive en `index.html` (un solo archivo, sin dependencias salvo las fuentes de Google).
Hecho con el sistema de marca de Espresso Matutino (v2.1).
