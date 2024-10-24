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


# 6. Стримы событий

FlutterVKMaps содержит следующие стримы:

```dart
Stream<MapEvent> get events => _eventsStreamController.stream;
Stream<MapError> get errors => _errorsStreamController.stream;
Stream<MapMode> get mode => _mapModeStreamController.stream;
```

Рассмотрим каждый из них.

## 1. `Stream<MapEvent> get events => FlutterVKMaps.listener.events;`

Предназначен для обратной связи с ядром SDK при работе с картой, а именно получения событий.

Рассмотрим возможное событие:

```dart
class MapEvent {
  MapEvent({
    required this.type,
    this.cameraPosition,
    this.cameraMovingReason,
    this.cameraMovingPhase,
    this.markerId,
    this.coordinates,
    this.refId,
    this.geoJsonSourceId,
    this.featureId,
    this.isLongTap,
  });
 
  MapEventType type;
  CameraPosition? cameraPosition;
  CameraMovingReason? cameraMovingReason;
  CameraMovingPhase? cameraMovingPhase;
  int? markerId;
  EventCoordinates? coordinates;
  String? refId;
  String? geoJsonSourceId;
  int? featureId;
  bool? isLongTap;
}
```

Обязательным полем является type, в зависимости от значения которого и следует конструировать собственную логику.

### Тип события может быть следующим:

```dart
enum MapEventType {
   cameraDidMove,
   markerDidSelect,
   tap,
   longTap,
   mapDidShow,
   styleDidSet,
   styleDidUpdate,
   mapFeatureDidSelect,
   geoJsonFeatureDidSelect,
   unknown,
}
```

