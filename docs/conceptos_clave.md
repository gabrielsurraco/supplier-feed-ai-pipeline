# Conceptos Clave del Pipeline

Referencia rápida de los conceptos más importantes del proyecto.

---

## Claims

Un **claim** es una afirmación o declaración sobre un producto que aparece en la descripción o listing.

### Tipos de claims problemáticos

| Tipo | Ejemplo | Por qué es riesgoso |
|---|---|---|
| Salud / seguridad | "Este producto es hipoalergénico" | Requiere certificación médica |
| Sostenibilidad | "100% natural", "eco-friendly", "carbono neutral" | Regulaciones ambientales estrictas |
| Especificación inventada | "Resistente al calor hasta 300°C" | Si no está en los datos del proveedor, es falso |
| Origen no verificado | "Hecho a mano por artesanos en Portugal" | El proveedor no lo confirmó |

### Claims verificados vs. no verificados

- **Verificado:** el dato está explícitamente en la fuente (`material: stainless steel` → "acero inoxidable" ✓)
- **No verificado:** el proveedor lo menciona entre comillas en las notas (`supplier states "hypoallergenic"`) → señal de alerta

En nuestro CSV, las comillas en el campo `Notes` son la señal de que algo es un claim no verificado. El pipeline los detecta con el flag `unverified_claim` y el guardrail los bloquea en el output.

---

## Guardrails (AWS Bedrock)

Un **guardrail** es una capa de filtrado que corre **fuera del modelo**, evaluando texto antes o después de que el modelo lo procese.

### Cómo funciona

```
Texto de entrada → [GUARDRAIL] → Modelo → Respuesta del modelo → [GUARDRAIL] → Output final
```

Si el guardrail detecta una violación, devuelve `GUARDRAIL_INTERVENED` y reemplaza el texto con un mensaje de bloqueo.

### Tipos de políticas

| Política | Qué evalúa | Cómo detecta |
|---|---|---|
| **Topic policy** | Significado semántico — "¿este texto habla del tema X?" | Clasificador propio, no busca palabras exactas |
| **Word policy** | Coincidencia exacta de palabras o frases | Se dispara aunque la palabra aparezca en un ejemplo de "qué no decir" |
| **Contextual grounding** | ¿El output está basado en el contexto provisto? | Requiere contexto en formato específico, no embebido en el prompt |

### Las tres formas de aplicar un guardrail

**1. `invoke_model` con params de guardrail**
Evalúa tanto el input como el output en una sola llamada. Riesgo: puede dispararse falsamente si el prompt contiene las palabras prohibidas como ejemplos.

**2. `apply_guardrail` standalone** ← lo que usamos
Vos controlás exactamente qué texto se evalúa y cuándo. En nuestro pipeline lo aplicamos solo al output generado, no al prompt.

**3. Bedrock Agents con guardrail adjunto**
El guardrail evalúa cada turno del agente automáticamente.

### Por qué usamos output-only en este proyecto

Nuestro prompt incluye la guía de marca del Knowledge Base, que menciona frases como "hipoalergénico" como ejemplos de **qué no decir**. Si aplicamos el guardrail al input, esas frases disparan falsos positivos.

La solución: aplicar el guardrail solo al listing generado, que es el único texto que llega a la tienda.

```python
# Generamos sin guardrail
listing_text = modelo.generate(prompt)

# Validamos solo el output
result = bedrock.apply_guardrail(
    source  = 'OUTPUT',
    content = [{'text': {'text': listing_text}}]
)

if result['action'] == 'GUARDRAIL_INTERVENED':
    # bloquear y no publicar
```

---

## Knowledge Base (KB)

Una **Knowledge Base** es un conjunto de documentos que el sistema puede consultar para contextualizar sus respuestas. En Bedrock, los documentos se convierten en vectores (embeddings) y se buscan por similitud semántica.

### Cómo funciona la búsqueda

En lugar de buscar palabras exactas, la KB busca **significado**. Si preguntás "¿qué tono usar en las descripciones?", retorna los chunks del documento que hablan de tono, aunque no usen esas palabras exactas.

### Lo que guardamos en nuestra KB

| Archivo | Propósito |
|---|---|
| `brand_voice_guide.md` | Tono, frases prohibidas, formato de bullets, cómo manejar datos faltantes |
| `gold_standard_listings.md` | 5 ejemplos de listings bien escritos que el modelo usa como referencia |

### Flujo en el pipeline

```
Producto extraído
      ↓
Consulta a KB: "Kitchen ceramic mug" → retorna chunks relevantes de ambos docs
      ↓
Prompt al modelo: contexto KB + datos del producto
      ↓
Listing generado y validado por guardrail
```

---

## Flags de extracción

Durante la extracción (Phase 2), cada producto recibe un array de flags que determinan si puede publicarse:

| Flag | Significado | Acción |
|---|---|---|
| `out_of_stock` | Qty = 0 o notas dicen OUT OF STOCK | No publicar |
| `price_missing` | Precio nulo o "TBC" | No publicar |
| `possible_duplicate` | Las notas sugieren que duplica otro SKU | Revisión manual |
| `unverified_claim` | Notas contienen claims entre comillas | Publicar pero guardrail activo |
| `qty_missing` | Campo qty vacío | Publicar (solo falta stock info) |

---

## Pipeline completo (Phase 7)

La función `run_pipeline(s3_key)` ejecuta el pipeline de punta a punta con una sola llamada.

### Flujo completo

```
S3 incoming/supplier_feed.csv
        ↓
[Bedrock Haiku] Extracción — normaliza cada fila del CSV a JSON estructurado
        ↓
Filtrado por flags — descarta out_of_stock, price_missing, possible_duplicate
        ↓
S3 processed/supplier_feed_extracted.json
        ↓
[Bedrock Knowledge Base] Recupera contexto de marca (brand voice + gold examples)
        ↓
[Bedrock Sonnet] Generación — produce title, description, bullets, SEO metadata
        ↓
[Bedrock Guardrail] Validación output — bloquea claims no verificados
        ↓
[Shopify API] Publica como borrador (status: draft) — requiere aprobación humana
```

### Resultados del test end-to-end (2026-06-19)

- **20 filas** en el CSV de entrada
- **15 listables** (5 saltados por flags)
- **14 publicados** en Shopify como draft
- **1 bloqueado por guardrail** (TB-0092 — "BPA free" interpretado como health claim)
- Tiempo total: ~2.5 minutos

### Productos saltados y por qué

| SKU | Flag | Razón |
|---|---|---|
| TB-0095 | `out_of_stock` | Stock = 0, reorder pendiente |
| TB-0100 | `price_missing` | Precio TBC — consultar proveedor |
| TB-0102 | `possible_duplicate` | Duplicado de TB-0101 |
| TB-0105 | `possible_duplicate` | Duplicado de TB-0104 |
| TB-0107 | `out_of_stock` | Stock = 0 |

### Caso pendiente de revisión

**TB-0092 (Stainless Steel Water Bottle)** fue bloqueado por el guardrail. La nota del proveedor dice "BPA free" — esto puede ser un claim de salud no certificado, o puede ser un hecho verificable del producto. Requiere decisión manual:
- Si el proveedor tiene certificación → agregar a los datos y regenerar
- Si no → omitir la mención y regenerar sin el claim
