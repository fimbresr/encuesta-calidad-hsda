# PWA — Encuesta de Calidad HSDA

Aplicación web progresiva (PWA) de la **Encuesta de Satisfacción y Calidad de Atención** del Hospital San Diego de Alcalá.

Funciona en **iOS, Android, tablets y PC** como si fuera una app nativa. Se puede instalar en el dispositivo y trabajar offline.

---

## URL en producción

**https://fimbresr.github.io/encuesta-calidad-hsda/**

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

### URL del Web App
```
https://script.google.com/macros/s/AKfycbyORy-qKUvKSKMFrNiUrI1P5BY5ShyOsY8iGLYFzatB6iEK-LhHm2sqZOs8HmUlwyPi/exec
```

### Columnas del Google Sheet

| # | Columna | Campo POST |
|---|---|---|
| 1 | Número de habitación | `room_number` |
| 2 | patient_name | `patient_name` |
| 3 | Tipo de ingreso | `admission_type` |
| 4 | Atención admisión urgencias | `urg_admission_rating` |
| 5 | Tiempo espera doc. urgencias | `urg_doc_wait` |
| 6 | Tiempo espera atención médica urgencias | `urg_med_wait` |
| 7 | Atención enfermería/médico urgencias | `urg_staff_rating` |
| 8 | Requirió procedimiento quirúrgico | `urg_surgery` |
| 9 | Atención admisión general | `gen_admission_rating` |
| 10 | Tiempo espera doc. general | `gen_doc_wait` |
| 11 | Tiempo traslado al servicio | `transfer_time` |
| 12 | Atención personal de quirófano | `or_rating` |
| 13 | Atención enfermería hospitalización | `nursing_rating` |
| 14 | Atención y tratamiento médico | `doctor_rating` |
| 15 | Instalaciones del hospital | `facilities_rating` |
| 16 | Servicios habitación y mobiliario | `room_services_rating` |
| 17 | Servicios que no funcionaron | `broken_services` |
| 18 | Limpieza de la habitación | `cleaning_rating` |
| 19 | Higiene y alimentos | `food_rating` |
| 20 | Se realizó laboratorio | `has_lab` |
| 21 | Trato del personal de laboratorio | `lab_rating` |
| 22 | Se realizó imagenología | `has_img` |
| 23 | Trato del personal de imagenología | `img_rating` |
| 24 | Atención guardias de seguridad | `security_rating` |
| 25 | El servicio satisface sus necesidades | `satisfaction_rating` |
| 26 | Recomendaría el hospital | `nps` |
| 27 | Comentarios / quejas / sugerencias | `comments` |
| 28 | Fecha de envío | `new Date()` |
| 29 | Score global | `final_score` |
| 30 | Análisis IA (texto plano) | `ai_analysis` |

### Archivo `doPost.gs` (copiar en el editor de Apps Script)

```javascript
function doGet(e) {
  return ContentService.createTextOutput("✅ Conexión Exitosa.");
}

function doPost(e) {
  var lock = LockService.getScriptLock();
  lock.tryLock(10000);

  try {
    var doc = SpreadsheetApp.getActiveSpreadsheet();
    var sheet = doc.getSheets()[0];

    var params = e.parameter;

    var newRow = [
      params.room_number,                  // 1
      params.patient_name,                 // 2
      params.admission_type,               // 3
      params.urg_admission_rating,         // 4
      params.urg_doc_wait,                 // 5
      params.urg_med_wait,                 // 6
      params.urg_staff_rating,             // 7
      params.urg_surgery,                  // 8
      params.gen_admission_rating,         // 9
      params.gen_doc_wait,                 // 10
      params.transfer_time,                // 11
      params.or_rating,                    // 12
      params.nursing_rating,               // 13
      params.doctor_rating,                // 14
      params.facilities_rating,            // 15
      params.room_services_rating,         // 16
      params.broken_services,              // 17
      params.cleaning_rating,              // 18
      params.food_rating,                  // 19
      params.has_lab,                      // 20
      params.lab_rating,                   // 21
      params.has_img,                      // 22
      params.img_rating,                   // 23
      params.security_rating,              // 24
      params.satisfaction_rating,          // 25
      params.nps,                          // 26
      params.comments,                     // 27

      // Metadata al final
      new Date(),
      params.final_score,
      params.ai_analysis
    ];

    sheet.appendRow(newRow);

    return ContentService.createTextOutput(JSON.stringify({ "result": "success" }))
      .setMimeType(ContentService.MimeType.JSON);

  } catch (e) {
    return ContentService.createTextOutput(JSON.stringify({ "result": "error", "error": e }))
      .setMimeType(ContentService.MimeType.JSON);
  } finally {
    lock.releaseLock();
  }
}
```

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

Si cambias archivos críticos del SW, recuerda subir la versión del caché en `sw.js`:
```javascript
const CACHE_NAME = 'hsda-encuesta-v2'; // ← incrementar versión
```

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

## Características

- ✅ Modo claro y oscuro (con detección automática + manual)
- ✅ Logo HSDA que contrasta con el header en ambos modos (azul en modo claro, blanco en modo oscuro)
- ✅ Campo de **nombre del paciente** obligatorio
- ✅ Validación de campos requeridos
- ✅ Bloques condicionales (Urgencias, Laboratorio, Imagenología)
- ✅ Análisis automático de satisfacción con IA (interpretación global, puntos fuertes, áreas de oportunidad, recomendación)
- ✅ Envío automático al Google Sheet
- ✅ Responsive: se adapta a móvil, tablet y desktop
- ✅ PWA instalable + offline
- ✅ Identidad visual HSDA al 100% (Manual de Identidad 2025)

---

## Pie de página

> Hospital San Diego de Alcalá · Departamento de Calidad · Hermosillo, Sonora
