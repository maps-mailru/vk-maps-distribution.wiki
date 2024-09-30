# 1. Получение доступа

Для отображения данных, предоставляемых сервисом Карт, вам потребуется **API_KEY**.
Ключ можно запросить через форму предоставления доступа, расположенную по адресу: https://maps.vk.com/ru/welcome/

# 2. Подключение SDK к проекту

После получения ключа доступа (**API_KEY**), вам необходимо подключить SDK к проекту.
Минимальная версия поддерживаемой **Android SDK - 24 (Android 7.0)**

Добавьте в **settings.gradle** ссылку на репозиторий:

```groovy
maven {
    url 'https://artifactory-external.vkpartner.ru/artifactory/maps-sdk-android/'
}
```

Добавьте зависимость в **build.gradle** файл вашего модуля:

```groovy
implementation "com.vk.maps:maps-native-sdk:0.1.3477"
```

В итоге ваш **settings.gradle** может выглядеть, например, вот так:

```groovy
pluginManagement {
    repositories {
        gradlePluginPortal()
        google()
        mavenCentral()
    }
}
 
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
 
        maven {
            url 'https://artifactory-external.vkpartner.ru/artifactory/maps-sdk-android/'
        }
    }
}
```

А **build.gradle** файл модуля с SDK карт, например, вот так:

```groovy
plugins {
    ...
}
 
android {
    // ...
 
    defaultConfig {
        // ...
    }
 
    buildTypes {
        // ...
    }
 
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
 
    kotlinOptions {
        jvmTarget = '17'
    }
 
    buildFeatures {
        buildConfig true
    }
 
    packagingOptions {
        pickFirst 'lib/arm64-v8a/libc++_shared.so'
        pickFirst 'lib/arm64-v8a/libcore-native-sdk.so'
        pickFirst 'lib/x86_64/libc++_shared.so'
        pickFirst 'lib/x86_64/libcore-native-sdk.so'
        pickFirst 'lib/x86/libc++_shared.so'
        pickFirst 'lib/x86/libcore-native-sdk.so'
        pickFirst 'lib/armeabi-v7a/libc++_shared.so'
        pickFirst 'lib/armeabi-v7a/libcore-native-sdk.so'
    }
}
 
dependencies {
    // другие зависимости
 
    implementation "com.vk.maps:maps-native-sdk:0.0.48"
}
```

# 3. Подготовка к использованию SDK

Перед тем как карта сможет быть отображена необходимо произвести несколько действий.

## Обязательно.

Необходимо сконфигурировать SDK.

Это нужно делать один раз при запуске приложения или перед непосредственным использованием карты.

Для этого импортируйте в нужном файле MapsSDK

```kotlin
import com.vk.maps.MapsSdk
```

и сделайте вызов

```kotlin
MapsSdk.setup(apiKey = YOUR_API_KEY)
```

