# Misión Diagnóstico 2.º Secundaria · Computación

Quiz interactivo para el diagnóstico de Computación de 2.º de secundaria (Colegio de
Cervantes). Los alumnos responden 30 reactivos (4 opciones A/B/C/D) en una página
divertida guiada por DonBOT 🤖 y obtienen su resultado al instante. Publicado en
GitHub Pages con el GitHub de Don Profesor (`donprofesor4-maker`).

Las respuestas se guardan en la **misma** hoja de Google del diagnóstico de 4.º
("Diagnóstico Informática 4to"), en la pestaña **`Respuestas 2do Sec`**. El de
4.º (pestaña `Respuestas`) no se toca.

## Archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Quiz autónomo (vanilla JS, sin dependencias; 30 reactivos con 4 opciones barajadas por intento) |
| `apps-script.gs` / `Code.gs` | Código de Google Apps Script (backend que rutea por `grado`: "4to" → `Respuestas`, "2do" → `Respuestas 2do Sec`; crea la pestaña si no existe) |

## Página viva

- HTTPS: `https://donprofesor4-maker.github.io/diagnostico-2do-secundaria/`

## Estado actual (conectado)

- Web app Apps Script: "Misión Diagnóstico 4to" — deployment activo (misma URL
  `/exec` que el 4.º) apuntando a **Versión 3** (código nuevo con ruteo por `grado`).
  El deployment se actualizó ("Actualizar implementación") eligiendo **Nueva versión**, sin cambiar el ID de implementación, así el 4.º sigue sirviéndose por la misma URL.
- Hoja: "Diagnóstico Informática 4to" → pestaña `Respuestas 2do Sec` (creada
  automáticamente por el backend al primer envío de `grado:"2do"`).
- `SCRIPT_URL` en `index.html` apunta a la URL `/exec` compartida.
- Flujo E2E probado: envío `text/plain` → doPost → crea/escribe en `Respuestas 2do Sec` → pantalla "¡Listo, gracias!".

## Cómo conectar la hoja de respuestas (Google Sheets)

1. Abre [script.google.com](https://script.google.com), el proyecto "Misión Diagnóstico 4to"
   y pega el contenido de `apps-script.gs` en `Code.gs` (ya está el ruteo por `grado`).
2. El Google Sheet ("Diagnóstico Informática 4to") queda vinculado.
3. **Implementar > Administrar las implementaciones > Editar** del deployment activo:
   - **Ejecutar como:** Yo (tu cuenta)
   - **Acceso:** Cualquier usuario (incluso anónimo) — los alumnos no necesitan cuenta de Google.
   - Cambia **Versión** a **Nueva versión** y pulsa **Implementar**. El ID de
     implementación (`AKfycbw_nyQ7Fpl_c4O54AAAoDqGEZfQF6hG0Keufeni7CTn6Hb16xPugSdN5w9gZ3VllITMRw`)
     y la URL `/exec` no cambian, así el 4.º no se rompe.
4. Copia la URL que termina en `/exec` y, si hace falta, ajústala en `index.html`.

> Si `SCRIPT_URL` está vacía, el quiz igual funciona: el alumno descarga un
> respaldo `.json` y se lo entrega a la profe.

## Análisis de resultados (pandas)

Usando la pestaña `Respuestas 2do Sec` (hay que publicarla en la web o usar la
cuenta autenticada para leerla):

```python
import pandas as pd

SHEET_ID = "1wwJlmFvbqBqhcpGmK5LAU2H8dJNTggrCzU43gY6LCEE"
# Publica la hoja en la web (Archivo > Compartir > Publicar) o lee con su cuenta:
url = f"https://docs.google.com/spreadsheets/d/{SHEET_ID}/gviz/tq?tqx=out:csv&sheet=Respuestas%202do%20Sec"
df = pd.read_csv(url)

print("Alumnos por grupo:")
print(df["grupo"].value_counts())
print("\nPromedio de aciertos por grupo:")
print(df.groupby("grupo")["aciertos"].mean())
```

## Desplegar cambios

```bash
git add -A && git commit -m "..." && git push
```

GitHub Pages publica automáticamente desde la rama `main`.
