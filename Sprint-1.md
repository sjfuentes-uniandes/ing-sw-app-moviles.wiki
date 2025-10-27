## Diseño arquitectonico

### Model Layer (Modelo)
**Responsabilidad**: Gestión de datos y lógica de negocio

**Componentes**:
- `Album.kt` - Data class que representa un álbum
- `NetworkServiceAdapter.kt` - Servicio para comunicación con API REST

### View Layer (Vista)
**Responsabilidad**: Interfaz de usuario y presentación

**Componentes**:
- `MainActivity.kt` - Actividad principal con navegación bottom navigation
- `HomeFragment.kt` - Fragmento de página principal con botón para navegar a álbumes
- `AlbumsFragment.kt` - Fragmento que muestra lista de álbumes en grid
- `DashboardFragment.kt` - Fragmento básico para artistas (placeholder)
- `NotificationsFragment.kt` - Fragmento básico para coleccionistas (placeholder)
- `AlbumsAdapter.kt` - Adaptador RecyclerView con data binding para álbumes

### ViewModel Layer (Modelo de Vista)
**Responsabilidad**: Lógica de presentación y comunicación entre View y Model

**Componentes**:
- `AlbumViewModel.kt` - Gestiona lista de álbumes, estados de carga y errores de red
- `HomeViewModel.kt` - ViewModel básico con texto estático
- `DashboardViewModel.kt` - ViewModel básico con texto estático
- `NotificationsViewModel.kt` - ViewModel básico con texto estático

## Comunicación entre Capas

### View ↔ ViewModel
- **LiveData**: AlbumViewModel expone albums, eventNetworkError, isNetworkErrorShown
- **Observer Pattern**: AlbumsFragment observa cambios en LiveData
- **Data Binding**: album_item.xml usa data binding para mostrar datos

### ViewModel ↔ Model
- **Direct Calls**: AlbumViewModel llama NetworkServiceAdapter.getAlbums()
- **Callback Pattern**: NetworkServiceAdapter usa callbacks para respuestas asíncronas

# Flujo de Datos

```
View → ViewModel → Model → API
View ← ViewModel ← Model ← API
```

1. **View** solicita datos al **ViewModel**
2. **ViewModel** solicita datos al **Model** (NetworkServiceAdapter)
3. **Model** realiza petición HTTP a la API
4. **Model** retorna datos via callback al **ViewModel**
5. **ViewModel** actualiza LiveData
6. **View** recibe actualización automática via Observer

## Tecnologías

- **Kotlin** - Lenguaje de programación
- **Android Architecture Components** - LiveData, ViewModel, Navigation
- **Volley** - Cliente HTTP para API REST
- **Glide** - Carga de imágenes
- **Data Binding** - Vinculación de datos en layouts
- **Material Design** - Bottom navigation y componentes UI


## Estrategia de pruebas

### Aplicación bajo pruebas
- **Nombre de la aplicación**: Vinilos
- **Version**: 0.1.0
- **Descripción**: Aplicación de Android Nativa que permite a los usuario mantener guardada su información sobre los vinilos que tiene, los artistas y ver diferentes coleccionistas que usan la aplicación.

### Funcionalidades Core
- Listado de albumes disponibles en la aplicación
- Listado de coleccionistas disponibles en la aplicación
- Listado de artistas disponibles en la aplicación

### Diagrama de arquitectura

**Diagrama de clases**<br>
<img width="509" height="355" alt="image" src="https://github.com/user-attachments/assets/60167970-1cf4-437e-a9aa-2f348f375e97" />

