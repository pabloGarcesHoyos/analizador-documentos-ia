# Analizador de Documentos

[![Pruebas](https://github.com/pabloGarcesHoyos/analizador-documentos-ia/actions/workflows/pruebas.yml/badge.svg)](https://github.com/pabloGarcesHoyos/analizador-documentos-ia/actions/workflows/pruebas.yml)

Aplicación web en Python que responde preguntas sobre políticas de facturación, contratos y documentos de identificación, y cita el pasaje que respalda cada frase.

Proyecto universitario en equipo de dos: **Pablo Garcés Hoyos y Axel Dereck Gutiérrez**. Curso Inteligencia Artificial Generativa y Sistemas Inteligentes, EAM 2026-II.

Aplicación publicada: https://analizador-documentos-v871.onrender.com. Pide iniciar sesión y no tiene registro abierto. Está en un plan gratuito que se duerme sin uso, así que la primera carga puede tardar más de un minuto.

![Respuesta con dos fuentes del corpus y el estado de un documento](evidencias/fase4/capturas_axel/axel_03.png)

*Una pregunta mixta en la URL pública. `[T1]` es el dato del registro; `[F1]` y `[F2]` son los pasajes del corpus. El correo de la sesión está cubierto.*

## Qué hace

- Responde preguntas de políticas con el documento, la sección y el pasaje de cada fuente.
- Consulta el estado de un documento `DOC-XXXX` o de una solicitud `SOL-XXXX` en un registro.
- Clasifica el texto de una factura, un contrato o un documento de identificación y dice qué campos faltan.
- Prepara un informe en Markdown que solo se escribe si el usuario lo aprueba.
- Guarda las conversaciones de cada usuario, separadas de las de los demás.
- Distingue "no hay evidencia en los documentos" de "hubo un error técnico".

No registra, aprueba, firma, cambia ni elimina documentos. Esas órdenes se rechazan y se remiten a revisión humana.

Los documentos y el registro son ficticios. Los escribió el equipo para el curso.

## Arquitectura

```mermaid
flowchart TD
    U[Usuario] --> G[Interfaz Gradio]
    G --> A[Supabase Auth: valida la sesión]
    A --> E{Enrutador por reglas}
    E -->|orden prohibida| X[Rechazo]
    E -->|falta el código| C[Pide el código]
    E -->|código DOC o SOL| M[Servidor MCP propio, solo lectura]
    E -->|pregunta de políticas| R[Recuperación híbrida]
    E -->|código y pregunta| M
    E -->|código y pregunta| R
    E -->|texto de un documento| K[Clasificador con Groq]
    R --> V[(Supabase pgvector)]
    R --> B[BM25 en memoria]
    V --> F[Fusión RRF]
    B --> F
    F --> O[Reordenamiento con cross-encoder]
    O -->|3 pasajes| L[Generación con Groq]
    L --> Z[Validación de cada frase y su cita]
    M --> S[Respuesta con fuentes]
    Z --> S
    K --> S
    S --> H[(Historial en Supabase con RLS)]
    S -->|si pide un informe| P{Aprobación del usuario}
    P -->|aprueba| W[Filesystem MCP escribe el archivo]
```

Si ninguna regla reconoce la entrada, una llamada al modelo elige entre aclarar, rechazar o buscar en las políticas.

### Decisiones de diseño

- **Las reglas van antes que el modelo.** Las órdenes prohibidas más claras y las consultas de estado se resuelven sin llamar al modelo. La frase del estado la escribe el programa con el dato del registro, así el modelo no puede inventarlo.
- **Cada frase lleva su cita y el código la comprueba.** El modelo devuelve un JSON con esquema estricto. Si una cita no existe o no es de ese turno, se pide un solo reintento; si vuelve a fallar, no se muestra el texto.
- **Los permisos viven en la base de datos.** Las tablas tienen seguridad por filas (RLS) y cada operación usa el token del usuario. La aplicación solo acepta la clave publicable de Supabase, nunca una administrativa.
- **Los modelos de búsqueda se cargan bajo demanda.** Los embeddings y el cross-encoder corren con ONNX Runtime, sin PyTorch. Se cargan para cada consulta y se liberan, porque el servidor tiene 512 MB de memoria. A cambio, cada consulta tarda más.

## Tecnologías

Python 3.13, Gradio, Supabase (Auth, PostgreSQL y pgvector), API de Groq (`openai/gpt-oss-20b`), SDK de MCP, ONNX Runtime, rank-bm25, Pydantic y pytest. Publicada en Render. No usa LangChain ni LangGraph.

## Evaluación de la búsqueda

Se compararon tres configuraciones con preguntas anotadas por el equipo: 8 de desarrollo, usadas para elegir, y 4 de reserva.

| Configuración | MRR desarrollo | Recall@3 desarrollo | MRR reserva | Recall@3 reserva |
|---|---|---|---|---|
| A. Semántica | 0,875 | 0,875 | 0,750 | 0,750 |
| B. Híbrida (BM25, embeddings y RRF) | 0,792 | 0,812 | 1,000 | 1,000 |
| **C. Híbrida con reordenamiento** | **0,938** | **0,938** | **1,000** | **1,000** |

Se eligió C. Es más lenta: 865 ms de mediana frente a 136 ms de A, medidos en Colab. Son 12 preguntas sobre un corpus de 20 fragmentos, así que las cifras sirven para comparar estas opciones entre sí y no para predecir el resultado con otros documentos.

La tabla se puede reproducir sin cuentas ni claves. Los fragmentos, sus vectores y los casos están en `app/tests/datos/`, y la prueba falla si las métricas cambian:

```bash
.venv/bin/python app/descargar_modelos.py
.venv/bin/python -m pytest app/tests/test_recuperacion.py
```

## Cómo ejecutarlo

Con Python 3.13, en Linux o macOS:

```bash
git clone https://github.com/pabloGarcesHoyos/analizador-documentos-ia
cd analizador-documentos-ia
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements-pruebas.txt
```

Con eso ya se pueden correr las pruebas. Para usar la aplicación hacen falta un proyecto de Supabase, una clave de Groq y estos pasos:

```bash
cp app/.env.ejemplo app/.env
cd app
../.venv/bin/python descargar_modelos.py
../.venv/bin/npm ci --prefix mcp_archivos --omit=dev
../.venv/bin/python app.py
```

Antes del último comando hay que completar `app/.env`, ejecutar los archivos de `app/sql/`, crear los usuarios y cargar el corpus. El paso a paso está en [`app/README.md`](app/README.md). Los modelos pesan 242 MB.

## Pruebas

```bash
.venv/bin/python -m pytest
```

Resultado del 2026-12-26 en un entorno nuevo, sin claves:

- Solo con las dependencias de Python: 543 pasan y 11 se omiten. Es lo que corre GitHub Actions en cada cambio.
- Con los modelos ONNX y el Filesystem MCP instalados: pasan las 554.

Una parte de esas pruebas revisa el estilo de cada archivo del repositorio, así que el número cambia cuando se agregan archivos.

Las pruebas contra Supabase, Groq y PostgreSQL local están marcadas aparte y no corren por defecto. Los resultados guardados de esas corridas y de la prueba en el navegador están en [`evidencias/`](evidencias/).

## Limitaciones conocidas

- El enrutador trabaja con reglas, así que una frase con otra forma puede tomar otra ruta. En la prueba ciega de 6 preguntas pasaron 5, una de ellas con observación.
- En la regresión del primer corte pasan 10 de 11 casos.
- En el servidor gratuito, una respuesta con búsqueda tardó 24 s en las pruebas.
- Los informes aprobados se descargan en el momento: el disco del servidor se borra al reiniciar.

El detalle de cada una está en [`app/README.md`](app/README.md#limitaciones).

## Más capturas

Conversación reabierta, con el informe ya aprobado y escrito:

![Conversación con el informe aprobado y escrito](evidencias/fase4/capturas/05c_reabierta_aprobada.png)

Vista en un celular de 390 por 844 px:

<img src="evidencias/fase4/capturas/06_celular_390x844_estado_doc_1002.png" alt="Consulta de estado de DOC-1002 en un celular" width="300">

## Estructura

| Ruta | Contenido |
|---|---|
| [`app/`](app/) | Aplicación, SQL, corpus, pruebas y [guía técnica completa](app/README.md) |
| [`BITACORA_PROYECTO.md`](BITACORA_PROYECTO.md) | Decisiones, experimentos, errores y [aportes de cada integrante](BITACORA_PROYECTO.md#6-aportes-de-cada-integrante) |
| [`evidencias/`](evidencias/) | Resultados de las pruebas por fase |
| [`notebooks/`](notebooks/) | Notebooks del curso y de los cortes anteriores |
| [`presentacion/`](presentacion/) | Fuente de la [presentación en PDF](app/presentacion_proyecto.pdf) |

Licencia MIT ([`LICENSE`](LICENSE)).
