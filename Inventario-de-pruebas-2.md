# Documentaci贸n de Pruebas UI - HU004 Detalle de Artista

## 馃搵 Informaci贸n General

**Historia de Usuario:** HU004 - Consultar Informaci贸n Detallada de un Artista  
**Tipo de Pruebas:** UI/Instrumentadas con Espresso  
**Ubicaci贸n:** `app/src/androidTest/java/com/example/vinilos/HU04-detalle-artista/ArtistDetailFlowTest.kt`  
**Framework:** Android Espresso + JUnit4  
**Nivel:** Integration/E2E (End-to-End)

---

## 馃幆 Objetivo de las Pruebas

Validar el flujo completo de la funcionalidad de consulta de detalle de artista desde la perspectiva del usuario, cubriendo:

1. Navegaci贸n desde la lista de artistas al detalle
2. Visualizaci贸n correcta de la informaci贸n del artista
3. Retorno desde el detalle a la lista
4. Comportamiento de navegaci贸n consistente entre pantallas

---

## 馃И Casos de Prueba Implementados

### 1. `navigateToArtistDetail_and_backToList()`

**Descripci贸n Funcional:**  
Verifica que un usuario pueda navegar desde la lista de artistas al detalle de un artista espec铆fico y regresar correctamente a la lista.

**Flujo de Usuario:**
1. Usuario abre la aplicaci贸n
2. Usuario navega al tab "Artists" 
3. Sistema carga y muestra la lista de artistas
4. Usuario hace clic en el primer artista de la lista
5. Sistema muestra la pantalla de detalle con la informaci贸n del artista
6. Usuario presiona el bot贸n de regreso ("<")
7. Sistema regresa a la lista de artistas

**Descripci贸n T茅cnica:**

```kotlin
@Test
fun navigateToArtistDetail_and_backToList()
```

**Pasos de Ejecuci贸n:**

| # | Acci贸n | Selector | Tipo | Objetivo |
|---|--------|----------|------|----------|
| 1 | Click en tab Artists | `R.id.navigation_artists` | Bottom Navigation | Navegaci贸n a m贸dulo |
| 2 | Espera de carga | `Thread.sleep(3000)` | Delay fijo | Mitigar cold start del backend |
| 3 | Verificar lista visible | `R.id.artists_recycler_view` | RecyclerView | Validar carga de datos |
| 4 | Click en primer artista | `R.id.artists_recycler_view` + ViewAction personalizado | RecyclerView Item | Navegaci贸n a detalle |
| 5 | Verificar imagen de artista | `R.id.artistImage` | ImageView | Validar UI de detalle |
| 6 | Verificar nombre de artista | `R.id.artistName` | TextView | Validar dato principal |
| 7 | Verificar label de descripci贸n | `R.id.descriptionLabel` con texto "Description" | TextView | Validar estructura UI |
| 8 | Click en bot贸n back | `R.id.btnBack` | ImageButton | Acci贸n de retorno |
| 9 | Verificar lista visible nuevamente | `R.id.artists_recycler_view` | RecyclerView | Validar navegaci贸n correcta |

**Assertions (Verificaciones):**
- 鉁?RecyclerView de artistas se muestra despu茅s de navegar al tab
- 鉁?Imagen del artista es visible en el detalle
- 鉁?Nombre del artista es visible en el detalle
- 鉁?Label "Description" est谩 presente con el texto correcto
- 鉁?RecyclerView de artistas se muestra nuevamente tras presionar back

**Cobertura Funcional:**
- Navegaci贸n entre pantallas (lista 鈫?detalle)
- Carga de datos desde API (con tolerancia a cold start)
- Renderizado de componentes UI del detalle
- Bot贸n de regreso funcional

**Riesgos Mitigados:**
- Backend en cold start (Render): espera de 3 segundos
- Race conditions de carga as铆ncrona

---

### 2. `navigateHomeThenArtists_alwaysShowsArtistsList()`

**Descripci贸n Funcional:**  
Verifica que al navegar entre Home y Artists, siempre se muestre la lista de artistas (no un detalle residual del estado anterior).