### Modelo de GUI
[Wireframe de la aplicación](https://www.figma.com/proto/KlHxjIxEWD6c25MHMOCpIV/Wireframe?node-id=0-1&t=2LJ23VazaMauVisj-1)

## Artefactos de prueba
### Inventario
## **Pruebas unitarias**
### Models
- **AlbumTest.kt**
  - `album_creation_isCorrect()` - Verifica creación correcta de data class Album
  - `album_equality_works()` - Verifica igualdad entre objetos Album

### ViewModels
- **AlbumViewModelTest.kt**
  - `albums LiveData is initialized()` - Verifica inicialización de LiveData
  - `network error LiveData is initialized as false()` - Verifica estado inicial de error
  - `refreshAlbums calls network service()` - Verifica llamada al servicio de red
  - `onNetworkErrorShown sets error shown to true()` - Verifica manejo de errores

- **HomeViewModelTest.kt**
  - `text LiveData has initial value()` - Verifica valor inicial de LiveData
  - `text LiveData is not null()` - Verifica que LiveData no sea null

- **DashboardViewModelTest.kt**
  - `text LiveData has initial value()` - Verifica valor inicial de LiveData
  - `text LiveData is not null()` - Verifica que LiveData no sea null

- **NotificationsViewModelTest.kt**
  - `text LiveData has initial value()` - Verifica valor inicial de LiveData
  - `text LiveData is not null()` - Verifica que LiveData no sea null

### Network
- **NetworkServiceAdapterTest.kt**
  - `base URL is correct()` - Verifica URL base del servicio
  - `NetworkServiceAdapter class exists()` - Verifica existencia de la clase

### UI Adapters
- **AlbumsAdapterTest.kt**
  - `adapter starts with empty list()` - Verifica estado inicial del adaptador
  - `getItemCount returns correct count()` - Verifica conteo de elementos
  - `albums property getter works correctly()` - Verifica getter de propiedad albums

### Main Activity
- **MainActivityTest.kt**
  - `activity class exists()` - Verifica existencia de MainActivity

## **Pruebas de UI**
### Navegación
- **NavigationWithBar.kt**
  - `navigationWithBar()` - Verifica navegación usando bottom navigation bar
    - Verifica título "Homepage" inicial
    - Navega a Albums usando bottom navigation
    - Verifica cambio de título a "Albums"
    - Regresa a Home usando bottom navigation
    - Verifica regreso a título "Homepage"

- **NavigationWithButton.kt**
  - `navigationWithButton()` - Verifica navegación usando botón en HomeFragment
    - Verifica título "Homepage" inicial
    - Verifica existencia del botón "Albums"
    - Hace clic en botón "Albums"
    - Verifica navegación a pantalla Albums
    - Regresa a Home usando bottom navigation
    - Verifica regreso a título "Homepage"

### Lista de Álbumes
- **GetAlbumsListWithNavigationBar.kt**
  - `getAlbumsListWithNavigationBar()` - Verifica carga de álbumes via navigation bar
    - Verifica existencia de bottom navigation
    - Navega a Albums usando navigation bar
    - Espera carga de datos del backend (3 segundos)
    - Verifica título "Albums"
    - Verifica que RecyclerView esté visible
    - Verifica que RecyclerView tenga al menos 1 elemento

- **GetAlbumsListWithButton.kt**
  - `albums_button()` - Verifica carga de álbumes via botón
    - Verifica existencia y texto del botón "Albums"
    - Hace clic en botón "Albums"
    - Espera carga inicial (2 segundos)
    - Verifica que RecyclerView esté visible
    - Espera carga de datos del backend (3 segundos)
    - Verifica que RecyclerView tenga al menos 1 elemento
    - Verifica título "Albums" en header
    - Verifica que navigation item esté seleccionado

**Total Pruebas Espresso: 4**

## Resumen
- **Pruebas Unitarias**: 16 pruebas
- **Pruebas de Instrumentación**: 4 pruebas
- **Total**: 20 pruebas

### Script / Casos de prueba en Espresso
[Código de las pruebas con Espresso](https://github.com/sjfuentes-uniandes/ing-sw-app-moviles/tree/develop/app/src/androidTest/java/com/example/vinilos)

### Reporte de defectos
No se han encontrado defectos en la aplicación por el momento.

## Evidencia de Reunión
[Lunes 20 de Octubre](Evidencia-de-Reunión-Semana-3)

## Restrospectiva