указав **API_KEY**, полученный согласно [инструкции](#1-получение-доступа)

**ВАЖНО**: повторный вызов метода setup не приведет к переконфигурированию SDK!

Указанный выше пример является минимально необходимым, но не исчерпывающим все возможные настройки.
Для получения подробных сведений изучите [страницу расширенных настроек](#4-расширенные-настройки)

## Опционально.

Существует возможность получения отладочной информации от рендер движка.
Для этого импортируйте следующие классы:

```kotlin
import com.vk.maps.corendk.logging.CoreNativeLogger
import com.vk.maps.corendk.logging.LogLevel
import com.vk.maps.corendk.logging.DefaultLogReceiver
```

Перед вызовом метода конфигурирования SDK

```kotlin
MapsSdk.setup(apiKey = YOUR_API_KEY)
```

Задайте **receiver** и настройте желаемый уровень сообщений, используя метод **setLevel(...)**

```kotlin
CoreNativeLogger.receiver = DefaultLogReceiver
CoreNativeLogger.setLevel(LogLevel.Trace)
```

Вместо **DefaultLogReceiver** вы можете задать собственный receiver, создав класс, реализующий интерфейс **LogReceiver**: 

```kotlin
object CustomLogReceiver : LogReceiver {
    private const val TAG = "YourTag"
    override fun onLogMessage(level: LogLevel, message: String) {
        when (level) {
            LogLevel.Trace -> Log.v(TAG, message)
            LogLevel.Debug -> Log.d(TAG, message)
            LogLevel.Info -> Log.i(TAG, message)
            LogLevel.Warn -> Log.w(TAG, message)
            LogLevel.Err -> Log.e(TAG, message)
            LogLevel.Critical -> Log.wtf(TAG, message)
            LogLevel.Off -> return
        }
    }
}
```

# 4. Расширенные настройки

Рассмотрим подробно все параметры, которые возможно указать при начальном конфигурировании SDK

```kotlin
fun setup(
    baseUrl: String = BASE_URL,
    apiKey: String,
    cacheDir: File? = null,
    maxCacheSizeBytes: Long = 0,
    cacheFileTTL: Int = 0,
    timeoutParams: NetworkTimeoutParams = NetworkTimeoutParams()
)
```

- **baseURL (String)**: SDK может работать в закрытом контуре, в котором будет расположен собственный тайловый сервер.
- **apiKey (String)**: процесс получения ключа описан в [инструкции](#1-получение-доступа)
- **cacheDir (File)**: файл дискового кеша, если не задан - кеш не будет использован. Поддерживается предварительно наполненный кеш.
- **maxCacheSizeBytes (Long)**: предельный размер кеша на диске в байтах, по умолчанию выключен
- **cacheFileTTL (Int)**: время жизни файлов кеша в секундах, по умолчанию - бесконечно
- **timeoutParams (NetworkTimeoutParams)**: параметры настройки таймаутов

Рассмотрим параметры класса **NetworkTimeoutParams**

```kotlin
class NetworkTimeoutParams(
    val tileReloadIntervalsSec: LongArray = longArrayOf(10, 20, 30, 50),
    val styleLoadTimeoutSec: Long = 30,
    val tileLoadTimeoutSec: Long = 30,
    val sourceLoadTimeoutSec: Long = 30,
    val geoJsonLoadTimeoutSec: Long = 30,
    val dataLoadTimeoutSec: Long = 30
)
```

- **tileReloadIntervalsSec (LongArray)**: количество раз и интервалы между попытками загрузить данные для отрисовки карты (тайлы) при отсутствии сетевого соединения.
- **styleLoadTimeoutSec (Long)**: таймаут в секундах для сетевого запроса загрузки стиля карты. По умолчанию: 30 секунд. 
- **tileLoadTimeoutSec (Long)**: таймаут в секундах для сетевого запроса загрузки данных для отрисовки карты (тайла). По умолчанию: 30 секунд. 
- **sourceLoadTimeoutSec (Long)**: таймаут в секундах для сетевого запроса загрузки данных, указанных в качестве источника в стиле (раздел стиля sources). По умолчанию: 30 секунд. 
- **geoJsonLoadTimeoutSec (Long)**: таймаут в секундах для сетевого запроса загрузки данных для отрисовки карты в формате GeoJSON. По умолчанию: 30 секунд. 
- **dataLoadTimeoutSec (Long)**: таймаут в секундах для сетевого запроса загрузки дополнительных данных (шрифты, иконки и т.п.) для отрисовки карты. По умолчанию: 30 секунд.

# 5. Добавление карты на экран

Чтобы добавить карту на экран с Legacy View, достаточно добавить MapView из пакета com.vk.maps на XML лэйаут, либо прямо в Kotlin код любым из стандартных способов.

В данном примере будет рассмотрен вариант добавления MapView при помощи Compose. Разберем по шагам настройку SDK, конфигурирование и непосредственно добавление карты на экран

Как было рассмотрено в [инструкции по подготовке к использованию SDK](#3-подготовка-к-использованию-sdk), выполним первоначальную конфигурацию SDK, например, в классе App нашего приложения:

```kotlin
class App : Application() {
 
    override fun onCreate() {
        super.onCreate()
 
        MapsSdk.setup(
            apiKey = BuildConfig.API_KEY,
            cacheDir = File(cacheDir.path, "tile_cache"),
            maxCacheSizeBytes = 100 * 1024 * 1024
        )
    }
}
```

В данном примере мы дополнительно добавили тайловый кэш размером 100 мегабайт.

**ВАЖНО**: После создания экземпляра **MapView** необходимо вызвать обязательный метод **applyConfig()** и передать туда объект начальной конфигурации карты **MapViewConfig**. Если **applyConfig()** не вызвать, приложение упадет!

Пример стартовой конфигурации:

```kotlin
mapView.applyConfig(
    MapViewConfig(
        center = LatLon(
            latitude = 59.94115,
            longitude = 30.36192
        ),
        zoomLevel = 12.0,
        cameraProjection = CameraProjection.Perspective(),
        style = Style.Type.Predefined(predefined = Style.PredefinedStyle.Simple),
        logoConfig = LogoConfig(
            logoAlignment = LogoConfig.Alignment.BottomRight,
            logoAdditionalPaddings = LogoConfig.AdditionalPaddings(
                verticalDp = 0f,
                horizontalDp = 0f
            )
        ),
        selectFeatures = FeaturesSelectionMode.All,
        markersOverlapMode = MarkersOverlapMode.Enabled
    )
)
```

В данном примере мы указали настройки конфигурации, которые будут рассмотрены в следующих статьях, например, координаты начального центра карты, ее зума, проекцию, стиль и так далее.

Для добавления карты при использовании Jetpack Compose, MapView необходимо обернуть в AndroidView, например, вот так:

```kotlin
@Composable
private fun MapUi(onMapViewCreated: (MapView) -> Unit) {
    val context = LocalContext.current
 
    Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.TopStart) {
        AndroidView(
            modifier = Modifier.fillMaxSize(),
            factory = {
                val mapView = MapView(context)
                mapView.applyConfig(...)
 
                mapView.eventsListener = { event ->
                    when (event) {
                        MapEvent.CurrentLocationButtonClicked -> {
                            // ваша application-specific логика при нажатии на кнопку текущей позиции
                        }
 
                        else -> {
                            // для упрощения другие события карты опущены
                        }
                    }
                }
 
                onMapViewCreated(mapView)
                mapView
            },
            update = { mapView ->
                // вы можете обновить здесь, что угодно, например, при получении текущей позиции пользователя,
                // отправить ее в карту с помощью метода mapView.userPointerController.setCurrentLocation(...)
            }
        )
    }
}
```

В данном примере рассмотрена возможность подписаться на события карты, например, на событие при клике на кнопку текущей позиции пользователя, а так же способ прокинуть выше созданную MapView.

При этом, чтобы использовать MapView вне блока factory, можно сделать так:

```kotlin
@Composable
fun MapScreen() {
    // вы можете использовать mapView после вызова onMapViewCreated
    var mapView by remember { mutableStateOf<MapView?>(null) }
 
    MapUi(onMapViewCreated = { mapView = it })
}
```

При необходимости задать стиль при создании MapView можно сделать это так:

```kotlin
@Composable
private fun MapUi(onMapViewCreated: (MapView) -> Unit) {
    val coroutineScope = rememberCoroutineScope()
 
    AndroidView(
        modifier = Modifier.fillMaxSize(),
        factory = {
            val mapView = MapView(it)
            mapView.applyConfig(...)
 
            coroutineScope.launch {
                try {
                    Style.createWithPredefinedStyle(Style.PredefinedStyle.Main).use { style ->
                        withContext(Dispatchers.Main) {
                            mapView.setStyle(style)
                        }
                    }
                } catch (e: Exception) {
                    e.printStackTrace()
                }
            }
            onMapViewCreated(mapView)
            mapView
        },
        update = {}
    )
}
```

Чтобы изменить уже имеющийся стиль, можно сделать, например, так:

```kotlin
mapView.getStyle()?.use { style ->
    style.addDataSource(...)
    style.addLayer(...)
    mapView.setStyle(style)
}
```

# 6. Слушатели MapView

MapView содержит следующие слушатели:

```kotlin
/**
 * Listener for next mode. Returns given [MapMode] by default.
 * Override this listener to redefine next map mode logic
 */
var nextModeListener: (nextMode: MapMode) -> MapMode = { nextMode -> nextMode }
 
/**
 * Listener mode updates. It's called when the current mode is updated
 */
var modeUpdateListener: (newMode: MapMode) -> Unit = {}
 
/**
 * Common listener for all map events
 */
var eventsListener: (MapEvent) -> Unit = {}
    set(value) {
        field = value
        mapEventsListeners.eventsListener = eventsListener
    }
 
/**
 * Common listener for all map errors
 */
var errorListener: (String) -> Unit = {}
    set(value) {
        field = value
        mapEventsListeners.errorListener = errorListener
    }
```

`var nextModeListener: (nextMode: MapMode) -> MapMode = { nextMode -> nextMode }` предназначен для управления логикой переключения режимов следования за позицией пользователя,
которую необходимо передавать в карту (при необходимости отображения позиции пользователя в каждом конкретном случае) через метод `mapView.userPointerController.setCurrentLocation(...)`.

Рассмотрим сами режимы следования:

```kotlin
/**
 * This class represents a set of available modes for map in conjunction with compass control and current location button
 */
sealed class MapMode {
    /**
     * The [Free] mode allows you to freely move the map without being tied to the marker of the user's current position on the
     */
    object Free : MapMode()
 
    /**
     * The [FollowLocation] mode fixes the center of the Map (taking into setted paddings) on the user's marker.
     */
    object FollowLocation : MapMode()
 
    /**
     * The [FollowBearingAndLocation] additionally changes the rotation angle of the Map according to the direction of the user's
     */
    object FollowBearingAndLocation : MapMode()
 
    /**
     * Get the next one mode
     * @return the next map mode after this one
     */
    fun next() = when (this) {
        Free -> FollowLocation
        FollowLocation -> FollowBearingAndLocation
        FollowBearingAndLocation -> FollowLocation
    }
}
```

- Режим **Free** - карта не следует ни за позицией пользователя, ни за направлением по сторонам света.
- Режим **FollowLocation** - карта следует за позицией пользователя, размещая указатель текущей позиции по центру экрана, если иное не задано параметрами смещения, но не следует за направлением пользователя по сторонам света.
- Режим **FollowBearingAndLocation** - карта следует за позицией и направлением пользователя по сторонам света, автоматически смещаясь на нужное расстояние в зависимости от уровня зума, и поворачиваясь на нужный угол. Режим удобен для реализации навигационных сценариев.

Как следствие, конкретно ваш пользовательский сценарий может не подразумевать наличие какого-то из режимов, например вам всегда нужен режим **Free**. Тогда вы можете переопределить **nextModeListener** и задать необходимую логику самостоятельно:

```kotlin
mapView.nextModeListener = { MapMode.Free }
```

Или наоборот всегда режим полного следования:

```kotlin
mapView.nextModeListener = { MapMode.FollowBearingAndLocation }
```

Или в особых случая нужно пропустить режим неполного следования:

```kotlin
mapView.nextModeListener = { nextMode ->
    if (skipFollowMode) {
        nextMode
    } else {
        if (nextMode == MapMode.FollowLocation) {
            MapMode.FollowBearingAndLocation
        } else {
            MapMode.Free
        }
    }
}
```

где skipFollowMode - любой флаг вашей логики, сообщающий о необходимости такого сценария.

`var modeUpdateListener: (newMode: MapMode) -> Unit = {}` сообщает на какой режим переключилась карта в результате действий пользователя или вашей логики.

`var eventsListener: (MapEvent) -> Unit = {}` предназначен для обратной связи с ядром SDK при работе с картой.

**ВАЖНО**: Вызовы данного метода будут происходить на каждый кадр отрисовки карты, если на карте что-то изменилось, например карту сдвинул пользователь или вы вызвали метод `mapView.cameraController.flyTo(...)`. Вызовы производятся в UI потоке, поэтому не размещайте сколь-либо тяжелую логику в данном методе в потоке вызова.

Рассмотрим возможные события:

```kotlin
/**
 *  [MapEvent] represents each event on map, like taps, camera moves, camera zoom events etc. Set [MapView] eventsListener
 *  to receive all map's events
 */
sealed class MapEvent {
    /**
     * Camera movement event
     * @param state - Current camera state
     * @param reason - One of the [CameraMovingReason] objects which means the cause of movement event
     * @param phase - Current movement phase [CameraMovingPhase]
     */
    class CameraMove(
        val state: CameraPosition,
        val reason: CameraMovingReason,
        val phase: CameraMovingPhase
    ) : MapEvent()
 
    /**
     * Tap event for [Marker]
     */
    class MarkerTap(
        val id: Int,
        val coordinates: EventCoordinates
    ) : MapEvent()
 
    /**
     * Tap event for [PlatformMarker]
     */
    class PlatformMarkerTap(val id: String) : MapEvent()
 
    /**
     * Tap event for [MapFeature]
     */
    class MapFeature(val details: MapFeatureDetails) : MapEvent()
 
    /**
     * Tap event for [GeoJSONFeature]
     */
    class GeoJSONFeature(val details: GeoJSONFeatureDetails) : MapEvent()
 
    /**
     * Map's tap event
     */
    class Tap(val coordinates: EventCoordinates) : MapEvent()
 
    /**
     * Map's long tap event
     */
    class LongTap(val coordinates: EventCoordinates) : MapEvent()
 
    /**
     * [MapShown] is triggered when map appears on screen
     */
    object MapShown : MapEvent()
 
    /**
     * [StyleSet] is triggered when map applied new style
     */
    object StyleSet : MapEvent()
 
    /**
     * [StyleUpdated] is triggered when map updated current style
     */
    object StyleUpdated : MapEvent()
 
    /**
     * [CurrentLocationButtonClicked] is triggered when user taps the current location button
     */
    object CurrentLocationButtonClicked : MapEvent()
}
```

**CameraMove** - событие о перерисовке кадра. В виду значительного количества подробностей данного события его описание вынесено в отдельный [раздел](#7-событие-cameramove)

**MarkerTap** - событие нажатия пользователем на маркер, добавленный через метод `mapView.overlayController.addMarker()`

Событие содержит:

- **id (Int)**: уникальный идентификатор маркера, который вы назначаете самостоятельно.
- **coordinates (EventCoordinates)**: координаты касания экрана пользователем:

```kotlin
data class EventCoordinates(
    val gpsCoordinates: LatLon,
    val uiCoordinates: PointD
)
```

**LatLon** и **PointD** в свою очередь представляют из себя:

```kotlin
data class LatLon(
    val latitude: Double,
    val longitude: Double
)
 
data class PointD(
    val x: Double,
    val y: Double
)
```

**MapFeature** -  событие нажатия пользователем на точку интереса (POI), информация о которой содержится в тайлах.

Событие содержит:

- **details (MapFeatureDetails)**: 

```kotlin
data class MapFeatureDetails(
    val refId: String,
    val isLongTap: Boolean,
    val coordinates: EventCoordinates
)
```

- **refId (String)**: уникальный идентификатор данной точки интереса, с помощью которого можно получить дополнительную информацию через запрос к публичному  web api по адресу: [https://maps.vk.com/api/search?q=refId](https://maps.vk.com/api/search?q=refId.). Подробная информация доступна [отдельном разделе](https://dev.vk.com/ru/vkmaps/search-and-geocoding/geocoding).
- **isLongTap (Boolean)**: флаг длительного нажатия на точку интереса (POI)
- **coordinates (EventCoordinates)**: координаты касания экрана пользователем, аналогичные описаным в пункте про MarkerTap


**GeoJSONFeature** - событие нажатия пользователем на добавленный вами источник данных в формате GeoJSON (линия, полилиния, полигон, мультиполигон) если при создании источника (MapDataSource) вы установили параметр **receiveTapEvents** в true.

Событие содержит:

- **details (GeoJSONFeatureDetails)**:

```kotlin
data class GeoJSONFeatureDetails(
    val geoJsonSourceId: String,
    val featureId: Long,
    val isLongTap: Boolean,
    val coordinates: EventCoordinates
)
```

Где

- **geoJsonSourceId (String)**: уникальный идентификатор источника (MapDataSource), который вы назначаете самостоятельно
- **featureId (Long)**:  уникальный идентификатор составной части (FeatureCollection) источника, согласно спецификации GeoJSON (https://datatracker.ietf.org/doc/html/rfc7946#section-3.2)
- **isLongTap (Boolean)**: флаг длительного нажатия на источник (MapDataSource)
- **coordinates (EventCoordinates)**: координаты касания экрана пользователем, аналогичные описаным в пункте про **MarkerTap**

**Tap** - событие одиночного нажатия пользователем на карту, если при этом пользователь не попал в маркер, точку интереса или добавленный вами источник.

Событие содержит:

- **coordinates (EventCoordinates)**: координаты касания экрана пользователем, аналогичные описаным в пункте про **MarkerTap**

**LongTap** - событие длительного нажатия пользователем на карту, если при этом пользователь не попал в маркер, точку интереса или добавленный вами источник.

Событие содержит:

- **coordinates (EventCoordinates)**: координаты касания экрана пользователем, аналогичные описаным в пункте про MarkerTap

**MapShown** - ядро SDK отравляет данное событие при первой отрисовке данных на карте. На данное событие можно ориентироваться например при нестабильной сети, чтобы показать пользователю полностью готовую карту, убрав размещенный поверх нее плейсхолдер.

**StyleSet** - ядро SDK отправляет данное событие когда вы устанавливаете новый (с логической точки зрения) стиль посредством метода `mapView.setStyle(...)`

**StyleUpdated** - ядро SDK отправляет данное событие когда вы изменяете текущий стиль карты, полученный из свойства `mapView.getStyle()` и применяете его изменения через `mapView.setStyle(...)`, пример:

```kotlin
mapView.getStyle()?.use { style ->
    style.addImage(
        key = iconId,
        pixelRatio = Resources.getSystem().displayMetrics.density,
        bitmap = bitmap
    )
    mapView.setStyle(style)
}
```

**ВАЖНО**: Style как и многие другие сущности из SDK являются **AutoCloseable**, поэтому настоятельно рекомендуется работать с ними через `use {...}` для автоматической очистки ресурсов.

**CurrentLocationButtonClicked** - событие нажатия пользователем на кнопку текущего местоположения.

# 7. Событие CameraMove

```kotlin
/**
 * Camera movement event
 * @param state - Current camera state
 * @param reason - One of the [CameraMovingReason] objects which means the cause of movement event
 * @param phase - Current movement phase [CameraMovingPhase]
 */
class CameraMove(
    val state: CameraPosition,
    val reason: CameraMovingReason,
    val phase: CameraMovingPhase
) : MapEvent()
```

## 1. state - текущее состояние камеры:

```kotlin
/**
 * Particular camera position
 * @param zoom - Current zoom level [0 - 20]
 * @param bearing - Current camera bearing angle in degrees
 * @param pitch - Current camera pitch angle in degrees
 * @param center - Camera center point
 * @param bounds - Map bounds geographic coordinates of current viewport
 */
data class CameraPosition(
    val zoom: Double,
    val bearing: Double,
    val pitch: Double,
    val center: LatLon,
    val bounds: MapBounds
)
```

Где:

- **zoom (Double)**: текущий уровень зума (по умолчанию находится в диапазоне от 0.0 до 20.0).
- **bearing (Double)**: текущий угол поворота карты относительно направления на север, в градусах.
- **pitch (Double)**: текущий угол наклона карты (2.5D проекция), по умолчанию находится в диапазоне от 0.0 до 60.0 градусов.
- **center (LatLon)**: географические координаты текущего центра карты, если карта отображается на весь экран - совпадает с центром экрана.
- **bounds (MapBounds)**: географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если bearing равен нулю)

```kotlin
/**
 * [MapBounds] represents rectangle with the specified corner's coordinates
 * @param southWest - first corner
 * @param northEast - second corner
 *
 * |------------------[northEast]
 * |                            |
 * |                            |
 * [southWest]------------------|
 */
data class MapBounds(
    val southWest: LatLon,
    val northEast: LatLon
)
```

## 2. reason - причина по которой произошло изменение состояния камеры (перерисовка кадра)

```kotlin
/**
 * [CameraMovingReason] is the cause why camera started movement. It allows, for example, to get the difference
 * between user interaction with map and API call [com.vk.maps.MapView.cameraController] flyTo
 */
sealed class CameraMovingReason {
    /**
     * Caused by some API call like flyTo
     */
    object Code : CameraMovingReason()
 
    /**
     * Reason for custom usage
     */
    class Custom(val any: Any) : CameraMovingReason()
 
    /**
     * Caused by logic related to follow user location mode
     */
    object FollowMode : CameraMovingReason()
 
    /**
     * Caused by user interaction with map
     */
    object Gesture : CameraMovingReason()
 
    /**
     * Caused by inertia after user's gesture
     */
    object Inertia : CameraMovingReason()
 
    /**
     * Caused by one of controls like [com.vk.maps.compass.CompassView], [com.vk.maps.zoom.ZoomView] etc.
     */
    class Control(val control: MapEvent.Control) : CameraMovingReason()
}
```

Где:

- **Code** - изменение состояния карты произошло без непосредственного участия пользователя, например вы вызвали метод `mapView.cameraController.flyTo(...)`
- **Custom (any: Any)** - описанные выше причины не всегда позволяют разграничить все возможные пользовательские сценарии, вы можете указать свою собственную причину, будь то какой-то примитив, типа строки или числа, или же состояние какого-нибудь конечного автомата в вашей логике.
- **FollowMode** - карта перешла или находится в режиме следования за позицией пользователя.
- **Gesture** - пользователь взаимодействовал с картой жестами.
- **Inertia** - пользователь прекратил взаимодействовать с картой напрямую, но его последний жест запустил механизм движения камеры по инерции.
- **Control (element: MapsNativeSDK.MapEvent.Control)** - пользователь взаимодействовал с каким-то из штатных контролов карты, с указанием с каким именно. 

```kotlin
/**
 * Represents a kind of control which triggered camera movement
 */
sealed class Control {
    object ZoomButtons : Control()
    object CurrentLocation : Control()
    object ZoomArea : Control()
    object Compass : Control()
}
```

Где:

- **ZoomButtons** - штатные кнопки +\- управления зумом.
- **CurrentLocation** - штатная кнопка перемещения камеры к текущему местоположению пользователя.
- **ZoomArea** - штатная невидимая полоска управления зумом.
- **Compass** - штатный компас, нажатие на его разворачивает карту в положение север сверху.

## 3. phase - этапы изменения состояния камеры

```kotlin
/**
 * Camera movement phase
 */
enum class CameraMovingPhase(...) {
    /**
     * Animation began
     */
    Began(0),
 
    /**
     * Animation during execution
     */
    Changed(1),
 
    /**
     * One animation was finished
     */
    Ended(2),
 
    /**
     * Animation cancelled by gesture or other animation
     */
    Cancelled(3),
 
    /**
     * All animations were finished
     */
    Finished(4);
}
```

Где:

- **Began** - ядро SDK приняло команду на анимированное изменение камеры.
- **Changed** - анимация находится в процессе выполнения.
- **Ended** -  закончилась текущая анимация из цепочки (цепочка может быть в том числе только из одной анимации)
- **Cancelled** - выполнение анимации было прервано либо пользователем, касанием экрана, либо вашим вызовом любого метода управления камерой в котором анимация была выключена.
- **Finished** - цепочка анимаций завершилась.

**ВАЖНО**: если вы перемещаете камеру кодом без указания параметров анимации или задаете нулевую длительность анимации - ядро SDK отправит только одно событие **CameraMove**, в котором phase всегда будет в состоянии **Ended**.


# 8. Настройка UI элементов карты

## 1. Компас

<img width="302" alt="image" src="https://github.com/user-attachments/assets/2c15493a-c95a-4095-8851-3b3938062519">

Управление отображением компаса:

```kotlin
mapView.compassVisible = true  // отобразить
mapView.compassVisible = false // скрыть
```

По умолчанию компас включен.

Нажатие на компас разворачивает карту в положение север сверху.

## 2. Кнопки зума

<img width="302" alt="image" src="https://github.com/user-attachments/assets/28d47d2e-a7c0-4a74-88c1-89260dd3ffaf">

Управление отображением кнопок зума:

```kotlin
mapView.zoomButtonsVisible = true  // отобразить
mapView.zoomButtonsVisible = false // скрыть
```

По умолчанию кнопки зума отображаются.

## 3. Кнопка текущей позиции

<img width="302" alt="image" src="https://github.com/user-attachments/assets/49dca4a6-d9fb-412e-bce7-ea962429e0b2">

Управление отображением кнопки текущей позиции:

```kotlin
mapView.currentLocationButtonVisible = true  // отобразить
mapView.currentLocationButtonVisible = false // скрыть
```

По умолчанию кнопка текущей позиции отображаются.

## 4. Полоска зума

<img width="302" alt="image" src="https://github.com/user-attachments/assets/38209deb-a833-4815-b167-9de9f9c6e6f8">

На данной иллюстрации область полоски зума специально выделена красным для понимания, где она и какого размера. В реальности она невидима.

Управление включением полоски зума:

```kotlin
mapView.scrollToZoomAreaEnabled = true  // включить
mapView.scrollToZoomAreaEnabled = false // выключить
```

По умолчанию полоска зума включена.

Действия: слайд вверх  - уменьшение зума, слайд вниз - увеличение зума.

## 5. Логотип

|   |   |
|---|---|
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/ed2e5b4b-3216-4ab6-ac00-d56af9ff901e"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/3de078bd-6e4a-4d7f-b993-c66b080859aa"> |
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/94a280c7-cb73-4fb8-ab3c-8617be3b5bbd"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/b37433e4-3965-44bb-bbd5-9b08c12a9b3f"> |

Для логотипа доступны несколько настроек:

```kotlin
LogoConfig.Alignment.BottomRight // правый нижний угол, по умолчанию
LogoConfig.Alignment.BottomLeft  // левый нижний угол
LogoConfig.Alignment.TopLeft     // верхний левый угол
LogoConfig.Alignment.TopRight    // верхний правый угол
```

Логотипу можно добавить дополнительные отступы от краев экрана

```kotlin
LogoConfig.AdditionalPaddings(verticalDp = 0f, horizontalDp = 0f)
```

**ВАЖНО**: при использовании карты вы не должны перекрывать логотип собственными UI элементами, когда карта занимает больше 70% экрана. 

# 9. Управление камерой

Для управления камерой используется класс **CameraController**, доступ к которому осуществляется через **MapView**:

```kotlin
mapView.cameraController
```

## 1. Положение камеры

Для изменения положения используйте метод **flyTo**:

```kotlin
/**
 * Move camera to new position
 * @param cameraOptions camera params
 * @param animationOptions optional animation params
 * @param cameraMovingReason reason of camera moving
 * @param resetFollowingMode camera following mode reset
 * @param callback completion
 * */
fun flyTo(
    cameraOptions: CameraOptions,
    animationOptions: AnimationOptions?,
    cameraMovingReason: MapEvent.CameraMovingReason = MapEvent.CameraMovingReason.Code,
    resetFollowingMode: Boolean = false,
    callback: (MapEvent.MapCameraAnimationResult) -> Unit = {}
)
```

**CameraOptions** представляет собой:

```kotlin
/**
 * Class which describes properties of camera
 * @param coordinates coordinates of center or anchor of camera.
 * You can pass coordinates of camera center - [Coordinates.Center] (taking into account paddings)
 * or coordinates of anchor - [Coordinates.Around], or not pass any data - [Coordinates.None].
 * Anchor is the point around which will change bearing
 * @param zoom zoom of the Map
 * @param bearingDegrees bearing (rotation) of the map, measured in degrees counter-clockwise from north
 * @param padding dimensions in dp applied on each side of the viewport for shifting the center point
 * @param pitchDegrees angle of the Map's pitch
 */
data class CameraOptions(
    val coordinates: Coordinates,
    val zoom: Double? = null,
    val bearingDegrees: Double? = null,
    val padding: MapInsets? = null,
    val pitchDegrees: Double? = null
) {
    sealed interface Coordinates {
        object None : Coordinates
        class Center(val latLon: LatLon) : Coordinates
        class Around(val latLon: LatLon) : Coordinates
    }
}
```

Где:

- `val coordinates: Coordinates` - координаты. Позволяют задать лететь к точке (Coordinates.Center) или относительно точки (Coordinates.Around)
- `val zoom: Double?` - уровень зума (по умолчанию диапазон 0.0 ... 20.0)
- `val bearingDegrees: Double?` - угол поворота камеры относительно направления на север (значение 0) в градусах
- `val padding: MapInsets?` - отступы по сторонам экрана для смещения центра камеры
- `val pitchDegrees: Double?` - угол наклона камеры в проекции 2.5D  в градусах (по умолчанию диапазон 0.0 ... 60.0) 

**MapInsets** представляет собой:

```kotlin
/**
 * Map insets in dp
 */
data class MapInsets(
    val leftDp: Double = 0.0,
    val topDp: Double = 0.0,
    val rightDp: Double = 0.0,
    val bottomDp: Double = 0.0
)
```

**AnimationOptions** представляет собой:

```kotlin
/**
 * Class which describes properties of animation
 * @param easing kind of easing interpolation
 * @param duration animation duration
 * @param speed animation speed
 */
data class AnimationOptions(
    val easing: Easing,
    val duration: Duration? = null,
    val speed: AnimationSpeed = AnimationSpeed.None
) {
    sealed interface Easing {
        class FlyTo(val zooming: Zooming = Zooming.None) : Easing
        object Linear : Easing
        object EaseIn : Easing
        object EaseOut : Easing
        object EaseInOut : Easing
    }
 
    sealed interface Zooming {
        object None : Zooming
        class Curve(val value: Double) : Zooming
        class Zoom(val value: Double) : Zooming
    }
 
    sealed class Duration(val millis: Int) {
        class ExactMillis(millis: Int) : Duration(millis)
        class MaxMillis(millis: Int) : Duration(millis)
    }
 
    sealed interface AnimationSpeed {
        object None : AnimationSpeed
        class Speed(val value: Double) : AnimationSpeed
        class ScreenSpeed(val value: Double) : AnimationSpeed
    }
}
```

**Easing** представляет собой:

```kotlin
sealed interface Easing {
    class FlyTo(val zooming: Zooming = Zooming.None) : Easing
    object Linear : Easing
    object EaseIn : Easing
    object EaseOut : Easing
    object EaseInOut : Easing
}
```

**FlyTo** - анимация "колокола", имеет опциональный параметр zooming (подробный разбор доступен в научной [статье](https://www.win.tue.nl/~vanwijk/zoompan.pdf))

**Linear** - линейная анимация

**EaseIn** - плавное начало, резкое окончание анимации

**EaseOut** - плавное окончание, резкое начало анимации

**EaseInOut** - плавное начало, резкий переход к окончанию, плавное окончание анимации

**Zooming** представляет собой:

```kotlin
sealed interface Zooming {
    object None : Zooming
    class Curve(val value: Double) : Zooming
    class Zoom(val value: Double) : Zooming
}
```

**Duration** представляет собой варианты длительности анимации:

```kotlin
sealed class Duration(val millis: Int) {
    class ExactMillis(millis: Int) : Duration(millis)
    class MaxMillis(millis: Int) : Duration(millis)
}
```

**ExactMillis(millis: Int)** - строго заданная длительность анимации в секундах.

**MaxMillis(millis: Int)** - автоматический расчет длительности, на основании расстояния между точками, ограниченный по верхней границе.

Пояснение: визуальная скорость анимации будет сильно разниться, если задать линейную длительность, допустим, 2 секунды, при пролетах камеры расстояния эквивалентного 1 км и 1000 км, именно для сохранения визуальной скорости перемещения камеры и служит **MaxMillis(millis: Int)**. Ядро SDK самостоятельно рассчитает длительность, но для особо длинных перелетов (например, Москва - Владивосток) вы можете ограничить по верхней границы, допустим, 5 секунд. Таким образом, получится, что в 99% случаев скорость перемещения камеры будет одинаковой и только для особо далеких перелетов будет быстрее, чем обычно.

**AnimationSpeed** представляет собой:

```kotlin
sealed interface AnimationSpeed {
    object None : AnimationSpeed
    class Speed(val value: Double) : AnimationSpeed
    class ScreenSpeed(val value: Double) : AnimationSpeed
}
```

Вернемся к методу **flyTo**:

**cameraMovingReason: MapEvent.CameraMovingReason** описан в главе [7. Событие CameraMove](#7-событие-cameramove). Это причина, по которой произошло изменение состояния камеры (перерисовка кадра). По умолчанию в слушателе событий внутри MapView (eventsListener) на событие CameraMove,  свойство reason будет иметь значение Code. Посколько это не всегда удобно для создания пользовательских сценариев, тут, в вызове **flyTo** можно передать любой объект в качестве причины, в таком случае свойство reason события CameraMove уже будет иметь значение **Custom(val any: Any)**.

**resetFollowingMode: Boolean** - должна ли карта перейти в режим Free при обработке данного вызова **flyTo**

**callback: (MapEvent.MapCameraAnimationResult) -> Unit** - опциональный блок кода, который будет вызван с результатом выполнения вызова **flyTo**

**MapCameraAnimationResult** представляет собой:

```kotlin
sealed interface MapCameraAnimationResult {
    object Ended : MapCameraAnimationResult
    object Cancelled : MapCameraAnimationResult
}
```

Где:

- **Ended** - камера перемещена в заданное положение.
- **Canceled** - операция была отменена, либо касанием экрана пользователем во время анимации, либо другим вызовом flyTo без анимации.

**Также доступны методы и свойства установки и запроса текущих значений по повороту, наклону и зуму.**

Получение текущего угла поворота камеры:

```kotlin
/**
 * Get current camera bearing angle in degrees
 * */
val bearingDegrees: Double
```

Установка угла поворота камеры:

```kotlin
/**
 * Set camera bearing degrees
 * @param degrees new bearing degrees
 * @param animationDurationMillis animation time in milliseconds, zero or negative value equals no animation
 * @param cameraMovingReason //TODO
 *
 * Attention!
 * Bearing can not be changed during isNorthAlwaysUp is active
 * */
fun setBearing(
    degrees: Double,
    animationDurationMillis: Int,
    cameraMovingReason: MapEvent.CameraMovingReason = MapEvent.CameraMovingReason.Code
)
```

Где:

- **degrees: Double** - значение угла поворота в градусах.
- **animationDurationMillis: Int** - длительность анимации в миллисекундах, значение 0 - без анимации
- **cameraMovingReason: MapEvent.CameraMovingReason** - возможность указать свою собственную причину изменения угла для обработки в слушателе eventsListener класса MapView. По умолчанию используется **Code**.

Получение угла наклона камеры в проекции 2.5D:

```kotlin
/**
 * Get current camera pitch angle in degrees
 * */
val pitchDegrees: Double
```

Установка угла наклона камеры в проекции 2.5D:

```kotlin
/**
 * Set camera pitch degrees
 * Default angle is zero
 * Max angle is 60 degrees
 * @param degrees new pitch degrees
 * @param animationDurationMillis animation time in milliseconds, zero or negative value equals no animation
 * @param cameraMovingReason //TODO
 */
fun setPitch(
    degrees: Double,
    animationDurationMillis: Int,
    cameraMovingReason: MapEvent.CameraMovingReason = MapEvent.CameraMovingReason.Code
)
```

Где:

- **degrees: Double** - значение угла наклона в градусах.
- **animationDurationMillis: Int** - длительность анимации в миллисекундах, значение 0 - без анимации
- **cameraMovingReason: MapEvent.CameraMovingReason** - возможность указать свою собственную причину изменения угла для обработки в слушателе eventsListener класса MapView. По умолчанию используется **Code**.

Получение текущего уровня зума:

```kotlin
/**
 * Current zoom of camera
 */
val zoom: Double
```

Уровень зума, по умолчанию находится в диапазоне **0.0 ... 20.0**, значения диапазоне доступны в свойствах **mapView.minZoom и mapView.maxZoom**:

```kotlin
/**
 * Current min zoom of camera
 */
val minZoom: Double?
 
/**
 * Current max zoom of camera
 */
val maxZoom: Double?
```

Установка уровня зума:

```kotlin
/**
 * Set zoom level
 * Can be between minZoom and maxZoom. Invalid values will be automatically corrected
 * @param zoom zoom level
 * @param anchor anchor point to zoom around
 * @param animationDurationMillis animation time in milliseconds, zero or negative value equals no animation
 * @param reason reason of camera moving
 * */
fun setZoom(
    zoom: Double,
    anchor: PointD? = null,
    animationDurationMillis: Int = 100,
    reason: Any? = null
)
```

Где:

- **zoom: Double** - новое значение зума в диапазоне 0.0 ... 20.0.
- **anchor: PointD?** - якорь, точка экрана, которая после изменения зума окажется в центре карты.
- **animationDurationMillis: Int** - длительность анимации в миллисекундах, значение 0 - без анимации.
- **reason: Any?** - возможность указать свою собственную причину изменения угла для обработки в слушателе eventsListener класса MapView. По умолчанию используется **Code**.

Установка собственного диапазона значений зума:

```kotlin
/**
 * Set the allowed zoom bounds
 * Incorrect values will be ignored
 * @param minZoom min bound of zoom
 * @param maxZoom max bound of zoom
 * */
fun setZoomRange(minZoom: Double?, maxZoom: Double?)
```

Где:

- **minZoom: Double?** - значение нижней границы
- **maxZoom: Double?** - значение верхней границы

**ВАЖНО**: значение нижней границы должно быть меньше или равно значению верхней границы

Увеличение зума:

```kotlin
/**
 * Increase the zoom level by a value
 * Incorrect values will be ignored
 * @param step value to increase the zoom level
 * @param animationDurationMillis animation time in seconds, zero or negative value equals no animation
 * @param reason reason of camera moving
 * */
fun zoomIn(step: Double, animationDurationMillis: Int = 100, reason: Any? = null)
```

Где:

- **step: Double** - шаг значения увеличения.
- **animationDurationMillis: Int** - длительность анимации в миллисекундах, значение 0 - без анимации.
- **reason: Any?** - возможность указать свою собственную причину изменения угла для обработки в слушателе eventsListener класса MapView. По умолчанию используется **Code**.

Уменьшение зума:

```kotlin
/**
 * Decrease the zoom level by a value
 * Incorrect values will be ignored
 * @param step value to decrease the zoom level
 * @param animationDurationMillis animation time in seconds, zero or negative value equals no animation
 * @param reason reason of camera moving
 * */
fun zoomOut(step: Double, animationDurationMillis: Int = 100, reason: Any? = null)
```

Где:

- **step: Double** - шаг значения уменьшения.
- **animationDurationMillis: Int** - длительность анимации в миллисекундах, значение 0 - без анимации.
- **reason: Any? **- возможность указать свою собственную причину изменения угла для обработки в слушателе eventsListener класса MapView. По умолчанию используется **Code**.

Вписать заданный прямоугольник по географическим координатам в экран:

```kotlin
/**
 * Method for setting camera projection to fit rectangular area
 * @param northEast [LatLon] coordinate of the north east rectangle corner
 * @param southWest [LatLon] coordinate of the south west rectangle corner
 * @param padding [MapInsets] additional paddings for map
 * @param animationDurationMillis animation duration in milliseconds
 * @param cameraMovingReason (optional) one of the [MapEvent.CameraMovingReason]
 */
fun fitBounds(
    northEast: LatLon,
    southWest: LatLon,
    padding: MapInsets,
    animationDurationMillis: Int,
    cameraMovingReason: MapEvent.CameraMovingReason = MapEvent.CameraMovingReason.Code
)
```

Где:

- **northEast: LatLon** - географические координаты северо-восточного угла карты (правый верхний угол, если bearing равен нулю).
- **southWest: LatLon** - географические координаты юго-западного угла карты (нижний левый угол, если bearing равен нулю).
- **padding: MapInsets** - отступы по сторонам экрана для смещения центра камеры.
- **animationDurationMillis: Int** - длительность анимации в миллисекундах, значение 0 - без анимации.
- **cameraMovingReason: MapEvent.CameraMovingReason** - возможность указать свою собственную причину изменения угла для обработки в слушателе eventsListener класса MapView. По умолчанию используется **Code**.

Установить отступы по сторонам экрана:

```kotlin
/**
 * Set map paddings
 * @param padding [MapInsets] - padding values
 * @param animationDurationMillis animation duration in milliseconds
 * @param cameraMovingReason (optional) one of the [MapEvent.CameraMovingReason]
 */
fun setPadding(
    padding: MapInsets,
    animationDurationMillis: Int,
    cameraMovingReason: MapEvent.CameraMovingReason = MapEvent.CameraMovingReason.Code
)
```

Где:

- **padding: MapInsets** - отступы по сторонам экрана для смещения центра камеры.
- **animationDurationMillis: Int** - длительность анимации в миллисекундах, значение 0 - без анимации.
- **cameraMovingReason: MapEvent.CameraMovingReason** - возможность указать свою собственную причину изменения угла для обработки в слушателе eventsListener класса MapView. По умолчанию используется **Code**.

Получить значение координат юго-западного и северо-восточного углов карты:

```kotlin
/**
 * Get map bounds geographic coordinates of current viewport
 * */
val mapBounds: MapBounds
```

Получить георафические координаты центра карты:

```kotlin
/**
 * Get map center geographic coordinate of current viewport
 * */
val centerCoordinates: LatLon
```

Рассчитать значение координат юго-западного и северо-восточного углов карты:

```kotlin
/**
 * Get [MapBounds] from all possible camera options without affecting camera
 */
fun getBoundsFromCameraParams(cameraOptions: CameraOptions): MapBounds?
```

**CameraOptions** описан в начале данной статьи.

**Примечание**: вызов аналогичен в своей логике вызову **flyTo**, но без фактического перемещения камеры.

Рассчитать UI координаты по географическим координатам:

```kotlin
/**
 * Get point on device screen by map location
 * @param coordinates [LatLon] location on map
 * @return [PointD] point on the screen
 */
fun viewPointByCoordinates(coordinates: LatLon): PointD?
```

Где:

- **coordinates: LatLon **- географические координаты.
- **Возвращаемое значение (PointD?)** - UI координаты, значение не будет доступно, если при создании **MapViewConfig** в свойстве **cameraProjection** было задано значение **Earth**, а запрашиваемые координаты находятся на "обратной" стороне планеты относительно текущего положения проекции.

Рассчитать географические координаты по UI координатам:

```kotlin
/**
 * Get coordinates by point on screen
 * @param point [PointD] object which represents point on screen
 * @return [LatLon] coordinates of desired point
 */
fun coordinatesByViewPoint(point: PointD): LatLon
```

Где:

- **point: PointD** - UI координаты интересующей вас точки
- **Возвращаемое значение (LatLon)** - географические координаты, значение может быть недоступно для точек, находящихся за пределами экрана, т.к. в некоторых случаях такой расчет приводит к делению на ноль.

Рассчитать количество точек экрана в метре географической длины на заданном зуме:

```kotlin
/**
 * Points to meters ratio
 * Shows how many points of screen at one meter
 * @param zoom required zoom level
 * @param coordinates screen point coordinates
 * */
fun pointsPerMeter(zoom: Double, coordinates: LatLon): Double
```

Где:

- **zoom: Double** - уровень зума для расчета.
- **coordinates: LatLon** - географические координаты точки для расчета.
- **Возвращаемое значение (Double)** - количество точек экрана.

Рассчитать расстояния в метрах в географической точки относительно заданного уровня зума:

```kotlin
/**
 * Meters to points ratio
 * Shows how many meters at one point of screen
 * @param zoom required zoom level
 * @param coordinates screen point coordinates
 * */
fun metersPerPoint(zoom: Double, coordinates: LatLon): Double
```

Где:

- **zoom: Double** - уровень зума для расчета.
- **coordinates: LatLon** - географические координаты точки для расчета
- **Возвращаемое значение (Double)** - расстояние в метрах.

## 2. Управление инерцией

Инерция движения камеры в зависимости от скорости жеста пользователя обычно улучшает пользовательский опыт, однако бывают сценарии, где необходимо либо уменьшить силу инерции, либо полностью ее отключить.

SDK предоставляет возможность управлять инерцией сдвига (скролла), изменения масштаба (зума) и поворота.

Инерция сдвига (скролла):

```kotlin
/**
 * Deceleration rate of scroll inertia
 */
fun setScrollInertiaRate(decelerationRate: Double)
```

По умолчанию для инерции скролла предусмотрено значение **0.998**.

**0.0** - выключение инерции.

Инерция зума:

```kotlin
/**
 * Deceleration rate of zoom inertia
 */
fun setZoomInertiaRate(zoomPerSecond: Double)
```

По умолчанию для инерции зума предусмотрено значение **10.0**.

**0.0** - выключение инерции.

Инерция поворота:

```kotlin
/**
 * Deceleration rate of rotation inertia
 */
fun setRotationInertiaRate(degreesPerSecond: Double)
```

По умолчанию для инерции поворота предусмотрено значение **360.0**.

**0.0** - выключение инерции.

# 10. Управление отображением текущей позиции пользователя

Для управления отображением текущей позиции пользователя используется класс **UserPointerController**.

Рассмотрим имеющиеся в классе поля:

```kotlin
/**
 * Get user pointer current coordinates
 */
val coordinates: LatLon?
 
/**
 * Get user pointer current accuracy in meters
 */
val accuracyMeters: Double?
 
/**
 * Get user pointer current bearing angle in degrees
 */
val bearingDegrees: Double?
 
/**
 * Set user pointer visibility
 */
var visible: Boolean
```

- **val coordinates: LatLon?** - координаты пользователя
- **val accuracyMeters: Double?** - точность в метрах
- **val bearingDegrees: Double?** - направление "взгляда" пользователя в градусах
- **var visible: Boolean** - получить или применить видимость индикатора пользователя

Далее следуют два перегруженных метода - **setCurrentLocation**. Первый с указанием **bearingDegrees**:

```kotlin
/**
 * Set new user pointer coordinates, bearing and accuracy
 * @param coordinates Coordinates of user pointer on map. Pass coordinates as null to remove marker from map
 * @param bearingDegrees Bearing degrees of user pointer Pass bearing as null to hide bearing indicator from user marker
 * @param accuracyMeters Accuracy of user pointer in meters. Pass null to remove accuracy
 * @param durationMillis Duration of user pointer moving animation in milliseconds. Pass null to disable animation
 * */
fun setCurrentLocation(
    coordinates: LatLon?,
    bearingDegrees: Double?,
    accuracyMeters: Double?,
    durationMillis: Int? = null
)
```

Второй - без:

```kotlin
/**
 * Set new user pointer coordinates and accuracy
 * @param coordinates Coordinates of user pointer on map. Pass coordinates as null to remove marker from map
 * @param accuracyMeters Accuracy of user pointer in meters. Pass null to remove accuracy
 * @param durationMillis Duration of user pointer moving animation in milliseconds. Pass null to disable animation
 * */
fun setCurrentLocation(
    coordinates: LatLon?,
    accuracyMeters: Double?,
    durationMillis: Int? = null
)
```

Данные методы служат для указания текущей позиции пользователя на карте.

- **coordinates: LatLon?** - координаты пользователя
- **accuracyMeters: Double?** - точность в метрах
- **bearingDegrees: Double?** - направление "взгляда" пользователя в градусах
- **durationMillis: Int?** - длительность анимации смены предыдущего состояния позиции пользователя на новое

Имеем так же метод **setCurrentLocationBearing**, который позволяет отдельно задать направление "взгляда" пользователя:

```kotlin
/**
 * Set new user pointer bearing
 * @param bearingDegrees Bearing degrees of user pointer. Pass bearing as null to hide bearing indicator from user marker
 * @param durationMillis Duration of user pointer moving animation in milliseconds. Pass null to disable animation
 * */
fun setCurrentLocationBearing(
    bearingDegrees: Double?,
    durationMillis: Int? = null
)
```

- **bearingDegrees: Double?** - направление "взгляда" пользователя в градусах
- **durationMillis: Int?** - длительность анимации смены предыдущего состояния позиции пользователя на новое

# 11. Управление оверлеями

За управление оверлеями отвечает класс **OverlayController**.

**OverlayController** содержит **markerClickListener** для слушания событий кликов по маркерам:

```kotlin
/**
 * Listener for marker clicks
 */
var markerClickListener: (controller: OverlayController, marker: Int) -> Unit
```

Где **marker: Int** - уникальный идентификатор маркера.

Для добавления маркера на карту используется метод **addMarker**:

```kotlin
/**
 * Add marker on map
 * @param marker marker object
 */
@UiThread
fun addMarker(marker: Marker)
```

**ВАЖНО**: Идентификатор маркера должен быть больше либо равен нулю, иначе будет выброшено исключение **InvalidParameterException("id is less than 0.")**


Класс **Marker** представляет из себя:

```kotlin
/**
 * Represents marker which can be added on map
 */
data class Marker(
    val id: Int,
    val latLon: LatLon,
    val iconId: String,
    val alignment: MarkerImageAlignment,
    var zIndex: Int
)
```

Где:

- **id: Int** - уникальный идентификатор маркера
- **latLon: LatLon** - координаты маркера
- **iconId: String** - идентификатор иконки, которая будет использоваться маркером
- **alignment: MarkerImageAlignment** - выравнивание маркера
- **zIndex: Int** - положение маркера по оси Z

Класс **MarkerImageAlignment** представляет из себя:

```kotlin
/**
 * Marker image alignment
 * @param anchor image anchor
 * @param offsetDp image offset from left and top
 */
class MarkerImageAlignment(
    val anchor: Anchor = Anchor.Center,
    val offsetDp: PointF = PointF(x = 0f, y = 0f)
) {
    /**
     * Marker image alignment Anchor king
     */
    sealed interface Anchor {
        object Center : Anchor
        object Top : Anchor
        object Bottom : Anchor
        object Right : Anchor
        object Left : Anchor
        object BottomLeft : Anchor
        object BottomRight : Anchor
        object TopLeft : Anchor
        object TopRight : Anchor
    }
}
```

Где:

- **anchor: Anchor** - выравнивание маркера. По умолчанию Anchor.Center
- **offsetDp: PointF** - смещение маркера относительно осей X и Y

**PointF** - это просто класс с двумя Float параметрами:

```kotlin
/**
 * Represents point with x and y coordinated given in [Float] format
 */
data class PointF(
    val x: Float,
    val y: Float
)
```

Чтобы добавить маркер на карту, нужно предварительно добавить значок для маркера в стиль. Сделать это можно, например, вот так:

```kotlin
val iconId = "someIconId"
 
mapView.getStyle()?.use { style ->
    style.addImage(
        key = iconId,
        pixelRatio = Resources.getSystem().displayMetrics.density,
        bitmap = bitmap
    )
    mapView.setStyle(style)
}
```

Здесь bitmap - это заранее подготовленный bitmap в качестве иконки.

Теперь можно использовать iconId добавленной в стиль иконки для добавлении маркера на карту:

```kotlin
val markerId = 123
 
addMarker(
    Marker(
        id = markerId,
        latLon = LatLon(
            latitude = Random.nextDouble(59.94015, 59.94215),
            longitude = Random.nextDouble(30.36092, 30.36292)
        ),
        iconId = iconId,
        alignment = MarkerImageAlignment(anchor = MarkerImageAlignment.Anchor.Center),
        zIndex = 0
    )
)
```

Рассмотрим остальные методы для работы с оверлеями.

Удаление маркера с карты:

```kotlin
/**
 * Remove marker from map
 * @param id Marker id to be removed
 */
@UiThread
fun removeMarker(id: Int)
```

Где **id: Int** - это идентификатор маркера.

При этом, если иконка больше не требуется для работы с другими маркерами, ее так же можно удалить из стиля:

```kotlin
mapView.getStyle()?.use { style ->
    style.removeImage(key = iconId)
    mapView.setStyle(style)
}
```

Удаление всех маркеров с карты:

```kotlin
/**
 * Remove all markers from map
 */
@UiThread
fun removeAllMarkers()
```

**ВАЖНО**: если необходимо добавить большое количество маркеров, то, с точки зрения их появления на карте, предпочтительнее будет сначала добавить маркеры и только после этого обновить стиль с картинкой для них, т.к. в таком случае на экране они все появятся одновременно. 

# 12. Стиль

Стиль - это информация в формате JSON, которая определяет, что и в каком порядке должно быть нарисовано на карте, и как оно должно быть оформлено. Спецификация стиля довольно обширна и позволяет отображать на карте большое количество разнообразных объектов. В общем случае стиль состоит из источников данных (описывают, что должно быть отображено) и слоев (описывают, как это отображать). В MapsNativeSDK для работы со стилями предназначен тип Style.

Вы можете использовать предустановленные или собственные стили. Первичный стиль необходимо указать при создании объекта карты, позже, при необходимости, он может быть изменен. В приведенном примере используются два предустановленных стиля: основной - main и темный - dark. Более подробно о формате стилей можно прочитать в [MapLibre Style Specification](https://maplibre.org/maplibre-style-spec/).

## Основы работы со стилями

### Создание стиля

Для создания стиля используется один из доступных инициализаторов типа **Style**, например:

```kotlin
val json = """
    {
      "version": 8,
      "name": "main_style",
      "sources": {}, // наполняем источниками данных
      "layers": []   // и слоями
    }
    """.trimIndent()
 
val style =  Style.createFromJson(json)
```

и другие - `createEmpty`, `createEmptyWithName`, `createWithPredefinedStyle`, `createFromJson`, `createFromUrl`.

Некоторые из этих методов являются suspend, их следует вызывать из IO контекста:

```kotlin
val scope = CoroutineScope(Dispatchers.Default + SupervisorJob())
scope.launch {
    withContext(Dispatchers.IO) {
        loadStyle(type = type)
    }
}
```

После этого необходимо переключить экземпляр MapView на новый стиль:

```kotlin
mapView.setStyle(style)
```

### Предустановленные стили

Предустановленные стили - это стили, которые предоставляет MapsNativeSDK для использования. Доступны следующие предустановленные стили:

- **Simple (com.vk.maps.style.PredefinedStyle.Simple)** - упрощенный стиль без акцентов.
- **Main (com.vk.maps.style.PredefinedStyle.Main)** - основной стиль с акцентами на POI и дорогах.
- **SimpleDark (com.vk.maps.style.PredefinedStyle.SimpleDark)** - упрощенный стиль без акцентов с инвертированными цветами для комфортного использования в темноте.
- **Dark (com.vk.maps.style.PredefinedStyle.Dark)** - темный стиль с акцентами на POI и дорогах.
- **NavigationMain (com.vk.maps.style.PredefinedStyle.NavigationMain)** - разрабатывался как стиль для режима ведения в приложении. Акцент — дороги и автомобильная инфраструктура.
- **NavigationDark (com.vk.maps.style.PredefinedStyle.NavigationDark)** - стиль, аналогичный **NavigationMain**, но приспособленный для использования в темноте.
- **GrayLight (com.vk.maps.style.PredefinedStyle.GrayLight)** - еще один универсальный стиль, упрощенный вариант **Simple**

Предустановленные стили не входят в комплект поставки MapsNativeSDK и загружаются по сети.

Внешний вид карты в зависимости от предустановленных стилей:

| Основной светный (Simple) | Основной темный (Dark) |
| --- | --- |
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/58532bc4-a321-4409-a7d7-047478533440"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/df1ee427-e77e-427b-8e25-fa9452098ede"> | 

| Упрощенный светлый (Simple) | Упрощенный темный (SimpleDark) |
| --- | --- |
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/107eb9dd-8c13-4ffd-9efe-366f62c7c33b"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/155e905d-0084-4a59-93d4-ab6f16b8dcb8"> | 

| Навигационный светлый (NavigationMain) | Навигационный темный (NavigationDark) |
| --- | --- |
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/d8def097-20b8-4608-8811-b61e3a11d91a"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/4e67d70e-675f-4b15-9dd2-26b04298ce33"> | 

| Светло-серый (GrayLight) | Пустой (`val style =  Style.createEmpty()`) |
| --- | --- |
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/31ad1992-9ef4-4f5d-94e9-1cdc1772d7eb"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/82e011cf-b7d9-4012-b3c0-903b73db7a6f"> |

### Использование стилей при создании MapView

При создании объекта **MapView** необходимо передать c помощью метода MapsSdk.setup конфигурацию типа **MapViewConfig**, в которой указывается, какой стиль будет использоваться для карты.

### Получение текущего стиля карты

Для получения текущего стиля карты существует метод getStyle. В том случае, если стиль еще не был загружен и применен, данный метод возвращает null:

```kotlin
// текущий стиль карты
val currentStyle = mapView.getStyle()
```

**ВАЖНО**: Style как и многие другие сущности из SDK являются AutoCloseable, поэтому настоятельно рекомендуется работать с ними через `use {...}` для автоматической очистки ресурсов. Например:

```kotlin
mapView.getStyle()?.use { style ->
    style.addImage(
        key = iconId,
        pixelRatio = Resources.getSystem().displayMetrics.density,
        bitmap = bitmap
    )
    mapView.setStyle(style)
}
```

# 13. Управление стилями

SDK предоставляет следующие API для управления стилями:

## 1. Создание и добавление источников

Работа с источником начинается с создания экземпляра класса **DataSource** c помощью одного из двух конструкторов:

```kotlin
constructor(id: String, type: Type, dataSourceJson: String, receiveTapEvents: Boolean) {
    dataSourceBridge = DataSourceBridge(id, type.value, dataSourceJson, receiveTapEvents)
}
```

Где:

- **id: String** - уникальный идентификатор маркера
- **type: DataSource.Type** - тип источника данных
- **dataSourceJson: String** - GeoJSON в виде строки
- **receiveTapEvents: Boolean** - флаг необходимости обработки тапов по геометрии переданного GeoJSON

```kotlin
constructor(id: String, encodedString: String, receiveTapEvents: Boolean) {
    dataSourceBridge = DataSourceBridge(id, encodedString, receiveTapEvents)
}
```

Где:

- **id: String** - уникальный идентификатор маркера
- **encodedString: String** - Строка в формате закодированной ломаной линии [Google](https://developers.google.com/maps/documentation/utilities/polylinealgorithm?hl=ru)
- **receiveTapEvents: Boolean** - флаг необходимости обработки тапов по геометрии переданного GeoJSON

**DataSource.Type** представляет собой:

```kotlin
/**
 * DataSource type
 */
enum class Type(val value: Int) {
    Vector(0), GeoJSON(2)
}
```

Для добавления источника в стиль воспользуемся следующим методом:

```kotlin
/**
 * Add datasource to style
 * @param dataSource datasource to be added
 * */
fun addDataSource(dataSource: DataSource)
```

Добавим источник данных в стиль:

```kotlin
val dataSourceId = "your data source id here"
 
DataSource(
    id = dataSourceId,
    type = DataSource.Type.Vector,
    dataSourceJson = someDataSourceVector,
    receiveTapEvents = false
).use { dataSource ->
    Style.createEmpty().use { style ->
        style.addDataSource(dataSource)
    }
}
```

Сам по себе пустой источник данных, как на примере выше, не имеет особого смысла. Начиная с пункта 7 данной статьи будут разобраны способы добавления слоев в источники данных.

## 2. Удаление источников

Для удаления источника можно использовать один из следующих методов стиля.

Удаление по источнику:

```kotlin
/**
 * Remove datasource from style
 * @param dataSource datasource to be removed
 * */
fun removeDataSource(dataSource: DataSource)
```

Удаление по id источника:

```kotlin
/**
 * Remove datasource from style by id
 * @param dataSourceId of datasource to be removed
 * */
fun removeDataSource(dataSourceId: String)
```

Например, получим текущий стиль карты и удалим оттуда источник по его id:

```kotlin
val dataSourceId = "your data source id here"
 
mapView.getStyle()?.use { style ->
    style.removeDataSource(dataSourceId)
    mapView.setStyle(style)
}
```

## 3. Обновление источников

Мы можем обновить источник, например, следующим способом:

```kotlin
val dataSourceId = "your data source id here"
 
mapView.getStyle()?.use { style ->
    val dataSourceId = "your data source id here"
    style.getDataSourceById(dataSourceId)?.let { dataSource ->
        dataSource.setGeoJSON(geoJson)
        dataSource.setEncodedPolyline(polyline)
        mapView.setStyle(style)
    }
}
```

## 4. Получение списка всех источников

Для получения списка всех источников в стиле есть поле **dataSources**:

```kotlin
/**
 * Sources of style
 * */
val dataSources: List<DataSource>
```

При обращении к нему будут запрошены и получены все источники данных.

## 5. Поиск источника по идентификатору

Для поиска источика по идентификатору воспользуйтесь следующим методом:

```kotlin
/**
 * Datasource with given ID
 * @param id ID of desired source
 * */
fun getDataSourceById(id: String): DataSource?
```

## 6. Получение источника по индексу

Для поиска источика по индексу воспользуйтесь следующим методом:

```kotlin
/**
 * Datasource with given index in sources array
 * @param index index of desired source
 * */
fun getDataSourceByIndex(index: Int): DataSource?
```

## 7. Добавление слоев

Для добавления слоя воспользуйтесь следующим методом:

```kotlin
/**
 * Add layer to style
 * @param layer layer to be added
 * */
fun addLayer(layer: Layer)
```

## 8. Удаление слоев

Удалить слой можно напрямую либо по его id:

```kotlin
/**
 * Remove layer from style
 * @param layer layer to be removed
 * */
fun removeLayer(layer: Layer)
 
/**
 * Remove layer from style by id
 * @param layerId of layer to be removed
 * */
fun removeLayerById(layerId: String)
```

## 9. Скрытие слоев

Для управления видимостью слоя воспользуйтесь свойством **isVisible** класса **Layer**:

```kotlin
/**
 * Get Layer visibility
 */
var isVisible: Boolean
```

## 10. Получение списка всех слоев

Для получения списка всех слоев стиля воспользуйтесь свойством **layers** у стиля:

```kotlin
/**
 * Layers of style
 * */
val layers: List<Layer>
```

## 11. Поиск слоя по идентификатору

Для поиска слоя по идентификатору воспользуйтесь следующим методом:

```kotlin
/**
 * Layer with given ID
 * @param id ID of desired layer
 * */
fun getLayerById(id: String): Layer?
```

## 12. Получение слоя по индексу

Для получения слоя по индексу воспользуйтесь следующим методом:

```kotlin
/**
 * Layer with given index in layers array
 * @param index index of desired layer
 * */
fun getLayerByIndex(index: Int): Layer?
```

## 13. Вставка слоя перед другим слоем по индексу

Для вставки слоя перед другим слоем по индексу воспользуйтесь следующим методом:

```kotlin
/**
 * Add layer to style by given position
 * @param layer layer to be added
 * @param index position to add layer
 * */
fun insertLayer(layer: Layer, index: Int)
```

## 14. Вставка слоя перед другим слоем по идентификатору

Для вставки слоя перед другим слоем по идентификатору воспользуйтесь следующим методом:

```kotlin
/**
 * Add layer to style before given layer
 * @param layer layer to be added
 * @param layerId id of the layer before which to add layer
 * */
fun insertLayerBefore(layer: Layer, layerId: String)
```

## 15. Добавление атласа картинок

Для добавления атласа картинок воспользуйтесь следующим методом:

```kotlin
fun setSprite(png: ByteArray, metadata: String, key: String)
```

Где:

- **png: ByteArray** - байтовый массив картинки атласа
- **metadata: String** - описание атласа в JSON формате с данными
- **key: String** - идентификатор атласа

Пример части metadata:

```json
{
 ...,
 "moscow": {
    "height": 32,
    "pixelRatio": 2,
    "width": 64,
    "x": 1338,
    "y": 1130
  },
 ...
}
```

## 16. Удаление атласа картинок

Для удаления атласа картинок воспользуйтесь следующим методом:

```kotlin
fun removeSprite(key: String)
```

## 17. Добавление одиночных картинок

Чтобы добавить картинку в стиль, нужно сначала подготовить bitmap этой картинки, например, так:

```kotlin
val bitmap = context.resources.assets.open("yourImage.png").use {
    BitmapFactory.decodeStream(it)
}
```

Далее добавим картинку в стиль:

```kotlin
val imageId = "yourImageId"
 
mapView.getStyle()?.use { style ->
    style.addImage(
        key = imageId,
        pixelRatio = Resources.getSystem().displayMetrics.density,
        bitmap = bitmap
    )
    mapView.setStyle(style)
}
```

## 18. Удаление одиночных картинок

Удалить картинку из стиля можно так:

```kotlin
mapView.getStyle()?.use { style ->
    style.removeImage(imageId)
    mapView.setStyle(style)
}
```