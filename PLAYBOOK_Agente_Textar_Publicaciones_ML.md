# 📘 PLAYBOOK — Agente de Publicaciones Textar (Piloto)
**Espacio:** Volhotic Google Drive → Carpeta `18_Textar`
**Plataforma del Agente:** Claude Cowork
**Versión:** 1.0 — Julio 2026
**Estado:** Piloto con marca TEXTAR (132 SKUs). Si funciona, se replica a otras marcas.

---

## 1. OBJETIVO

Publicar en Mercado Libre los productos Textar del inventario Volhotic **copiando publicaciones existentes que ya funcionan en ML**, usando el botón oficial **"Vender uno igual"**. La copia replica fotos, título, ficha técnica y datos tal como los tiene el vendedor original (AltaGama en esta etapa), con posibilidad de mejorar algún dato puntual.

**Principio rector:** No reinventar publicaciones. Copiar lo que SABEMOS que funciona en Mercado Libre, ahorrando tiempo de creación. El matching de productos lo hacemos nosotros; la publicación la clona el agente imitando el flujo de una persona real.

---

## 2. EQUIPO Y ROLES

| Rol | Persona | Función | Herramienta |
|---|---|---|---|
| **Product Hunter** | Cristian | Busca físicamente los productos en el depósito. Confirma existencia y stock real. | App en Netlify (carga en tiempo real: "Encontrado" + Stock encontrado) |
| **Operador del Agente** | Nahuel | Releva la confirmación de Cristian desde PC. Opera el agente, supervisa el matching y las publicaciones. | Cowork + Dashboard central |
| **Agente (Claude)** | — | Ejecuta matching, clona publicaciones vía "Vender uno igual", reporta al dashboard. | Cowork |

**Flujo humano:** Cristian confirma en depósito → dato llega en tiempo real → Nahuel lo releva y da avance → el agente procesa.

---

## 3. ARCHIVOS FUENTE (carpeta 18_Textar)

### 3.1 `vol_ml_listings` — ARCHIVO MADRE 🏛️
Inventario completo del negocio. Creado inicialmente de forma manual por Franco (archivo 221), luego mejorado por el equipo.

- **Hoja "General"** (~6.313 filas): `Descripcion, SKU, Stock, Marca, EAN, Ubicacion, Piso, Zona, Estado, Observación`
- **Hoja "Copia de General"**: mismas columnas + `Categoria_nivel_1ML` a `Categoria_nivel_4ML` (categorización Mercado Libre)
- **Estados posibles:** `Encontrado` / `Publicado` / `No encontrado`
- Filtro `Marca = Textar` → **132 SKUs** (universo del piloto)

### 3.2 `vol_ml_listings_Textar_enriched_autodoc_es.XLS` — ENRIQUECIDO 🔬
Enriquecimiento de los productos Textar con scraping de autodoc.es (números de pieza y compatibilidades).

- **Hoja "Enriquecido"** (131 productos únicos): `Descripcion, SKU_Textar, Stock, OE_original_archivo, Autodoc_match, Autodoc_EAN, Encontrado, Num_OE_autodoc, OE_autodoc, Num_piezas_crossref, Numeros_pieza_limpios, Piezas_crossref_marca_numero`
- **Hoja "Match_Numeros"** (5.936 filas — TABLA CLAVE DE MATCHING): formato largo con `SKU_Textar, Descripcion, Tipo (OE/Crossref), Marca, Numero, Numero_normalizado`
- **Hoja "Info"**: metadatos del enriquecimiento

### 3.3 `Textar_AltaGama_MercadoLibre.xlsx` — SCRAPING DEL VENDEDOR OBJETIVO 🎯
Todas las publicaciones Textar de la tienda **AltaGama** en Mercado Libre (fuente a copiar).

