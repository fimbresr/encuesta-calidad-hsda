# PWA — Encuesta de Calidad HSDA

Aplicación web progresiva (PWA) de la **Encuesta de Satisfacción y Calidad de Atención** del Hospital San Diego de Alcalá.

Funciona en **iOS, Android, tablets y PC** como si fuera una app nativa. Se puede instalar en el dispositivo y trabajar offline.

---

## URL en producción

**https://fimbresr.github.io/encuesta-calidad-hsda/**

- **Repositorio**: https://github.com/fimbresr/encuesta-calidad-hsda
- **Apps Script (backend)**: https://script.google.com/macros/s/AKfycbwzsMVJn8F4AOBiaxR8IjsabltoUP4Yi1xDigLC5LOlFGW-j71gbNaw8m3HkGjsPVDv/exec
- **Google Sheet (datos)**: https://docs.google.com/spreadsheets/d/19Zic-ywtkeiP9Kjqc-RbOfZq1JMVHRadSJji2svv5Mg/edit?gid=0#gid=0

---

## Stack

- **Frontend**: HTML + CSS + JavaScript vanilla (sin frameworks)
- **Backend**: Google Apps Script (Web App)
- **Almacenamiento**: Google Sheets (primera hoja)
- **PWA**: manifest.json + service worker (offline + instalable)
- **Tipografía**: Avenir Light / Medium / Black (incrustada en base64)
- **Logo**: HSDA Imagotipo Horizontal Blanco/Azul (incrustado en base64)
- **Paleta**: oficial HSDA del Manual de Identidad
  - `#33394C` azul oscuro (primario / header)
  - `#3C5775` azul medio
  - `#A5B7CF` azul claro
  - `#F8F4EF` crema (fondo)
  - `#77857F` gris-verde

---

## Estructura del proyecto

```
pwa/
├── index.html              App completa (~300 KB autocontenida)
├── manifest.json           Configuración PWA
├── sw.js                   Service worker (caché offline)
├── icon-192.png            Ícono 192×192
├── icon-512.png            Ícono 512×512
├── icon-maskable-192.png   Ícono adaptativo Android 192
└── icon-maskable-512.png   Ícono adaptativo Android 512
```

Todos los recursos (fuentes Avenir, logos, estilos, JS) están **embebidos en `index.html`** como `data:` URIs en base64 — un solo archivo ejecutable.

---

## Backend (Google Apps Script)

### URL del Web App (deployment activo)
```
https://script.google.com/macros/s/AKfycbwzsMVJn8F4AOBiaxR8IjsabltoUP4Yi1xDigLC5LOlFGW-j71gbNaw8m3HkGjsPVDv/exec
```

### Campos que envía el frontend

| Campo POST | Descripción |
|---|---|
| `room_number` | Número de habitación |
| `patient_name` | Nombre completo del paciente |
| `admission_type` | urgencias / programado |
| `urg_admission_rating` | Atención admisión urgencias (1-5) |
| `urg_doc_wait` | Tiempo espera doc. urgencias |
| `urg_med_wait` | Tiempo espera atención médica urgencias |
| `urg_staff_rating` | Atención enfermería/médico urgencias (1-5) |
| `urg_surgery` | yes/no — procedimiento quirúrgico |
| `gen_admission_rating` | Atención admisión general (1-5) |
| `gen_doc_wait` | Tiempo espera doc. general |
| `transfer_time` | Tiempo de traslado |
| `or_rating` | Atención quirófano (1-5) |
| `nursing_rating` | Atención enfermería hospitalización (1-5) |
| `doctor_rating` | Atención y tratamiento médico (1-5) |
| `facilities_rating` | Instalaciones (1-5) |
| `room_services_rating` | Servicios habitación y mobiliario (1-5) |
| `broken_services` | Texto libre |
| `cleaning_rating` | Limpieza (1-5) |
| `food_rating` | Higiene y alimentos (1-5) |
| `has_lab` | yes/no |
| `lab_rating` | Trato laboratorio (1-5) |
| `has_img` | yes/no |
| `img_rating` | Trato imagenología (1-5) |
| `security_rating` | Atención guardias (1-5) |
| `satisfaction_rating` | Servicio satisface necesidades (1-5) |
| `nps` | Recomendaría el hospital (10/8/5/2/0) |
| `comments` | Comentarios libres |
| `final_score` | Score global calculado (ej: "85%") |
| `ai_analysis` | Análisis IA en texto plano |

### Estrategia del backend: **matching por encabezado**

El `Code.gs` actual **NO** escribe por posición de columna. En su lugar:

1. Lee los encabezados de la fila 1 de la hoja.
2. Compara cada nombre esperado (mapa `fieldMap`) contra los encabezados existentes.
3. Si una columna **no existe**, la crea automáticamente al final de la fila 1.
4. Para cada nuevo envío, busca la columna correcta **por nombre** y escribe ahí.

