# Remates UY 🇺🇾

Buscador web de remates de vehículos, inmuebles y otros bienes en Uruguay. Consulta fuentes públicas en cada búsqueda, sin necesidad de instalar aplicaciones ni crear una cuenta para utilizar el portal.

## Acceso público

**[Abrir Remates UY](https://codigo-basico.github.io/remates-uy/)**

- [API REST (Render)](https://remates-uy-api.onrender.com/)
- [Consulta directa de remates](https://remates-uy-api.onrender.com/buscar)
- [Documentación interactiva de la API (Swagger)](https://remates-uy-api.onrender.com/docs)

## Cómo utilizar el buscador

1. Abrir el portal desde una computadora o celular.
2. Escribir una marca, modelo, tipo de bien o palabra clave (opcional).
3. Seleccionar categoría, departamento, fecha desde/hasta, condición de precio base y fuente.
4. Presionar **Buscar remates** para consultar nuevamente las fuentes.
5. Ordenar los resultados por fecha próxima, fecha lejana o título.
6. Abrir **Ver detalles del bien** y **Ver aviso original** para consultar las condiciones oficiales.

### Filtros rápidos

| Botón | Función |
| --- | --- |
| Todos | Restablece los filtros y consulta las fuentes |
| Vehículos | Busca vehículos |
| Inmuebles | Busca propiedades |
| Otros bienes | Busca otras categorías |
| Próximos 7 días | Limita las fechas a los próximos siete días, incluyendo hoy |
| Próximos 30 días | Limita las fechas a los próximos treinta días, incluyendo hoy |
| Sin base | Muestra avisos clasificados como sin base |

Los filtros rápidos disparan una consulta nueva. **Limpiar filtros** restablece los criterios sobre los resultados actuales; presionar Buscar para actualizar los datos.

La opción de próximos remates incluye avisos sin fecha confirmada, salvo cuando se aplica un rango explícito de fechas.

## Fuentes de información

| Fuente | Estado del código |
| --- | --- |
| [IMPO](https://www.impo.com.uy/remates) | Extractor implementado; pendiente de validación integral |
| [Agencia Nacional de Vivienda](https://www.anv.gub.uy/remates) | Extractor de agenda agrupada; pendiente de validación integral |
| [El País Remates](https://remates.elpais.com.uy/) | Integración automática pendiente |
| [Dirección Nacional de Aduanas](https://www.aduanas.gub.uy/) | Integración directa pendiente |
| [BHU](https://www.bhu.com.uy/) | Pendiente |
| [Remates de Uruguay](https://www.rematesdeuruguay.com/) | Pendiente |

El portal no garantiza cobertura completa. Los enlaces a fuentes pendientes son referencias para consulta manual. Los lotes históricos de El País cargados en JSON no forman parte de la búsqueda en vivo actual.

## Arquitectura

```mermaid
flowchart TD
    A[Navegador / GitHub Pages] -->|GET /buscar| B[Render / FastAPI]
    B --> C[IMPO]
    B --> D[ANV]
    C --> B
    D --> B
    B -->|JSON y estado de fuentes| A
```

- Frontend: HTML, CSS y JavaScript sin frameworks.
- Backend: Python, FastAPI y Uvicorn.
- Cada búsqueda consulta las fuentes implementadas en paralelo; los filtros se aplican en el navegador.
- No requiere base de datos. El JSON del repositorio y el workflow diario corresponden a la modalidad anterior y no alimentan la búsqueda en vivo.
- CORS permite solicitudes desde https://codigo-basico.github.io.

## API REST

| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | / | Estado básico del servicio |
| GET | /buscar | Consulta en vivo de las fuentes implementadas |
| GET | /docs | Documentación Swagger |
| GET | /openapi.json | Especificación OpenAPI |

La respuesta de /buscar incluye:
- `registros`: avisos con título, categoría, fecha, hora, departamento, condiciones de base, detalle, fuente y URL, según disponibilidad.
- `fuentes`: estado, cantidad de registros y error de cada fuente.
- `consultado`: fecha y hora de consulta en UTC.

## Desarrollo local

Requiere Python 3 y Git.

```bash
git clone https://github.com/codigo-basico/remates-uy.git
cd remates-uy
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell (alternativa):
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn api:app --reload
```

Consultar http://127.0.0.1:8000/docs o http://127.0.0.1:8000/buscar. Para desarrollar el frontend contra una API local, ajustar temporalmente la URL de búsqueda en index.html y permitir explícitamente el origen local en la configuración CORS de api.py.

## Despliegue

### GitHub Pages

En Settings → Pages, seleccionar Deploy from a branch, rama main y carpeta / (root).

### Render

Crear un Web Service conectado al repositorio, rama main, runtime Python 3, directorio raíz vacío.

- Build Command: `pip install -r requirements.txt`
- Start Command: `uvicorn api:app --host 0.0.0.0 --port $PORT`
- Instancia: Free (sujeta a límites y condiciones de Render).

Si cambia la URL del servicio, actualizar la dirección de la API en index.html.

## Solución de problemas

- La primera consulta puede demorar más de un minuto si la instancia gratuita está suspendida. El frontend espera hasta 150 segundos.
- Si una fuente falla, revisar el estado mostrado en pantalla y los logs de Render.
- Si no aparecen coincidencias, ampliar fechas, limpiar filtros y volver a buscar.
- Si la página no refleja cambios recientes, verificar el despliegue de GitHub Pages y recargar con Ctrl + F5.
- Un HTTP 200 de /buscar no implica que todas las fuentes hayan respondido correctamente: revisar el campo fuentes.

## Limitaciones y próximos pasos

- Automatizar El País y la lectura de inventarios PDF, separando los lotes individuales.
- Ampliar fuentes y mejorar deduplicación entre portales.
- Extraer precios numéricos, moneda, fotografías y datos completos cuando estén disponibles.
- Validar los extractores y la cobertura de resultados con pruebas de integración.

## Aviso importante

Proyecto informativo independiente. Antes de ofertar, verificar el edicto original, fecha, lugar, precio, comisión, impuestos, deudas, documentación y posibilidad de empadronamiento. Un vehículo rematado no necesariamente está habilitado para circular. La información puede cambiar o estar incompleta.