- **3 hojas por rubro:** Discos de Freno (98), Pastillas de Freno (216), Sensores (13) = **327 publicaciones**
- **Columnas:** `Título, N° de pieza (ficha), Código OEM (ficha), Códigos en descripción, Link`
- El `Link` es la URL de la publicación a clonar con "Vender uno igual".

---

## 4. REGLA DE MATCHING (corazón del sistema)

El match entre **nuestro stock Textar** y **las publicaciones de AltaGama** se hace por número de pieza normalizado:

1. **Normalizar** todos los códigos: quitar espacios, guiones y puntos; llevar a MAYÚSCULAS.
   - Ej: `1J0 615 301 D` → `1J0615301D` | `98200 0823 0 1` → `9820008230 1` ⚠️ verificar consistencia con `Numero_normalizado` del enriquecido.
2. **Lado nuestro:** usar la hoja `Match_Numeros` (columna `Numero_normalizado`) — incluye SKU Textar propio, códigos OE y cross-references de ~38 marcas equivalentes.
3. **Lado AltaGama:** normalizar los códigos de las columnas `N° de pieza (ficha)`, `Código OEM (ficha)` y `Códigos en descripción` (pueden venir varios separados por coma).
4. **MATCH = intersección no vacía** entre ambos conjuntos de números normalizados.

**Jerarquía de confianza del match:**
- 🟢 **Alta:** coincide el SKU Textar directo (ej: 92082203) → match inequívoco.
- 🟡 **Media:** coincide un código OE (ej: 1J0615301D) → mismo producto por equivalencia OEM, validar descripción (delantero/trasero, diámetro).
- 🟠 **Baja:** coincide solo un crossref de otra marca → validar manualmente (Nahuel) antes de publicar.

**Regla anti-error:** si el match es por OE/crossref y la descripción contradice (ej: nuestro producto dice "Delantero 256mm" y la publicación dice "Trasero"), NO publicar → marcar para revisión de Nahuel.

---

## 5. PIPELINE PASO A PASO

### ETAPA 0 — Confirmación física (Cristian)
- Cristian busca el producto en depósito guiado por `Ubicacion / Piso / Zona` del archivo madre.
- Carga en la App Netlify: **Estado = Encontrado** + **Stock encontrado** (tiempo real).
- ⛔ **Ningún producto avanza sin confirmación física.** Solo se publica lo que existe.

### ETAPA 1 — Relevamiento (Nahuel)
- Nahuel monitorea las confirmaciones entrantes desde el Dashboard central.
- Da avance al agente sobre los SKUs confirmados.

### ETAPA 2 — Matching (Agente)
- El agente toma el SKU confirmado, busca sus números en `Match_Numeros` y los cruza contra el scraping de AltaGama según la regla de la Sección 4.
- **Resultado por SKU:**
  - ✅ **MATCH** → pasa a Etapa 3 con el `Link` de la publicación de AltaGama.
  - ❌ **SIN MATCH** → se registra en la lista "Sin match AltaGama" (insumo de la Etapa 5 / Fase 2).
  - ⚠️ **MATCH DUDOSO** (solo crossref o descripción contradictoria) → cola de revisión manual de Nahuel.
- Si un SKU matchea con VARIAS publicaciones de AltaGama, priorizar: (1) match por SKU Textar directo, (2) título más completo/específico, (3) a criterio de Nahuel.

### ETAPA 3 — Publicación por clonado (Agente)
- El agente abre el `Link` de la publicación matcheada en Mercado Libre.
- Usa el botón **"Vender uno igual"** e imita el flujo de una persona real: copia fotos, título, ficha técnica, descripción — TODO tal cual está (método testeado y funcionando).
- **Datos que SÍ se ajustan (los nuestros):**
  - Precio (según política de precios Volhotic)
  - Stock (el confirmado por Cristian, no el del archivo)
  - Datos de vendedor/envío propios
- **Mejoras opcionales permitidas:** corregir algún dato puntual evidente. La base es copiar; no rediseñar.