**Ventajas:**
- Si el orden de columnas cambia, los datos siguen cayendo en su lugar correcto.
- Si agregas/quitas columnas en la hoja, el script se adapta solo.
- El campo `patient_name` y `ai_analysis` se emparejan correctamente aunque la hoja haya sido editada.

### `Code.gs` (versión robusta — copiar completo)

```javascript
function doGet(e) {
  return ContentService.createTextOutput("Conexion Exitosa.");
}

function doPost(e) {
  var lock = LockService.getScriptLock();
  lock.tryLock(10000);

  try {
    var doc = SpreadsheetApp.getActiveSpreadsheet();
    var sheet = doc.getSheets()[0];

    var params = e.parameter;

    // Mapa campo POST -> nombre EXACTO del encabezado en la fila 1
    var fieldMap = {
      room_number:            "Numero de habitacion:",
      patient_name:           "patient_name",
      admission_type:         "Ingreso por el area de urgencias o por un procedimiento programado?",
      urg_admission_rating:   "Como considera la atencion brindada por el personal de admision urgencias?",
      urg_doc_wait:           "El tiempo de espera para llenar su documentacion de ingreso fue:",
      urg_med_wait:           "El tiempo de espera para que lo atendieran en urgencias fue:",
      urg_staff_rating:       "Como considera la atencion recibida por parte del personal de enfermeria y medico de urgencias?",
      urg_surgery:            "Requirio algun procedimiento quirurgico derivado de su atencion en urgencias?",
      gen_admission_rating:   "Como considera la atencion brindada por el personal de admision general?",
      gen_doc_wait:           "El tiempo de espera para llenar su documentacion de ingreso fue:",
      transfer_time:          "El tiempo de traslado al servicio que le corresponde fue?",
      or_rating:              "Como considera la atencion del personal de quirofano?",
      nursing_rating:         "Como considera la atencion brindada por el personal de enfermeria de hospitalizacion?",
      doctor_rating:          "Como considera la atencion y tratamiento recibido por su medico?",
      facilities_rating:      "En general, Que le parecieron las instalaciones del hospital?",
      room_services_rating:   "Los servicios de la habitacion (energia, bano, ventilacion, etc.) y el mobiliario (cama, sofa-cama, tv, etc.)",
      broken_services:        "Cual o cuales fueron los servicios que no funcionaron?",
      cleaning_rating:        "Se realizo la limpieza completa de su habitacion? (sacar basura, limpiar bano, trapear, etc.)",
      food_rating:            "La higiene y presentacion (cantidad, sabor y consistencia) de los alimentos fue:",
      has_lab:                "Se le realizo estudio de laboratorio?",
      lab_rating:             "Como lo trato el personal de laboratorio?",
      has_img:                "Se le realizo estudio de imagenologia (RX, Ultrasonido, Tomografia)?",
      img_rating:             "Como lo trato el personal de imagenologia?",
      security_rating:        "Como considera la atencion brindada por los guardias de seguridad?",
      satisfaction_rating:    "Considera que el servicio que recibio satisface sus necesidades?",
      nps:                    "En su experiencia personal, recomendaria este hospital?",
      comments:               "Comentarios quejas o sugerencias",
      fecha:                  "Fecha",
      final_score:            "Score global",
      ai_analysis:            "Analisis IA"
    };

    // 1) Leer encabezados actuales
    var lastCol = sheet.getLastColumn();
    var headers = lastCol > 0 ? sheet.getRange(1, 1, 1, lastCol).getValues()[0] : [];

    // 2) Asegurar que cada encabezado exista; si no, agregarlo al final
    Object.keys(fieldMap).forEach(function(key) {
      var name = fieldMap[key];
      if (headers.indexOf(name) === -1) {
        sheet.getRange(1, headers.length + 1).setValue(name);
        headers.push(name);
      }
    });

    // 3) Construir fila vacia con todas las columnas
    var row = new Array(headers.length).fill("");

    // 4) Mapear cada campo a su columna por nombre de encabezado
    Object.keys(fieldMap).forEach(function(key) {
      var colIdx = headers.indexOf(fieldMap[key]);
      if (colIdx < 0) return;
      var value = (key === "fecha") ? new Date() : (params[key] !== undefined ? params[key] : "");
      row[colIdx] = value;
    });

    sheet.appendRow(row);

    return ContentService.createTextOutput(JSON.stringify({ "result": "success" }))
      .setMimeType(ContentService.MimeType.JSON);

  } catch (e) {
    return ContentService.createTextOutput(JSON.stringify({ "result": "error", "error": e.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  } finally {
    lock.releaseLock();
  }
}
```

> **Nota sobre acentos:** los encabezados del `fieldMap` están **sin acentos** para que coincidan con cualquier variante de tu hoja (con o sin acentos en los títulos). Si tu hoja tiene acentos y el matching no funciona, te paso la versión exacta.