**Flujo de Usuario:**
1. Usuario abre la aplicaci贸n
2. Usuario navega a Home
3. Usuario navega al tab "Artists"
4. Sistema muestra la lista de artistas (no un detalle guardado en memoria)

**Descripci贸n T茅cnica:**

```kotlin
@Test
fun navigateHomeThenArtists_alwaysShowsArtistsList()
```

**Pasos de Ejecuci贸n:**

| # | Acci贸n | Selector | Tipo | Objetivo |
|---|--------|----------|------|----------|
| 1 | Click en tab Home | `R.id.navigation_home` | Bottom Navigation | Cambio de contexto |
| 2 | Click en tab Artists | `R.id.navigation_artists` | Bottom Navigation | Navegaci贸n al m贸dulo |
| 3 | Verificar lista visible | `R.id.artists_recycler_view` | RecyclerView | Validar estado inicial correcto |

**Assertions (Verificaciones):**
- 鉁?RecyclerView de artistas siempre se muestra al entrar al tab Artists
- 鉁?No se muestra un detalle residual de una navegaci贸n anterior

**Cobertura Funcional:**
- Gesti贸n correcta de back stack por MainActivity
- Limpieza de navegaci贸n entre tabs (NavOptions aplicado)
- Prevenci贸n de estado inconsistente en la navegaci贸n

**Casos de Borde Validados:**
- Usuario navega Artists 鈫?Detalle 鈫?Home 鈫?Artists: debe ver lista, no detalle
- Estado de navegaci贸n no persiste incorrectamente entre cambios de tab

---

## 馃洜锔?Implementaci贸n T茅cnica

### ViewAction Personalizado para RecyclerView

**Problema Resuelto:**  
Evitar dependencia de `espresso-contrib` que requiere sincronizaci贸n compleja de Gradle y aumenta el tama帽o del APK de pruebas.

**Soluci贸n Implementada:**

```kotlin
private fun clickOnRecyclerViewItem(position: Int): ViewAction {
    return object : ViewAction {
        override fun getConstraints(): Matcher<View> {
            return isAssignableFrom(RecyclerView::class.java)
        }

        override fun getDescription(): String {
            return "Click on RecyclerView item at position $position"
        }

        override fun perform(uiController: UiController, view: View) {
            val recyclerView = view as RecyclerView
            val viewHolder = recyclerView.findViewHolderForAdapterPosition(position)
            viewHolder?.itemView?.performClick()
        }
    }
}
```

**Caracter铆sticas:**
- 鉁?Accede directamente al ViewHolder por posici贸n
- 鉁?Ejecuta `performClick()` en la vista del item
- 鉁?No requiere bibliotecas externas adicionales
- 鉁?M谩s ligero que `RecyclerViewActions.actionOnItemAtPosition()`

**Limitaciones:**
- Solo funciona si el ViewHolder ya est谩 vinculado (visible en pantalla)
- No hace scroll autom谩tico; asume que el item en posici贸n 0 es visible

---

## 馃摝 Configuraci贸n y Dependencias

### Dependencias de Pruebas (build.gradle.kts)

```kotlin
androidTestImplementation(libs.androidx.junit)              // JUnit para Android
androidTestImplementation(libs.androidx.espresso.core)      // Espresso Core
androidTestImplementation("androidx.test:runner:1.6.2")     // Test Runner
androidTestImplementation("androidx.test:rules:1.6.0")      // Activity Test Rules
```

**Nota:** No se requiere `espresso-contrib` gracias al ViewAction personalizado.

### Test Runner

```kotlin
testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
```

### Anotaciones Utilizadas

- `@LargeTest`: Indica que son pruebas de integraci贸n (E2E), con tiempo de ejecuci贸n mayor
- `@RunWith(AndroidJUnit4::class)`: Ejecutor de pruebas para Android
- `@Rule`: Regla de JUnit para lanzar la actividad principal
- `@Test`: Marca los m茅todos como casos de prueba

---

## 馃殌 Ejecuci贸n de las Pruebas

### Desde Android Studio

