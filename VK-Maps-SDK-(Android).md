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