---

## Historial de cambios

| Fecha | Cambio |
|---|---|
| v1 | Deploy inicial con `.gs` por posición + 26 columnas + SCRIPT_URL `AKfycbyORy-...` |
| v2 | Añadido campo `patient_name` al frontend + columna 2 + renombrado `ai_diagnosis` → `ai_analysis` |
| v3 | Header rediseñado: logo sin recuadro blanco, contraste automático (blanco en modo oscuro, azul en claro). Footer "Departamento de Calidad" |
| v4 | SCRIPT_URL actualizado a `AKfycbwzs...` + bump de versión de caché SW (`v1` → `v2`) |
| v5 | **Bugfix crítico:** `Code.gs` reescrito con matching por encabezado. Soluciona el desfase donde `patient_name` no caía en su columna. URL del Apps Script cambiada al nuevo deployment `AKfycbwzs...` |

---

## Despliegue

### Inicial (ya hecho)

```bash
cd "/Users/renefimbres/Documents/encuastas calidad/pwa"
gh repo create encuesta-calidad-hsda --public --source=. --push
gh api -X POST /repos/fimbresr/encuesta-calidad-hsda/pages \
  -H "Accept: application/vnd.github+json" \
  --input '{"source":{"branch":"main","path":"/"}}'
```

### Actualizar contenido

```bash
cd "/Users/renefimbres/Documents/encuastas calidad/pwa"
# editar lo que necesites (index.html, sw.js, manifest.json)
git add -A
git commit -m "descripción del cambio"
git push
```

GitHub Pages redespliega automáticamente en ~30-60 segundos.

### Forzar actualización del Service Worker en clientes

Cada vez que cambies `index.html` o `sw.js`, sube la versión de `CACHE_NAME` en `sw.js`:

```javascript
const CACHE_NAME = 'hsda-encuesta-v3'; // ← incrementar (v2 → v3, etc.)
```

Sin esto, los usuarios con la app instalada seguirán viendo la versión cacheada.

---

## Cómo instalar en cada dispositivo

| Dispositivo | Pasos |
|---|---|
| **iPhone / iPad** | Abrir URL en **Safari** → botón **Compartir** → "Añadir a pantalla de inicio" |
| **Android** | Abrir URL en **Chrome** → banner "Instalar app" o menú ⋮ → "Instalar aplicación" |
| **PC (Chrome/Edge)** | Abrir URL → ícono de instalación en la barra de direcciones |
| **Cualquier dispositivo** | Botón "📲 Instalar app" del header (aparece cuando el navegador lo permite) |

Una vez instalada:
- Aparece en el menú de apps con el ícono HSDA sobre fondo azul oscuro
- Se abre en **pantalla completa** sin barra del navegador
- **Funciona offline** (el SW cachea los assets)
- El envío de encuestas **requiere conexión** (POST a Apps Script)

---

## Troubleshooting

### El campo `patient_name` no aparece en la columna correcta

**Causa**: estás usando una versión vieja de `Code.gs` que escribe por posición.
**Solución**: reemplaza `Code.gs` por el bloque **robusto** de este README (matching por encabezado).

### La app instalada no se actualiza

**Causa**: el Service Worker cacheó la versión vieja.
**Solución**:
- iOS: borrar la app de pantalla y volver a añadir desde Safari.
- Android: Chrome → menú ⋮ → "Desinstalar" la app → reabrir URL → reinstalar.
- PC: DevTools → Application → Service Workers → Unregister → recargar.

### La URL del Apps Script cambió

Edita la constante en `index.html` línea ~613:

```javascript
const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwzsMVJn8F4AOBiaxR8IjsabltoUP4Yi1xDigLC5LOlFGW-j71gbNaw8m3HkGjsPVDv/exec";
```

Haz commit + push y bumpea `CACHE_NAME` en `sw.js`.

---

## Características

- ✅ Modo claro y oscuro (con detección automática + manual)
- ✅ Logo HSDA que contrasta con el header en ambos modos (azul en modo claro, blanco en modo oscuro)
- ✅ Campo de **nombre del paciente** obligatorio
- ✅ Validación de campos requeridos
- ✅ Bloques condicionales (Urgencias, Laboratorio, Imagenología)
- ✅ Análisis automático de satisfacción con IA (interpretación global, puntos fuertes, áreas de oportunidad, recomendación)
- ✅ Envío automático al Google Sheet con matching robusto por encabezado
- ✅ Responsive: se adapta a móvil, tablet y desktop
- ✅ PWA instalable + offline
- ✅ Identidad visual HSDA al 100% (Manual de Identidad 2025)

---

## Pie de página en la app

> Hospital San Diego de Alcalá · Departamento de Calidad · Hermosillo, Sonora