- **cameraDidMove** - событие о перерисовке кадра. В виду значительного количества подробностей данного события его описание вынесено в отдельный [раздел](https://confluence.vk.team/pages/viewpage.action?pageId=1276060230)

- **markerDidSelect** - событие нажатия пользователем на маркер, добавленный через метод FlutterVKMaps.addMarker(Marker marker);

- **tap** - событие одиночного нажатия пользователем на карту, если при этом пользователь не попал в маркер, точку интереса или добавленный вами источник

- **longTap** - событие длительного нажатия пользователем на карту, если при этом пользователь не попал в маркер, точку интереса или добавленный вами источник

- **mapDidShow** - ядро SDK отравляет данное событие при первой отрисовке данных на карте. На данное событие можно ориентироваться например при нестабильной сети, чтобы показать пользователю полностью готовую карту, убрав размещенный поверх нее плейсхолдер.

- **styleDidSet** - ядро SDK отправляет данное событие когда вы устанавливаете новый (с логической точки зрения) стиль посредством метода `FlutterVKMaps.setStyle(String id);`

- **styleDidUpdate** - ядро SDK отправляет данное событие когда вы изменяете текущий стиль карты, полученный из свойства `FlutterVKMaps.getCurrentStyleId()`, и применяете его изменения через `FlutterVKMaps.setStyle(String id)`, пример:

```dart
MapStyle get mapStyle => FlutterVKMaps.mapStyle;
Future<void> addImageToStyle({
    required String iconId,
    required Uint8List imageData,
    required double scale,
  }) async {
    final style = mapStyle;
    final newStyleId = await FlutterVKMaps.getCurrentStyleId();
 
    try {
      await style.addImage(
        styleId: newStyleId,
        iconId: iconId,
        imageData: imageData,
        scale: scale,
      );
      await setStyle(newStyleId);
    } catch (error) {
      assert(false, "Failed to add image to style: $error");
    }
  }
```

- **mapFeatureDidSelect** - событие нажатия пользователем на точку интереса (POI), информация о которой содержится в тайлах.

- **geoJsonFeatureDidSelect** - событие нажатия пользователем на добавленный вами источник данных в формате GeoJSON (линия, полилиния, полигон, мультиполигон), если при создании источника (`MapDataSource`, создаётся путём использования `FlutterVKMaps.mapStyle.addSource(...)`) вы установили параметр receiveTapEvents в true.

- **unknown** - неизвестное событие.

### Рассмотрим остальные поля из событий;

- **cameraPosition**, **cameraMovingReason** и **cameraMovingPhase** описаны в следующем разделе.

- **int? markerId** - уникальный идентификатор маркера, который вы назначаете самостоятельно.
- **EventCoordinates? coordinates** - координаты касания экрана пользователем:

```dart
class EventCoordinates {
  late LatLon geoCoordinates;
  late ViewPoint uiCoordinates;
}
```

**LatLon** и **ViewPoint**, в свою очередь, представляют из себя:

```dart
class LatLon {
  late double latitude;
  late double longitude;
}
 
class ViewPoint {
  late double x;
  late double y;
}
```

- **String? refId **- уникальный идентификатор данной точки интереса, с помощью которого можно получить дополнительную информацию через запрос к публичному  web api по адресу: [https://maps.vk.com/api/search?q=refId](https://maps.vk.com/api/search?q=refId.). Подробная информация доступна [отдельном разделе](https://confluence.vk.team/pages/viewpage.action?pageId=563178093).

- **String? geoJsonSourceId** - уникальный идентификатор источника (MapDataSource), который вы назначаете самостоятельно.

- **int? featureId** - уникальный идентификатор составной части (FeatureCollection) источника, согласно спецификации [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946#section-3.2)

- **bool? isLongTap** - флаг длительного нажатия на точку интереса (POI) или источник (MapDataSource)

## 2. `Stream<MapMode> get mode => FlutterVKMaps.listener.mode;`

Предназначен для оповещения о том, на какой режим (MapMode) переключилась карта в результате действий пользователя или вашей логики.

### Рассмотрим сами режимы следования:

```dart
enum MapMode {
  free,
  followLocation,
  followBearingAndLocation,
  unknown,
}
```

- **free** — карта не следует ни за позицией пользователя, ни за направлением по сторонам света.
- **followLocation** — карта следует за позицией пользователя, размещая указатель текущей позиции по центру экрана, если иное не задано параметрами смещения, но не следует за направлением пользователя по сторонам света.
- **followBearingAndLocation** — карта следует за позицией и направлением пользователя по сторонам света, автоматически смещаясь на нужное расстояние в зависимости от уровня зума, и поворачиваясь на нужный угол. Режим удобен для реализации навигационных сценариев.
- **unknown** - неизвестный режим.

Как следствие, конкретно ваш пользовательский сценарий может не подразумевать наличие какого-то из режимов, например вам всегда нужен режим Free.

Тогда вы можете установить его, используя метод

```dart
FlutterVKMaps.setNextModes(Map<MapMode, MapMode> modes)
```

## 3. `Stream<MapError> get errors => FlutterVKMaps.listener.errors;`

Предназначен для получения сообщений об ошибках при работе SDK.

В качестве типа ошибки используется тип MapError с текстовым описанием.

```dart
class MapError {
  late String message;
}
```

Возможные варианты ошибок включают в себя:

```
invalidArgument
invalidState
invalidStyle
invalidSource
invalidLayer
cancelled
```

где, в свою очередь:

- **invalidArgument** — используется для сообщений о недопустимых параметрах при вызове методов SDK, например при вызове `FlutterVKMaps.setZoomRange({double? minZoom, double? maxZoom})`, когда minZoom > maxZoom, т.к. логическая ошибка.

- **invalidState** — используется для сообщений о внутренних сбоях SDK, когда ядро SDK находится в неопределенном состоянии.

- **invalidStyle** — используется для сообщений об ошибках десериализации и валидации переданного стиля.

- **invalidSource** — используется для сообщений об ошибках десериализации и валидации переданного источника данных (GeoJSON или encoded polyline).

- **invalidLayer** — используется для сообщений об ошибках десериализации и валидации переданных правил отрисовки источников данных. Например, не указан id источника (Source).

- **cancelled** — не является ошибкой как таковой, однако в некоторых пользовательских сценариях бывает полезно узнать о том, что пользователь отменил какое-либо действие с картой. Например перешел на экран с картой и тут же ее закрыл.

# 7. Событие `cameraDidMove`

В случае, когда `MapEventType == cameraDidMove`, общий вид события MapEvent может иметь следующий вид:

```dart
MapEvent(MapEventType cameraDidMove,
         CameraPosition? cameraPosition,
         CameraMovingReason? cameraMovingReason,
         CameraMovingPhase? cameraMovingPhase;
        )
```

Рассмотрим переданные данные.

## cameraPosition — текущее состояние камеры

```dart
class CameraPosition {
  late double zoom;
  late double bearing;
  late double pitch;
  late LatLon center;
  late MapBounds bounds;
}
```

Где:

- **double zoom** — текущий уровень зума (по умолчанию находится в диапазоне от 0.0 до 20.0).
- **double bearing** — текущий угол поворота карты относительно направления на север, в градусах.
- **double pitch** — текущий угол наклона карты (2.5D проекция), по умолчанию находится в диапазоне от 0.0 до 60.0 градусов.
- **LatLon center** — географические координаты текущего центра карты, если карта отображается на весь экран - совпадает с центром экрана.
- **MapBounds bounds** — географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если bearing равен нулю)

```dart
class LatLon {
  late double latitude;
  late double longitude;
}
 
// |------------------[northEast]
// |                            |
// |                            |
// [southWest]------------------|
 
class MapBounds {
  late LatLon southwest;
  late LatLon northeast;
}
```

## cameraMovingReason — причина по которой произошло изменение состояния камеры (перерисовка кадра)

```dart
class CameraMovingReason {
  late CameraMovingReasonType type;
  Control? control;
  Object? customReason;
}
```

Где:

- **CameraMovingReasonType type** — тип причины,

```dart
enum CameraMovingReasonType {
  gesture,
  inertia,
  followMode,
  control,
  code,
  custom,
  unknown,
}
```

Где:

 - **gesture** — пользователь взаимодействовал с картой жестами.
 - **inertia** — пользователь прекратил взаимодействовать с картой напрямую, но его последний жест запустил механизм движения камеры по инерции.
 - **followMode** — карта перешла или находится в режиме следования за позицией пользователя.

 - **control** — пользователь взаимодействовал с каким-то из штатных контролов карты, с указанием с каким именно (передаётся в объекте CameraMovingReason, в поле control)

```dart
enum Control {
  zoomButtons,
  currentLocation,
  zoomArea,
  compass,
  unknown,
```

  - **zoomButtons** — штатные кнопки +\- управления зумом.
  - **currentLocation** — штатная кнопка перемещения камеры к текущему местоположению пользователя.
  - **zoomArea** — штатная невидимая полоска управления зумом.
  - **compass** — штатный компас, нажатие на его разворачивает карту в положение север сверху.
  - **unknown** — неизвестно.

--- 

 - **code** — изменение состояния карты произошло без непосредственного участия пользователя, например вы вызвали метод `FlutterVKMaps.flyTo(...)`
 - **custom** — описанные выше причины не всегда позволяют разграничить все возможные пользовательские сценарии, вы можете указать свою собственную причину, будь то какой-то примитив, типа строки или числа, или же состояние какого-нибудь конечного автомата в вашей логике. Этот примитив будет передан в поле `Object? customReason`.

## cameraMovingPhase — этапы изменения состояния камеры

```dart
enum CameraMovingPhase {
  began,
  changed,
  ended,
  cancelled,
  finished,
  unknown,
}
```

**ВАЖНО**: если вы перемещаете камеру кодом, без указания параметров анимации, или задаете нулевую длительность анимации, то ядро SDK отправит только одно событие **cameraDidMove**, в котором cameraMovingPhase всегда будет в состоянии **ended**.

Этапы изменения состояния камеры следующие:

- **began** — ядро SDK приняло команду на анимированное изменение камеры.
- **changed** — анимация находится в процессе выполнения.
- **ended** — закончилась текущая анимация из цепочки (цепочка может быть в том числе только из одной анимации).
- **cancelled** — выполнение анимации было прервано либо пользователем, касанием экрана, либо вашим вызовом любого метода управления камерой в котором анимация была выключена.
- **finished** — цепочка анимаций завершилась.
- **unknown** — неизвестно.

# 8. Настройка UI элементов карты

## 1. Компас

<img width="302" alt="image" src="https://github.com/user-attachments/assets/2c15493a-c95a-4095-8851-3b3938062519">

Управление отображением компаса:

```dart
FlutterVKMaps.setShowsCompass(true); // включить
FlutterVKMaps.setShowsCompass(false); // выключить
```

По умолчанию компас включен.

Нажатие на компас разворачивает карту в положение север сверху.

## 2. Кнопки зума

<img width="302" alt="image" src="https://github.com/user-attachments/assets/28d47d2e-a7c0-4a74-88c1-89260dd3ffaf">

Управление отображением кнопок зума:

```dart
FlutterVKMaps.setShowsZoomButtons(true); // включить
FlutterVKMaps.setShowsZoomButtons(false); // выключить
```

По умолчанию кнопки зума отображаются.

## 3. Кнопка текущей позиции

<img width="302" alt="image" src="https://github.com/user-attachments/assets/49dca4a6-d9fb-412e-bce7-ea962429e0b2">

Управление отображением кнопки текущей позиции:

```dart
FlutterVKMaps.setIsCurrentLocationButtonVisible(true); // включить
FlutterVKMaps.setIsCurrentLocationButtonVisible(false); // выключить
```

По умолчанию кнопка текущей позиции отображаются.

## 4. Полоска зума

<img width="302" alt="image" src="https://github.com/user-attachments/assets/38209deb-a833-4815-b167-9de9f9c6e6f8">

На данной иллюстрации область полоски зума специально выделена красным для понимания, где она и какого размера. В реальности она невидима.

Управление включением полоски зума:

```dart
FlutterVKMaps.setIsZoomScrollAreaEnabled(true); // включить
FlutterVKMaps.setIsZoomScrollAreaEnabled(false); // выключить
```

По умолчанию полоска зума включена.

Действия: слайд вверх  - уменьшение зума, слайд вниз - увеличение зума.

## 5. Логотип

|   |   |
|---|---|
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/ed2e5b4b-3216-4ab6-ac00-d56af9ff901e"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/3de078bd-6e4a-4d7f-b993-c66b080859aa"> |
| <img width="302" alt="image" src="https://github.com/user-attachments/assets/94a280c7-cb73-4fb8-ab3c-8617be3b5bbd"> | <img width="302" alt="image" src="https://github.com/user-attachments/assets/b37433e4-3965-44bb-bbd5-9b08c12a9b3f"> |

Для логотипа доступны несколько настроек: **alignment**, **insets** и **safeArea** (iOS);

```dart
class MapLogoConfiguration {
  MapLogoConfiguration({
    this.alignment,
    this.insets,
    this.ignoreSafeArea,
  });
 
  MapLogoAlignment? alignment;
  EdgeInsets? insets;
  bool? ignoreSafeArea;
}
```

Передавать эти настройки следует при инициализации карты:

```dart
FlutterVKMaps.init(
  configuration: Configuration(
  <...>
  mapLogoConfiguration: MapLogoConfiguration(
    alignment: MapLogoAlignment.topRight,
    insets: EdgeInsets(top: 25, left: 45, bottom: 90, right: 10),
    ignoreSafeArea: true;
  )
  <...>)
);
```

- **alignment** может принимать следующие значения:

```dart
MapLogoAlignment.bottomRight // правый нижний угол, по умолчанию
MapLogoAlignment.bottomLeft // левый нижний угол
MapLogoAlignment.topLeft // верхний левый угол
MapLogoAlignment.topRight // верхний правый угол
```

- **insets** представляет собой следующий класс:

```dart
class EdgeInsets {
  EdgeInsets({
    required this.top,
    required this.left,
    required this.bottom,
    required this.right,
  });
 
  double top;
  double left;
  double bottom;
  double right;
}
```

На платформе iOS это работает подобно нативым отступам.

На платформе Android преобразуется в padding, путём получения среднего значения по осям x/y. (e.g. (top+bottom) / 2)

На iOS логотип может игнорировать safeArea (по умолчанию учитывает)

```dart
ignoreSafeArea = true // игнорировать
ignoreSafeArea = false // учитывать, по умолчанию
```

**ВАЖНО**: при использовании карты вы не должны перекрывать логотип собственными UI элементами, когда карта занимает больше 70% экрана. 


# 9. Управление камерой

## Положение камеры

Для изменения положения используйте метод **flyTo**:

```dart
void flyTo({
  required CameraCoordinates coordinates,
  CameraOptions? camera,
  AnimationOptions? animation,
  CameraMovingReason? cameraMovingReason,
  bool? resetFollowingMode,
});
```

Где:


### `CameraCoordinates`

```dart
  late CameraCoordinatesType type;
  late LatLon coordinates;
}

enum CameraCoordinatesType {
  center,
  anchor,
}
```

Позволяет задать полёт к точке или относительно точки

### `CameraOptions`

```dart
class CameraOptions {
  double? bearingDegrees;
  double? zoom;
  double? pitch;
  EdgeInsets? padding;
}
```

Где:

- **bearingDegrees** — угол поворота камеры относительно направления на север (значение 0) в градусах
- **zoom** — уровень зума (по умолчанию диапазон 0.0 ... 20.0)
- **pitch** — угол наклона камеры в проекции 2.5D  в градусах (по умолчанию диапазон 0.0 ... 60.0)
- **padding** — отступы по сторонам экрана для смещения центра камеры

### `AnimationOptions`

```dart
class AnimationOptions {
  late EasingType easing;
  double? duration;
  DurationType? durationType;
  double? curve;
}
enum EasingType {
  easeIn,
  easeInOut,
  easeOut,
  flyTo,
  linear,
}
enum DurationType {
  linear,
  max,
}
```

Где:

- easing (EasingType) — варианты анимации:
    - easeIn — плавное начало, резкое окончание анимации
    - easeInOut — плавное начало, резкий переход к окончанию, плавное окончание анимации
    - easeOut — плавное окончание, резкое начало анимации

- flyTo — анимация "колокола", можно передать в AnimationOptions опциональный параметр curve (подробный разбор доступен в научной [статье](https://www.win.tue.nl/~vanwijk/zoompan.pdf))
    - linear — линейная анимация
    - durationType — варианты длительности анимации:
    - linear — строго заданная длительность анимации в секундах
    - max — строго заданная длительность анимации в секундах

Для применения данных вариантов анимации, следует также передать в AnimationOptions опциональный параметр duration.

Пояснение: визуальная скорость анимации будет сильно разниться при использовании разных вариантов параметра durationType, но с одинаковым значением duration.

Например, если задать линейную длительность 2 секунды, при пролетах камеры расстояния эквивалентного 1 км и 1000 км, именно для сохранения визуальной скорости перемещения камеры и требуется передать параметр duration, являющийся в данном случае "ограничением по времени сверху". Ядро SDK самостоятельно рассчитает длительность, но для особо длинных перелетов (например, Москва - Владивосток) вы можете ограничить по верхней границы, например, 5 секунд.

Таким образом получится, что в 99% случаев скорость перемещения камеры будет одинаковой, и только для особо далёких перелетов будет быстрее, чем обычно.

### **CameraMovingReason**

```dart
class CameraMovingReason {
  late CameraMovingReasonType type;
  Control? control;
  Object? customReason;
}
enum CameraMovingReasonType {
  gesture,
  inertia,
  followMode,
  control,
  code,
  custom,
  unknown,
}
enum Control {
  zoomButtons,
  currentLocation,
  zoomArea,
  compass,
  unknown,
} 
```

Объект, аналогичный описанному в [7 разделе](#7-событие-cameradidmove).

Передавать его требуется только в случае, когда вам необходимо указать **customReason**.

Если вы попробуете вручную передать один из предопределённых CameraMovingReasonType:

- В **FlutterVKMaps.listener.events** попадёт событие с типом custom
- Если же не указывать CameraMovingReason вообще, то стандартная реализация передаст в **FlutterVKMaps.listener.events** событие с типом code. Такое же поведение реализовано для прочих возможностей управления камерой: дефолтное значение **CameraMovingReasonType == code**.

**resetFollowingMode** – должна ли карта перейти в режим free при обработке данного вызова flyTo

## Также доступны методы и свойства запроса и установки текущих значений по повороту, наклону и зуму.

### Получение текущего угла поворота камеры

```dart
Future<double> FlutterVKMaps.getBearing();
```
Возвращает текущий угол поворота в градусах

### Установка угла поворота камеры

```dart
Future<void> FlutterVKMaps.setBearing(
  double degrees,
  {double animationDuration = 0.1,
 });
```

Где: 

- **degrees** — значение угла в градусах
- **animationDuration** — длительность анимации в секундах, значение 0 – без анимации

### Получение угла наклона камеры в проекции 2.5D

```dart
Future<double> FlutterVKMaps.getPitch();
```

Возвращает текущий угол наклона камеры в градусах

### Установка угла наклона камеры в проекции 2.5D

```dart
Future<void> FlutterVKMaps.setPitch(
  double degrees,
  {double animationDuration = 0.1,
 });
```

Где: 

- **degrees** — значение угла в градусах
- **animationDuration** — длительность анимации в секундах, значение 0 – без анимации

### Получение текущего уровня зума

```dart
Future<double> FlutterVKMaps.getZoom();
```

Возвращает текущий уровень зума, по умолчанию находится в диапазоне **0.0 ... 20.0**

### Установка собственного диапазона значений зума

```dart
Future<void> FlutterVKMaps.setZoomRange({double? minZoom, double? maxZoom});
```

Где: 

- **minZoom** — значение нижней границы
- **maxZoom** — значение верхней границы

**Важно**: значение нижней границы должно быть меньше или равно значению верхней границы

### Установка уровня зума

```dart
Future<void> FlutterVKMaps.setZoom(
  double zoom, {
  ViewPoint? anchor,
  double animationDuration = 0.1,
});
```

Где: 

- **zoom** — новое значение зума. Если передаваемое значение находится вне диапазона (по умолчанию – 0.0 ... 20.0 ), в **FlutterVKMaps.listener.errors** будет передана ошибка
- **anchor** — якорь, точка экрана, которая после изменения зума окажется в центре карты
- **animationDuration** — длительность анимации в секундах, значение 0 - без анимации

### Увеличение зума

```dart
Future<void> FlutterVKMaps.zoomIn({
  double step,
  double animationDuration = 0.1,
});
```

Где:
 
- **step** — шаг значения увеличения
- **animationDuration** — длительность анимации в секундах, значение 0 - без анимации

### Уменьшение зума

```dart
Future<void> FlutterVKMaps.zoomOut(
  double step, {
  double animationDuration = 0.1,
});
```

Где: 

- **step** — шаг значения уменьшения
- **animationDuration** — длительность анимации в секундах, значение 0 - без анимации

### Вписать заданный прямоугольник по географическим координатам в экран

```dart
Future<void> FlutterVKMaps.fitBounds(
  MapBounds bounds, {
  EdgeInsets? padding,
  double animationDuration = 0.1,
});
```

Где: 

- bounds — географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если bearing равен нулю)
- padding — отступы по сторонам экрана для смещения центра камеры
- animationDuration — длительность анимации в секундах, значение 0 - без анимации

### Установить отступы по сторонам экрана

```dart
Future<void> FlutterVKMaps.setPadding(
  EdgeInsets? padding, {
  double animationDuration = 0.1,
});
```

Где: 

- **padding** — отступы по сторонам экрана для смещения центра камеры
- **animationDuration** — длительность анимации в секундах, значение 0 - без анимации

### Получить значение координат юго-западного и северо-восточного углов карты

```dart
Future<MapBounds> FlutterVKMaps.getMapBounds();
```

**MapBounds** — географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если bearing равен нулю).

### Получить географические координаты центра карты

```dart
Future<LatLon> FlutterVKMaps.getCenterCoordinates();
```

**LatLon** — географические координаты центра карты
