# 1. Получение доступа

Для отображения данных, предоставляемых сервисом Карт, вам потребуется **API_KEY**.

Ключ можно запросить через форму предоставления доступа, расположенную по адресу: https://maps.vk.com/ru/welcome/

# 2. Подключение SDK к проекту

После получения ключа доступа (**API_KEY**) вам необходимо подключить SDK к проекту.

Поддерживаемая версия Dart: 3.1.3 , <4.0.0

Минимальная версия Flutter: 3.1.3

Примечание: SDK предназначен для мобильных платформ (Android, iOS).

Плагин [flutter_vk_maps](https://pub.dev/packages/flutter_vk_maps) доступен на pub.dev

Поэтому, для его подключения выполните команду 

```bash
flutter pub add flutter_vk_maps
```

Это добавит строку в файл **pubspec.yaml** вашего пакета (и неявно запустит `flutter pub get`):

```yaml
dependencies:
  flutter_vk_maps: ^0.3.4666
```

Также рекомендуется выполнить команду

```bash
flutter doctor
```

И по результатам её выполнения удостовериться в наличии необходимых вспомогательных компонентов.

Кроме того, следует внести изменения в **ios/Podfile**:

```ruby
platform :ios, '15.0'
...
target 'Runner' do
#  use_frameworks!
  use_modular_headers!
 
 
  # Добавьте строку
  pod 'VKMapsSDK'
 
  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
  target 'RunnerTests' do
    inherit! :search_paths
  end
end
...
```

А так же в **android/app/build.gradle**, чтобы избежать предупреждения от Gradle:

```groovy
android {
  ndkVersion "25.2.9519653"
  ...
}
```

# 3. Подготовка к использованию SDK

Прежде чем карта может быть отображена, необходимо произвести несколько действий.

**Обязательно**.

Необходимо сконфигурировать SDK.

Это нужно сделать один раз при запуске приложения, или перед непосредственным использованием карты.

Для этого импортируйте в нужном файле MapsSDK

```dart
import 'package:flutter_vk_maps/flutter_vk_maps.dart';
```

и сделайте вызов

```dart
FlutterVKMaps.init(
    configuration: Configuration(
        apiKey: 'YOUR_API_KEY',
    ),
 );
```

указав **API_KEY**, полученный согласно [инструкции](#1-получение-доступа).

**ВАЖНО**: повторный вызов метода **setup** не приведет к переконфигурированию SDK!

Указанный выше пример является минимально необходимым, но не исчерпывающим все возможные настройки.
Для получения подробных сведений изучите следующий раздел.

# 4. Расширенные настройки конфигурации SDK

Рассмотрим подробно все параметры, которые возможно указать при начальном конфигурировании SDK

```dart
Configuration(
    String apiKey,
    String? baseURL,
    LatLon? center,
    double? zoom,
    MapPredefinedStyle? predefinedStyle,
    String? diskCachePath,
    int? maxCacheSizeBytes,
    int? fileTimeoutSec,
    CameraMode? cameraMode,
    FeaturesSelectionMode? selectFeatures,
    String? locale,
  );
```

- **apiKey (String)**: процесс получения ключа описан в [инструкции](#1-получение-доступа)
- **baseURL (String)**: SDK может работать в закрытом контуре, в котором будет расположен собственный тайловый сервер.
- **center (LatLon)**: географические координаты текущего центра карты, если карта отображается на весь экран - совпадает с центром экрана.

```dart
class LatLon {
  late double latitude;
  late double longitude;
}
```

- **zoom (double)**: уровень зума (по умолчанию находится в диапазоне от 0.0 до 20.0).
- **predefinedStyle (MapPredefinedStyle)**: стиль отображения карты.
- **diskCachePath (String)**: файл дискового кеша, если не задан - кеш не будет использован. Поддерживается предварительно наполненный кеш.
- **maxCacheSizeBytes (int)**: предельный размер кеша на диске в байтах, по умолчанию выключен
- **fileTimeoutSec (int)**: время жизни файлов кеша в секундах, по умолчанию - бесконечно
- **cameraMode (CameraMode)**: вид камеры
- **selectFeatures (FeaturesSelectionMode)**: настраивает возможности взаимодействия с POI
- **locale (String)**: локаль

# 5. Добавление карты на экран

Чтобы добавить карту на экран, достаточно передать экземпляр FlutterVkMapsView в качестве child, например так:

```dart
Expanded(
    child: FlutterVkMapsView()
),
```

Однако, для удобства использования прочих возможностей SDK, целесообразно создать собственный класс, в котором будет происходить реализация логики.

Для наглядности, рассмотрим пример на основе пустого Flutter проекта.
Изменим main.dart следующим образом:

```dart
import 'dart:async';
import 'package:flutter/material.dart';
import 'package:flutter_vk_maps/flutter_vk_maps.dart';
 
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await initMap();
  runApp(MyApp());
}
 
Future<void> initMap() async => FlutterVKMaps.init(
        configuration: Configuration(
      apiKey:
          'API_KEY',
      zoom: 14.0,
      center: LatLon(
        latitude: 55.75372,
        longitude: 37.61987,
      ),
      predefinedStyle: MapPredefinedStyle.simple,
    ));
 
class MyApp extends StatefulWidget {
  MyApp({super.key});
 
  @override
  State<MyApp> createState() => _MyAppState();
}
 
class _MyAppState extends State<MyApp> {
  final _map = MapView();
  late StreamSubscription<MapEvent> _eventsSubscription;
 
  @override
  void initState() {
    super.initState();
    _eventsSubscription = _map.events.listen(_onEvent);
  }
 
  @override
  void dispose() {
    super.dispose();
    _eventsSubscription.cancel();
  }
 
  void _onEvent(MapEvent event) {
    switch (event.type) {
      default:
        debugPrint(
          "didReceiveEvent ${event.type}, "
          "reason ${event.cameraMovingReason?.type}",
        );
    }
  }
 
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Center(
            child: Column(
          children: [
            Expanded(child: _map.buildView(context)),
          ],
        )),
      ),
    );
  }
}
 
class MapView {
  MapView();
  Stream<MapEvent> get events => FlutterVKMaps.listener.events;
  Widget buildView(BuildContext context) => FlutterVkMapsView();
}
```

В данном примере мы указали дополнительные настройки конфигурации карты: координаты начального центра, её зум и стиль. Они будут рассмотрены в других разделах.

К базовой конфигурации была добавлена подписка на стрим событий карты MapEvent и их обработчик;
Имеющиеся стримы событий, а также события будут рассмотрены далее.