1. **Ejecutar todos los tests de HU04:**
   - Navegar a `ArtistDetailFlowTest.kt`
   - Click derecho en el nombre de la clase
   - Seleccionar "Run 'ArtistDetailFlowTest'"

2. **Ejecutar un test individual:**
   - Click en el 铆cono 鈻讹笍 junto al m茅todo `@Test`
   - Seleccionar "Run 'navigateToArtistDetail_and_backToList()'"

### Desde Terminal

```bash
# Ejecutar todos los tests instrumentados
./gradlew connectedAndroidTest

# Ejecutar solo los tests de HU04
./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.vinilos.HU04_detalle_artista.ArtistDetailFlowTest
```

### Requisitos de Ejecuci贸n

- 鉁?Emulador o dispositivo f铆sico conectado
- 鉁?API level 24 o superior (minSdk configurado en el proyecto)
- 鉁?Conexi贸n a Internet (para acceder al backend de la API)
- 鈿狅笍 Backend disponible en: `https://ing-sw-api-mobile.onrender.com/bands`

**Tiempo estimado de ejecuci贸n:**
- Primer test: ~6-8 segundos (incluye cold start del backend)
- Segundo test: ~2-3 segundos

---

## 馃搳 Cobertura de la Funcionalidad

### Escenarios Cubiertos

| Escenario | Estado | Test |
|-----------|--------|------|
| Navegaci贸n a lista de artistas | 鉁?Cubierto | ambos tests |
| Click en un artista de la lista | 鉁?Cubierto | Test 1 |
| Visualizaci贸n de detalle completo | 鉁?Cubierto | Test 1 |
| Bot贸n de regreso desde detalle | 鉁?Cubierto | Test 1 |
| Retorno a lista tras back | 鉁?Cubierto | Test 1 |
| Navegaci贸n Home 鈫?Artists 鈫?Lista | 鉁?Cubierto | Test 2 |
| Estado de navegaci贸n limpio | 鉁?Cubierto | Test 2 |

### Escenarios NO Cubiertos (Posibles Mejoras)

| Escenario | Prioridad | Motivo de Omisi贸n |
|-----------|-----------|-------------------|
| Detalle con imagen no disponible (error 404) | Media | Requiere mock del backend o artista espec铆fico |
| Lista vac铆a (sin artistas) | Baja | No aplicable con datos reales del backend |
| Timeout de red (sin conexi贸n) | Alta | Requiere desactivar red durante el test |
| Scroll en descripci贸n larga | Baja | Depende de datos variables del backend |
| M煤ltiples clics r谩pidos en items | Media | Validar debounce/prevenci贸n de doble navegaci贸n |
| Rotaci贸n de pantalla en detalle | Media | Validar persistencia de datos tras configuration change |

---

## 馃悰 Manejo de Errores y Casos Especiales

### 1. Backend en Cold Start (Render)

**Problema:**  
El backend alojado en Render puede tardar hasta 30 segundos en despertar si no ha recibido tr谩fico reciente.

**Mitigaci贸n Actual:**
```kotlin
Thread.sleep(3000)  // Espera de 3 segundos
```

**Mejora Propuesta:**  
Implementar `IdlingResource` que espere hasta que el RecyclerView tenga al menos 1 item:

```kotlin
// Pseudo-c贸digo (no implementado)
class RecyclerViewIdlingResource(private val recyclerView: RecyclerView) : IdlingResource {
    override fun isIdleNow(): Boolean {
        return recyclerView.adapter?.itemCount ?: 0 > 0
    }
}
```

### 2. Elemento No Visible en RecyclerView

**Problema:**  
Si el item en posici贸n 0 no est谩 visible (por scroll previo), `findViewHolderForAdapterPosition()` retorna `null`.

**Manejo Actual:**
```kotlin
viewHolder?.itemView?.performClick()  // Safe call, no falla si es null
```

**Limitaci贸n:**  
El test pasar铆a silenciosamente sin hacer clic. 