### ETAPA 4 — Reporte y cierre (Agente → Dashboard)
- Publicación exitosa → el agente reporta al **Dashboard central**:
  - SKU propio, link de nuestra publicación nueva, link de la publicación origen (AltaGama), fecha/hora, estado.
- Actualizar el archivo madre: **Estado = Publicado** para ese SKU.
- El Dashboard es el panel de Nahuel (estado general) y plataforma de Cristian (Product Hunter).

### ETAPA 5 — Sin match (Fase 2, fuera del alcance actual)
- Los SKUs "Sin match AltaGama" quedan registrados.
- En una etapa posterior se buscarán publicaciones de OTROS vendedores de ML para clonar con el mismo método.
- El pipeline es el mismo; solo cambia el archivo de scraping fuente.

---

## 6. ESTADOS DEL PRODUCTO (ciclo de vida)

```
Pendiente búsqueda → Encontrado (Cristian) → Match OK (Agente) → Publicado (Agente)
                          ↓                        ↓
                    No encontrado            Sin match / Revisión Nahuel
```

| Estado | Quién lo setea | Significado |
|---|---|---|
| Pendiente | Sistema | Aún no buscado en depósito |
| Encontrado | Cristian (App) | Existe físicamente, stock confirmado |
| No encontrado | Cristian (App) | No está en depósito → no avanza |
| Match OK | Agente | Encontró publicación AltaGama equivalente |
| Sin match | Agente | No hay publicación AltaGama → espera Fase 2 |
| Revisión | Agente → Nahuel | Match dudoso, requiere ojo humano |
| Publicado | Agente | Publicación clonada activa en ML |

---

## 7. REGLAS DE ORO DEL AGENTE

1. **Nunca publicar sin confirmación física de Cristian.** El archivo puede decir stock 18; solo vale el stock encontrado.
2. **Nunca inventar datos.** Si un dato no está en la publicación origen ni en nuestros archivos, dejarlo vacío o escalarlo a Nahuel.
3. **Copiar tal cual.** El objetivo es replicar lo que funciona. Mejoras solo puntuales y evidentes.
4. **Un SKU = una publicación.** No duplicar. Antes de publicar, verificar que el SKU no tenga ya Estado = Publicado.
5. **Todo se reporta.** Cada acción (match, publicación, error, duda) queda registrada en el Dashboard.
6. **Ante la duda, Nahuel decide.** El agente no fuerza matches de confianza baja.
7. **El precio y el stock son SIEMPRE nuestros**, nunca los del vendedor origen.

---

## 8. MÉTRICAS DEL PILOTO (para el Dashboard)

- SKUs Textar totales: **132** | Confirmados por Cristian: __ | Publicados: __
- Tasa de match vs AltaGama: matcheados / confirmados
- Publicaciones AltaGama disponibles como fuente: **327** (98 discos, 216 pastillas, 13 sensores)
- SKUs sin match (backlog Fase 2): __
- Tiempo promedio por publicación clonada: __
- Errores / revisiones manuales: __

**Criterio de éxito del piloto:** pipeline completo funcionando de punta a punta (depósito → dashboard) con Textar, listo para replicar a otras marcas (Victor Reinz, Ossca, Kolbenschmidt, etc.).

---

## 9. PENDIENTES / DECISIONES ABIERTAS

- [ ] Definir política de precios para las publicaciones clonadas (¿% sobre AltaGama? ¿lista propia?)
- [ ] Definir formato exacto del reporte al Dashboard central (campos, frecuencia)
- [ ] Validar consistencia de la normalización de códigos entre `Match_Numeros` y el scraping
- [ ] Confirmar qué hacer con el SKU 132 vs los 131 del enriquecido (hay 1 producto Textar del madre que no está en el enriquecido — identificarlo)
- [ ] Fase 2: definir criterios para elegir vendedores fuente alternativos cuando no hay match con AltaGama
