# Dashboard Interactivo

Aquí está el **dashboard interactivo en HTML**. También le puse filtros, el archivo debe estar nombrado como `netflix-titles.csv` para que funicone.

## Contenido

- `dashboard.html` → tiene las visualizaciones interactivas.
- `netflix-titles.csv` → dataset original con títulos de Netflix.

## Cómo ejecutar

### Requisitos

- Tener instalado **Python 3** en su sistema.

### Pasos

1. Coloque los archivos `dashboard.html` y `netflix-titles.csv` en la misma carpeta.
2. Abra una terminal en esa carpeta.
3. Ejecute un servidor HTTP local con Python:

```bash
# Con Python 3 o superior, puede pegar directamente
python -m http.server 8000
```

4. Abra en el navegador en la dirección:

👉 [http://localhost:8000/dashboard.html](http://localhost:8000/dashboard.html)

De esta forma podrá visualizar el dashboard interactivo correctamente, porque si abre solo el HTML no le cargará el Dataset profesor.

---

## ¿Por qué en un servidor local?

Los navegadores bloquean por seguridad la carga de archivos locales (`file://...`) dentro de una página HTML mediante JavaScript.  
Esto significa que aunque el archivo `dashboard.html` y el `netflix-titles.csv` estén en la misma carpeta, el navegador no permite que acceda directamente al CSV con `fetch` u otras librerías.

Pero si levanta un **servidor local con Python**, los archivos se sirven a través de **HTTP**, que sí está permitido por el navegador.  
Esto soluciona el problema de CORS y permite que el CSV se cargado y se procese nítido sin errores.

---

## Funcionalidades del Dashboard

- **Top 10 Directores con más títulos**
- **Comparativa Series vs Películas**
- **Top 5 categorías (listed_in)**
- **Filtros dinámicos** por año de lanzamiento y país

---

## Autor

> [!TIP]
> Darmin Reyes | 2024-0170