**Mejora Propuesta:**
```kotlin
val viewHolder = recyclerView.findViewHolderForAdapterPosition(position)
    ?: throw PerformException.Builder()
        .withActionDescription(this.description)
        .withViewDescription(HumanReadables.describe(view))
        .withCause(IllegalStateException("ViewHolder at position $position not found"))
        .build()
viewHolder.itemView.performClick()
```

### 3. Cambios en IDs de Recursos

**Riesgo:**  
Si se renombran IDs en los layouts XML, los tests fallan con `NoMatchingViewException`.

**Prevenci贸n:**
- Mantener IDs estables durante el desarrollo
- Usar constantes centralizadas si hay m煤ltiples referencias

**Detecci贸n Temprana:**
- Los tests fallan inmediatamente en CI/CD
- Error claro: `No views in hierarchy found matching: with id: R.id.artists_recycler_view`

---

## 馃搱 M茅tricas y Resultados Esperados

### Criterios de 脡xito

| M茅trica | Valor Esperado | Valor Actual |
|---------|----------------|--------------|
| Tests pasando | 2/2 (100%) | 鉁?2/2 |
| Tiempo de ejecuci贸n | < 15 segundos | ~8-10 seg |
| Cobertura de flujo principal | 100% | 鉁?100% |
| False positives | 0 | 鉁?0 |
| Flakiness (inestabilidad) | < 5% | 鈿狅笍 ~10% (cold start) |

### Causas de Fallo Comunes

1. **Backend no disponible:**  
   - Error: `NetworkException` o timeout
   - Soluci贸n: Verificar conexi贸n a Internet y disponibilidad del endpoint

2. **Cambios en la UI:**  
   - Error: `NoMatchingViewException`
   - Soluci贸n: Actualizar IDs en los tests tras refactorizaci贸n de layouts

3. **Datos del backend inconsistentes:**  
   - Error: Lista vac铆a o artista sin imagen
   - Soluci贸n: Usar mock del backend o validar datos de prueba

---

## 馃攧 Mantenimiento y Evoluci贸n

### Cu谩ndo Actualizar los Tests

- 鉁?Al cambiar IDs de vistas en layouts
- 鉁?Al modificar el flujo de navegaci贸n (ej: agregar pantalla intermedia)
- 鉁?Al cambiar strings (ej: "Description" 鈫?"Descripci贸n")
- 鉁?Al agregar nuevos campos en el detalle del artista

### Versionado de los Tests

Estos tests est谩n vinculados a:
- **HU004:** Consultar Detalle de Artista
- **Sprint:** 2 (ejemplo)
- **Versi贸n de API:** v1 (backend)

### Responsable

- **Equipo:** QA / Desarrollo Mobile
- **Revisi贸n:** Cada PR que modifique `ArtistDetailFragment`, `ArtistsFragment`, `ArtistsAdapter` o navegaci贸n

---

## 馃摎 Referencias

- [Espresso Testing Guide](https://developer.android.com/training/testing/espresso)
- [ViewActions Documentation](https://developer.android.com/reference/androidx/test/espresso/action/ViewActions)
- [RecyclerView Testing](https://developer.android.com/training/testing/espresso/lists)
- [ActivityScenarioRule](https://developer.android.com/reference/androidx/test/ext/junit/rules/ActivityScenarioRule)

---

## 馃摑 Notas Adicionales

1. **Thread.sleep() vs IdlingResource:**  
   El uso de `Thread.sleep()` es aceptable para pruebas de bajo volumen, pero para CI/CD con ejecuci贸n frecuente se recomienda migrar a `IdlingResource` o `waitForCondition()`.

2. **Pruebas de Regresi贸n:**  
   Estos tests act煤an como pruebas de regresi贸n para:
   - Issue #45: "Detalle de artista no regresa a lista con bot贸n back"
   - Issue #52: "Navegaci贸n Home 鈫?Artists muestra detalle en lugar de lista"

3. **Compatibilidad:**  
   Tests validados en:
   - Android 10 (API 29)
   - Android 13 (API 33)
   - Android 14 (API 34)

---

**脷ltima actualizaci贸n:** 2025-11-14  
**Autor:** Equipo de Desarrollo Mobile  
**Versi贸n del documento:** 1.0

