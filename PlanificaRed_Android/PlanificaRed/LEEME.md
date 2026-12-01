# PlanificaRed Santiago · App Android (Prototipo 2.0 ET)

App Android del prototipo académico de PlanificaRed Santiago (RQY1101 · Ingeniería de Requisitos).
Funciona sin conexión y usa solo datos simulados (sin GPS, sin APIs oficiales, sin login).

## Qué incluye (9 de 9 historias)

| HU | Pantalla en la app |
|----|--------------------|
| HU-01 | Planificar viaje: 3 escenarios, 3 alternativas cada uno |
| HU-02 | Ordenar por menor tiempo, transbordos o caminata |
| HU-03 | Itinerario: Paso a paso · Vista general (mapa) · Alternativas |
| HU-04 | Contingencias: tramo afectado sobre el mapa + ruta alternativa |
| HU-05 | Ocupación estimada Bajo / Medio / Alto |
| HU-06 | Asistencia de viaje: aviso de próximo transbordo o bajada (vibra) |
| HU-07 | Ruta accesible con preferencias y elementos excluidos |
| HU-08 | Reportar incidencia con validación y folio de confirmación |
| HU-09 | Estado de los datos: cobertura, fuentes, cronología, limitaciones |

## Cómo obtener el APK

### Opción A: GitHub (sin instalar nada)
1. Crea un repositorio nuevo en GitHub y sube **todo el contenido de esta carpeta**
   (incluida la carpeta oculta `.github`).
2. Ve a la pestaña **Actions**. El flujo "Compilar APK" se ejecuta solo (unos 3–5 min).
3. Cuando quede en verde, entra a la ejecución y descarga el artefacto **PlanificaRed-APK**.
   Dentro del .zip está `app-release.apk`.

### Opción B: Android Studio
1. Abre Android Studio → **Open** → selecciona esta carpeta.
2. Espera que termine la sincronización de Gradle.
3. Menú **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

## Instalar en el teléfono
Copia el APK al celular, ábrelo y acepta "Instalar apps de origen desconocido" si Android lo pide.

## Editar contenido
Toda la interfaz y los datos simulados están en `app/src/main/assets/www/index.html`
(constantes `ESC`, `CONT` y `NO_ACC` al inicio del script). Puedes abrir ese archivo en
el navegador del computador para probar cambios antes de compilar.
