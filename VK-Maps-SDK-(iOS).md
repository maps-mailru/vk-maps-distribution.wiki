
***


# 1. Получение доступа
Для отображения данных, предоставляемых сервисом Карт, вам потребуется **API_KEY**.
Ключ можно запросить через форму предоставления доступа, расположенную по адресу: https://maps.vk.com/ru/welcome/

# 2. Подключение SDK к проекту
После получения ключа доступа (**API_KEY**), вам необходимо подключить **SDK** к проекту.\
Поддерживаются такие менеджеры пакетов как **Swift Package Manager** и **CocoaPods**.

При использовании **SwiftPM** добавьте зависимость через меню **File → Add Package Dependencies...**
используя адреса:
```
https://github.com/maps-mailru/vk-maps-distribution.git
```
 для **HTTPS**, или
```
git@github.com:maps-mailru/vk-maps-distribution.git
```
для **SSH**\
Подтвердите подключение зависимости к проекту и укажите основной таргет вашего проекта.

При использовании **CocoaPods** добавьте зависимость в **Podfile**
```
pod 'VKMapsSDK'
```
после чего выполните команду
```bash
pod install --repo-update
```
для установки зависимостей, по окончанию работы которой откройте свой **.xcworkspace** файл для продолжения работы.

**ВАЖНО**: минимальная версия поддерживаемой ОС - iOS 15.0

# 3. Подготовка к использованию SDK
Перед тем, как карта сможет быть отображена, необходимо произвести несколько действий.
1. **Обязательно**.\
Необходимо сконфигурировать SDK.\
Это нужно делать один раз при запуске приложения или перед непосредственным использованием карты.\
Для этого импортируйте в нужном файле **MapsNativeSDK**
```swift
import MapsNativeSDK
```
и сделайте вызов
```swift
MapsSDKConfigurator.setup(apiKey: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
```
указав API_KEY, полученный согласно [[инструкции|https://github.com/maps-mailru/vk-maps-distribution/wiki/VK-Maps-SDK-(iOS)#1-получение-доступа]], где `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` пример того как может выглядеть ваш ключ (**не является реальным ключем доступа**).

**ВАЖНО**: повторный вызов метода setup не приведет к переконфигурированию SDK!

Указанный выше пример является минимально необходимым, но не исчерпывающим все возможные настройки.\
Для получения подробных сведений изучите [[страницу расширенных настроек|https://github.com/maps-mailru/vk-maps-distribution/wiki/VK-Maps-SDK-(iOS)#4-расширенные-настройки-конфигурации-sdk]].
2. **Необязательно**.
Существует возможность получения отладочной информации от ядра SDK.
Для этого импортируйте модули **CoreBridge** и **CoreSwiftBridge**:
```swift
import CoreSwiftBridge
import CoreBridge
```
Создайте class или actor, в котором реализуйте требования протокола CoreNativeLoggerDelegate, вида:
```swift
final class MapsSDKLoggerDelegate: CoreNativeLoggerDelegate {
    static let shared = MapsSDKLoggerDelegate()
    private let opQueue = DispatchQueue(label: "MapsSDKLoggerDelegate", qos: .background)
     
    func loggerDidSendMessage(_ message: String, level: PlatformLoggerLevel) {
        opQueue.async {
            switch level {
            case .trace,
                 .debug,
                 .info,
                 .warning,
                 .error:
                print(message)
            case .critical:
                fatalError(message)
            case .off:
                return
            }
        }
    }
}
```
Выше приведен пример синглтона для простоты понимания.\
И перед вызовом метода конфигурирования SDK `MapsSDKConfigurator.setup(apiKey:)`\
Добавьте вызов установки делегата для системы логирования SDK:
```swift
CoreNativeLogger.default.delegate = MapsSDKLoggerDelegate.shared
```
после чего настройте желаемый уровень сообщений, используя метод `setLevel(level:)`
```swift
CoreNativeLogger.default.setLevel(level: .warning)
```

**ВАЖНО**:
Обратите внимание на использование отдельной очереди в примере реализации протокола `CoreNativeLoggerDelegate`. При указании уровня логирования `.trace` без использования отдельного потока главный поток будет перегружен обращениями к операционной системе на вывод сообщения в консоль!

# 4. Расширенные настройки конфигурации SDK
Рассмотрим подробно все параметры, которые возможно указать при начальном конфигурировании SDK.
```swift
@discardableResult
static func setup (
    baseURL: String = "https://maps.vk.com/",
    apiKey: String,
    diskCachePath: String = "",
    maxCacheSizeBytes: UInt64 = 0,
    cacheFileTTLSec: UInt64 = 0,
    tileReloadIntervals: [UInt64] = [10, 20, 30, 50],
    styleLoadTimeout: UInt64 = 30,
    tileLoadTimeout: UInt64 = 30,
    sourceLoadTimeout: UInt64 = 30,
    geoJsonLoadTimeout: UInt64 = 30,
    dataLoadTimeout: UInt64 = 30
) -> Bool
```
1. _Возвращаемое значение_ (`Bool`): `true` - переданные параметры успешно применены, `false` - попытка повторного вызова, переданные параметры НЕ применены.
2. _baseURL_ (`String`): SDK может работать в закрытом контуре, в котором будет расположен собственный тайловый сервер.
3. _apiKey_ (`String`): процесс получения ключа описан в [инструкции].
4. _diskCachePath_ (`String`): путь для дискового кеша. Если не задан - кеш не будет использован. Поддерживается предварительно наполненный кеш.
5. _maxCacheSizeByte_ (`UInt64`): предельный размер кеша на диске в байтах, по умолчанию выключен.
6. _cacheFileTTLSec_ (`UInt64`): время жизни файлов кеша в секундах, по умолчанию - бесконечно.
7. _tileReloadIntervals_ (`[UInt64]`): количество раз и интервалы между попытками загрузить данные для отрисовки карты (тайлы) при отсутствии сетевого соединения.
8. _styleLoadTimeout_ (`UInt64`): таймаут в секундах для сетевого запроса загрузки стиля карты, используется в `URLRequest.timeoutInterval` при сетевом взаимодействии. По умолчанию: 30 секунд.
9. _tileLoadTimeout_ (`UInt64`): таймаут в секундах для сетевого запроса загрузки данных для отрисовки карты (тайла), используется в `URLRequest.timeoutInterval` при сетевом взаимодействии. По умолчанию: 30 секунд.
10. _sourceLoadTimeout_ (`UInt64`): таймаут в секундах для сетевого запроса загрузки данных, указанных в качестве источника в стиле (раздел стиля sources), используется в `URLRequest.timeoutInterval` при сетевом взаимодействии. По умолчанию: 30 секунд.
11. _geoJsonLoadTimeout_ (`UInt64`): таймаут в секундах для сетевого запроса загрузки данных для отрисовки карты в формате GeoJSON, используется в `URLRequest.timeoutInterval` при сетевом взаимодействии. По умолчанию: 30 секунд.
12. _dataLoadTimeout_ (`UInt64`): таймаут в секундах для сетевого запроса загрузки дополнительных данных (шрифты, иконки и т.п.) для отрисовки карты, используется в `URLRequest.timeoutInterval` при сетевом взаимодействии. По умолчанию: 30 секунд.

# 5. Добавление карты на экран
Основным интерфейсом карты является класс `MapsNativeSDK.MapView`.\
Для создания экземпляра карты вы должны использовать следующий инициализатор:
```swift
@MainActor
init(
    frame: CGRect = .zero,
    configuration: MapConfiguration,
    delegate: (any MapViewDelegate)? = nil
)
```
**ВАЖНО**: совместимость с Swift 6 не гарантируется, но будет добавлена позже.

Рассмотрим простой пример на базе `SwiftUI`:
```swift
import CoreBridge
import CoreSwiftBridge
import MapsNativeSDK
import SwiftUI
 
final class MapsSDKLoggerDelegate: CoreNativeLoggerDelegate {
    static let shared = MapsSDKLoggerDelegate()
    private let opQueue = DispatchQueue(label: "MapsSDKLoggerDelegate", qos: .background)
     
    func loggerDidSendMessage(_ message: String, level: PlatformLoggerLevel) {
        opQueue.async {
            switch level {
            case .trace,
                 .debug,
                 .info,
                 .warning,
                 .error:
                print(message)
            case .critical:
                fatalError(message)
            case .off:
                return
            }
        }
    }
}
 
final class StateModel: ObservableObject {
    @Published private(set) var mapView: MapView?
 
    init() {
        CoreNativeLogger.default.delegate = MapsSDKLoggerDelegate.shared
        CoreNativeLogger.default.setLevel(level: .warning)
        MapsSDKConfigurator.setup(apiKey: #place_your_apikey_here#)
    }
     
    func onAppear() {
        let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, predefinedStyle: .main)
        mapView = MapView(configuration: config)
    }
}
 
struct ContentView: View {
    @StateObject private var state = StateModel()
     
    var body: some View {
        ZStack {
            if let mapView = state.mapView {
                Map(view: mapView)
                    .ignoresSafeArea()
            }
        }
        .onAppear(perform: state.onAppear)
    }
}
 
#Preview {
    ContentView()
}
```
Интерфейс `MapsSDKLoggerDelegate` и обязательный вызов метода `MapsSDKConfigurator.setup(apiKey:)` уже были рассмотрены \
в разделе [[Подготовка к использованию SDK|https://github.com/maps-mailru/vk-maps-distribution/wiki/VK-Maps-SDK-(iOS)#3-подготовка-к-использованию-sdk]].

Для создания экземпляра карты вам необходимо передать начальную конфигурацию этого экземпляра.
В данном примере используется один из возможных инициализаторов типа `MapConfiguration`:
```swift
init(
    center: Coordinates,
    zoom: Double,
    predefinedStyle style: MapPredefinedStyle,
    selectFeatures: FeaturesSelectionMode = .none,
    locale: String = "ru",
    markersOverlap: MarkersOverlapMode = .enabled,
    cameraMode: MapConfiguration.CameraMode = .perspective
)
```
в котором необходимо задать только координаты центра карты, уровень зума и выбрать один из предустановленных стилей отображения карты.

**Обратите внимание**: в разговорной речи обычно мы используем следующий порядок слов при обозначении географических координат: _"40 градусов Северной широты, 20 градусов Восточной долготы"_, что было бы эквивалентно _"latitude: 40.0, longitude: 20.0"_, что в свою очередь в геометрическом смысле было бы эквивалентно _"y: 40.0, x: 20.0"_, однако в инициализатор типа `MapsNativeSDK.Coordinates` принимает параметры в обратном, правильном в геометрическом смысле, порядке, эквивалентно _"x:, y:"_. Поэтому первый параметр `lng` - это долгота (`longitude`), а второй `lat` - это широта (`latitude`).

В данном примере может показаться излишним создание карты в опциональном свойстве `state` модели, однако, несмотря на кажущимися синхронными методы, отрисовка карты произойдет не сразу. Связано это со следующими этапами:
1. Переданный `predefinedStyle` загружается с сервера VK Карт
2. Источники данных (тайлы), перечисленные в `predefinedStyle` загружаются с сервера VK Карт
3. Данные отрисовываются

Очевидно что в п.п.1-2 что-то может пойти не так при загрузке данных по сети, о чем вы можете узнать как из сообщений `MapsSDKLoggerDelegate`

так, реализовав метод делегата `MapViewDelegate.mapView(_:, didFailWithError:)`
```swift
extension StateModel: MapViewDelegate {
    func mapView(_: MapView, didFailWithError error: any Error) {
        guard let error = error as? MapError else { return }
        switch error {
        case let .invalidArgument(message):
            // code
        case let .invalidState(message):
            // code
        case let .invalidStyle(message):
            // code
        case let .invalidSource(message):
            // code
        case let .invalidLayer(message):
            // code
        case let .cancelled(message):
            // code
        @unknown default:
            // code
        }
    }
}
```

не забыв при этом назначить делегата экземпляру `MapView`:
```swift
func onAppear() {
        let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, predefinedStyle: .main)
        mapView = MapView(configuration: config)
        mapView?.delegate = self
    }
```

Однако обработка событий делегата неудобна с точки зрения реакции на возможную проблему в моменте, поэтому попробуем усовершенствовать пример создания экземпляра карты:
```swift
final class StateModel: ObservableObject, @unchecked Sendable {
    @Published private(set) var mapView: MapView?
    init() {
        CoreNativeLogger.default.delegate = MapsSDKLoggerDelegate.shared
        CoreNativeLogger.default.setLevel(level: .warning)
        MapsSDKConfigurator.setup(apiKey: #place_your_apikey_here#)
    }
     
    @Sendable func onAppear() async {
        do {
            let style = try await MapStyle(predefinedStyle: .main)
             
            await MainActor.run {
                let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, style: style)
                mapView = MapView(configuration: config, delegate: self)
            }
        } catch {
            if let error = error as? MapError {
                switch error {
                case let .invalidStyle(message):
                    // тут мы можем отреагировать в моменте
                    print(message)
                default:
                    fatalError()
                }
            }
        }
    }
}
 
struct ContentView: View {
    @StateObject private var state = StateModel()
     
    var body: some View {
        ZStack {
            if let mapView = state.mapView {
                Map(view: mapView)
                    .ignoresSafeArea()
            }
        }
        .task(state.onAppear)
    }
}
```

Как результат, в блоке `catch` метода `onAppear` появился более удобный способ отреагировать на проблемы загрузки по сети в моменте, а процесс создания экземпляра карты стал явно асинхронным.

Также бывают случаи, когда было бы гораздо удобнее произвести создание экземпляра карты сразу в конструкторе какой-либо сущности. Например, отображение участка карты с предварительно заполненным кешем тайлов и локальным стилем, чтобы исключить сетевые соединения полностью для участка карты.
Для этих целей стоит использовать следующий инициализатор `MapConfiguration`:
```swift
init(
    center: Coordinates,
    zoom: Double,
    customStyle style: String,
    selectFeatures: FeaturesSelectionMode = .none,
    locale: String = "ru",
    markersOverlap: MarkersOverlapMode = .enabled,
    cameraMode: MapConfiguration.CameraMode = .perspective
)
```

Пример реализации:
```swift
final class StateModel: ObservableObject {
    let mapView: MapView
     
    init() {
        CoreNativeLogger.default.delegate = MapsSDKLoggerDelegate.shared
        CoreNativeLogger.default.setLevel(level: .warning)
        MapsSDKConfigurator.setup(apiKey: #place_your_apikey_here#)
         
        // получаем URL от локального стиля
        let localStyleURL = Bundle.main.url(forResource: "localStyle", withExtension: "json")!
        // загружаем содержимое файла в строку
        let rawStyleString = try! String(contentsOf: localStyleURL, encoding: .utf8)
        // создаем конфигурацию с использованием этой строки
        let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, customStyle: rawStyleString)
        // инициализируем карту
        mapView = MapView(configuration: config)
        // назначаем делегат
        mapView.delegate = self
    }
}
 
struct ContentView: View {
    @StateObject private var state = StateModel()
     
    var body: some View {
        ZStack {
            // экземпляр карты доступен сразу
            Map(view: state.mapView)
                .ignoresSafeArea()
        }
    }
}
```

# 6. Методы делегата карты

Рассмотрим интерфейс протокола `MapViewDelegate`:
```swift
/// Interface, that MapView uses to inform its delegate about events on map
@MainActor public protocol MapViewDelegate : AnyObject {
 
    /// Tells the delegate that some error was throwed
    ///
    ///  - Parameter _ : The MapView instance
    ///  - Parameter didFailWithError: Error's description
    func mapView(_: MapsNativeSDK.MapView, didFailWithError error: any Error)
 
    /// Tells the delegate that mode of mapView will change.
    /// Use current method to edit logic of mode changing, such as remove some modes.
    ///
    /// - Parameter _ : The MapView instance
    /// - Parameter mode: New mapView mode
    ///
    /// - Returns: Return MapMode, that will be setted
    func mapView(_: MapsNativeSDK.MapView, willChangeModeTo nextMode: MapsNativeSDK.MapMode) -> MapsNativeSDK.MapMode
 
    /// Tells the delegate that mode of mapView did change
    ///
    /// - Parameter _ : The MapView instance
    /// - Parameter mode: New mapView mode
    func mapView(_: MapsNativeSDK.MapView, didChangeModeTo mode: MapsNativeSDK.MapMode)
 
    /// Tells the delegate that the mapView did receive a new event
    ///
    /// - Parameter _ : The MapView instance
    /// - Parameter event: New MapEvent
    func mapView(_: MapsNativeSDK.MapView, didReceiveEvent event: MapsNativeSDK.MapEvent)
}
```

### 1. `func mapView(_: MapsNativeSDK.MapView, didFailWithError error: any Error)`
Данный метод предназначен для сообщений об ошибках при работе SDK. В качестве типа ошибки используется тип `MapError`, являющийся перечислением:
```swift
public enum MapError : Error, CustomStringConvertible, LocalizedError {
    case invalidArgument(message: String)
    case invalidState(message: String)
    case invalidStyle(message: String)
    case invalidSource(message: String)
    case invalidLayer(message: String)
    case cancelled(message: String)
}
```
где, в свою очередь:
* `invalidArgument` используется для сообщений о недопустимых параметрах при вызове методов SDK, например при вызове `MapView.setZoomRange(minZoom:, maxZoom:)`, когда `minZoom` > `maxZoom`, т.e. логическая ошибка.
* `invalidState` используется для сообщений о внутренних сбоях SDK, когда ядро SDK находится в неопределенном состоянии.
* `invalidStyle` используется для сообщений об ошибках десериализации и валидации переданного стиля.
* `invalidSource` используется для сообщений об ошибках десериализации и валидации переданного источника данных (`GeoJSON` или `encoded polyline`).
* `invalidLayer` используется для сообщений об ошибках десериализации и валидации переданных правил отрисовки источников данных. Например, не указан `id` источника (`Source`).
* `cancelled` не является ошибкой как таковой, однако в некоторых пользовательских сценариях бывает полезно узнать о том, что пользователь отменил какое-либо действие с картой. Например перешел на экран с картой и тут же ее закрыл.

### 2. `func mapView(_: MapsNativeSDK.MapView, willChangeModeTo nextMode: MapsNativeSDK.MapMode) -> MapsNativeSDK.MapMode`
Данный метод предназначен для управления логикой переключения режимов следования за позицией пользователя, которую необходимо передавать в карту (при необходимости отображения позиции пользователя в каждом конкретном случае) через метод `mapView.userPointer.setCurrentLocaition(...)`.

Рассмотрим сами режимы следования:
```swift
public enum MapMode: Equatable {
    case free
    case followLocation
    case followBearingAndLocation
}
```
* режим `free` - карта не следует ни за позицией пользователя, ни за направлением по сторонам света.
* режим `followLocation` - карта следует за позицией пользователя, размещая указатель текущей позиции по центру экрана, если иное не задано параметрами смещения, но не следует за направлением пользователя по сторонам света.
* режим `followBearingAndLocation` - карта следует за позицией и направлением пользователя по сторонам света, автоматически смещаясь на нужное расстояние в зависимости от уровня зума, и поворачиваясь на нужный угол. Режим удобен для реализации навигационных сценариев.

Как следствие, конкретно ваш пользовательский сценарий может не подразумевать наличие какого-то из режимов, например вам всегда нужен режим `free`:
```swift
func mapView(_: MapView, willChangeModeTo nextMode: MapMode) -> MapMode {
    .free
}
```

Или, наоборот, всегда режим полного следования:
```swift
func mapView(_: MapView, willChangeModeTo nextMode: MapMode) -> MapMode {
    .followBearingAndLocation
}
```

Или, в особых случаях, нужно пропустить режим неполного следования:
```swift
func mapView(_: MapView, willChangeModeTo nextMode: MapMode) -> MapMode {
    guard mapShouldSkipFollowMode else { return nextMode }
    return nextMode == .followLocation ? .followBearingAndLocation : .free
}
```
где `mapShouldSkipFollowMode` - любой флаг вашей логики, сообщающий о необходимости такого сценария.

### 3. `func mapView(_: MapsNativeSDK.MapView, didChangeModeTo mode: MapsNativeSDK.MapMode)`
Данный метод сообщает на какой режим переключилась карта в результате действий пользователя или вашей логики.

### 4. `func mapView(_: MapsNativeSDK.MapView, didReceiveEvent event: MapsNativeSDK.MapEvent)`
Данный метод предназначен для обратной связи с ядром SDK при работе с картой.

**ВАЖНО**: Вызовы данного метода будут происходить на каждый кадр отрисовки карты, если на карте что-то изменилось. Например, карту сдвинул пользователь или вы вызвали метод `mapView.camera.flyTo(...)`. Вызовы производятся синхронно, поэтому не размещайте сколь-либо тяжелую логику в данном методе в потоке вызова. Используйте для этого отдельный поток или очередь.

Рассмотрим возможные события:
```swift
public enum MapEvent : Sendable {
 
    /// Camera did move to new position
    ///
    /// - Parameter state: State of the new camera position
    /// - Parameter reason: Reason of the camera moving
    /// - Parameter phase: Phase of the camera moving
    case cameraDidMove(state: MapsNativeSDK.MapEvent.CameraPosition, reason: MapsNativeSDK.MapEvent.CameraMovingReason, phase: MapsNativeSDK.MapEvent.CameraMovingPhase)
 
    case markerDidSelect(id: UInt32, coordinates: MapsNativeSDK.MapEvent.EventCoordinates)
 
    case platformMarkerDidSelect(id: String)
 
    case mapFeatureDidSelect(details: MapsNativeSDK.MapEvent.MapFeatureDetails)
 
    case geoJsonFeatureDidSelect(details: MapsNativeSDK.MapEvent.GeoJSONFeatureDetails)
 
    /// User did tap on the Map
    case tap(coordinates: MapsNativeSDK.MapEvent.EventCoordinates)
 
    /// User did long tap on the Map
    case longTap(coordinates: MapsNativeSDK.MapEvent.EventCoordinates)
 
    /// MapView did show the Map on the screen
    case mapDidShow
 
    /// Map did apply new style
    case styleDidSet
 
    /// Map did update current style
    case styleDidUpdate
}
```
* `cameraDidMove` - событие о перерисовке кадра, в виду значительного количества подробностей данного события
его описание вынесено в отдельный [раздел](https://confluence.vk.team/pages/viewpage.action?pageId=1231596586).
*  `markerDidSelect` - событие нажатия пользователем на маркер, добавленный через метод `mapView.overlay.addMarker(_:Marker)`
Событие содержит:
_id_ (`UInt32`): уникальный идентификатор маркера, который вы назначаете самостоятельно.
_coordinates_ (`EventCoordinates`): координаты касания экрана пользователем:
```swift
public struct EventCoordinates: Sendable {
    public let geoCoordinates: Coordinates
    public let uiCoordinates: CGPoint
}
```
```swift
public struct Coordinates : Codable, Equatable, Hashable, Sendable {
    public init(lng: Double, lat: Double)
    public let lng: Double
    public let lat: Double
}
```
Где _uiCoordinates_ (`CGPoint`) измеряются в поинтах (как и все остальное в iOS), а не в пикселях.
* `platformMarkerDidSelect` - событие нажатия пользователем на маркер, добавленный через метод `mapView.overlay.addPlatformMarker(_:PlatformMarker)`
Событие содержит:
_id_ (`String`): уникальный идентификатор маркера, который вы назначаете самостоятельно.

**ВАЖНО**:  API работы с платформенными маркерами переведено в устаревшее состояние (deprecated), позднее оно будет удалено.
* `mapFeatureDidSelect` - событие нажатия пользователем на точку интереса (POI), информация о которой содержится в тайлах.
Событие содержит:
_details_ (`MapFeatureDetails`): 
```swift
public struct MapFeatureDetails: Sendable {
    public let refId: String
    public let isLongTap: Bool
    public let coordinates: EventCoordinates
}
```
Где:\
_refId_ (`String`): уникальный идентификатор данной точки интереса, с помощью которого можно получить дополнительную информацию через запрос к публичному  web api по адресу: [https://maps.vk.com/api/search?q=refId](https://maps.vk.com/api/search?q=refId.). Подробная информация доступна в [отдельном разделе](https://dev.vk.com/ru/vkmaps/search-and-geocoding/geocoding).\
_isLongTap_ (`Bool`): флаг длительного нажатия на точку интереса (POI)\
_coordinates_ (`EventCoordinates`): координаты касания экрана пользователем, аналогичные описаным в пункте `markerDidSelect`

* `geoJsonFeatureDidSelect` - событие нажатия пользователем на добавленный вами источник данных в формате `GeoJSON` (линия, полилиния, полигон, мультиполигон), если при создании источника (`MapDataSource`) вы установили параметр `receiveTapEvents` в `true`.
Событие содержит:
_details_ (`GeoJSONFeatureDetails`):
```swift
public struct GeoJSONFeatureDetails: Sendable {
    public let geoJsonSourceId: String
    public let featureId: UInt64
    public let isLongTap: Bool
    public let coordinates: EventCoordinates
}
```
Где:\
_geoJsonSourceId_ (`String`): уникальный идентификатор источника (`MapDataSource`), который вы назначаете самостоятельно.\
_featureId_ (`UInt64`):  уникальный идентификатор составной части (`FeatureCollection`) источника, согласно спецификации `GeoJSON` (https://datatracker.ietf.org/doc/html/rfc7946#section-3.2). \
_isLongTap_ (`Bool`): флаг длительного нажатия на источник (`MapDataSource`). \
_coordinates_ (`EventCoordinates`): координаты касания экрана пользователем, аналогичные описаным в пункте `markerDidSelect` \

*  `tap` - событие одиночного нажатия пользователем на карту, если при этом пользователь не попал в маркер, точку интереса или добавленный вами источник
Событие содержит:
_coordinates_ (`EventCoordinates`): координаты касания экрана пользователем, аналогичные описаным в пункте `markerDidSelect`

* `longTap` - событие длительного нажатия пользователем на карту, если при этом пользователь не попал в маркер, точку интереса или добавленный вами источник
Событие содержит:
_coordinates_ (`EventCoordinates`): координаты касания экрана пользователем, аналогичные описаным в пункте `markerDidSelect`

* `mapDidShow` - ядро SDK отравляет данное событие при первой отрисовке данных на карте. На данное событие можно ориентироваться, например, при нестабильной сети, чтобы показать пользователю полностью готовую карту, убрав размещенный поверх нее плейсхолдер.

* `styleDidSet` - ядро SDK отправляет данное событие, когда вы устанавливаете новый (с логической точки зрения) стиль посредством метода `mapView.setStyle(_:MapStyle)`.

* `styleDidUpdate` - ядро SDK отправляет данное событие, когда вы изменяете текущий стиль карты, полученный из свойства mapView.style и применяете его изменения через `mapView.setStyle(_:MapStyle)`, пример:
```swift
guard let styleToUpdate = mapView.style else { return }
layersToRemove.forEach(styleToUpdate.removeLayer)
sourcesToRemove.forEach(styleToUpdate.removeSource)
try sourcesToAdd.forEach(styleToUpdate.addSource)
try layersToAdd.forEach(styleToUpdate.addLayer)
mapView.setStyle(styleToUpdate)
```

# 7. Событие cameraDidMove
```swift
case cameraDidMove(
    state: MapsNativeSDK.MapEvent.CameraPosition,
    reason: MapsNativeSDK.MapEvent.CameraMovingReason,
    phase: MapsNativeSDK.MapEvent.CameraMovingPhase
)
```
* `state` - текущее состояние камеры
```swift
public struct CameraPosition : Sendable {
    public let zoom: Double
    public let bearing: Double
    public let pitch: Double
    public let center: MapsNativeSDK.Coordinates
    public let bounds: MapsNativeSDK.MapBounds
}
```
Где:
_zoom_ (`Double`): текущий уровень зума (по умолчанию находится в диапазоне от 0.0 до 20.0).

_bearing_ (`Double`): текущий угол поворота карты относительно направления на север, в градусах.

_pitch_ (`Double`): текущий угол наклона карты (2.5D проекция), по умолчанию находится в диапазоне от 0.0 до 60.0 градусов.

_center_ (`Coordinates`): географические координаты текущего центра карты. Если карта отображается на весь экран, то совпадает с центром экрана.

_bounds_ (`MapBounds`): географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если `bearing` равен нулю)
```swift
public struct MapBounds : Codable, Equatable, Sendable {
    public init(southwest: MapsNativeSDK.Coordinates, northeast: MapsNativeSDK.Coordinates)
    public let southwest: MapsNativeSDK.Coordinates
    public let northeast: MapsNativeSDK.Coordinates
}
```

* `reason` - причина по которой произошло изменение состояния камеры (перерисовка кадра)
```swift
public enum CameraMovingReason : @unchecked Sendable {
 
        /// The camera moved due to a user gesture
        case gesture
 
        /// The camera moved after the end of the user's gesture, as a result of automatic inertia of movement
        case inertia
 
        /// The camera has moved due to follow mode.
        case followMode
 
        /// The camera moved due to pressing the control buttons
        case control(element: MapsNativeSDK.MapEvent.Control)
 
        /// The camera moved due to the reasons for calling methods in the code, without reference to a specific reason
        case code
 
        /// Camera moved due to custom reasons
        case custom(reason: Any)
}
```
Где:
`gesture` - пользователь взаимодействовал с картой жестами.

`inertia` - пользователь прекратил взаимодействовать с картой напрямую, но его последний жест запустил механизм движения камеры по инерции.

`followMode` - карта перешла или находится в режиме следования за позицией пользователя.

`control (element: MapsNativeSDK.MapEvent.Control)` - пользователь взаимодействовал с каким-то из штатных контролов карты, с указанием с каким именно. 
```swift
public enum Control : Sendable {
        case zoomButtons
        case currentLocation
        case zoomArea
        case compass
}
```
Где:
`zoomButton` - штатные кнопки +\- управления зумом.
`сurrentLocation` - штатная кнопка перемещения камеры к текущему местоположению пользователя.
`zoomArea` - штатная невидимая полоска управления зумом.
`compass` - штатный компас, нажатие на его разворачивает карту в положение север сверху.


`code` - изменение состояния карты произошло без непосредственного участия пользователя, например вы вызвали метод `mapView.camera.flyTo(...)`

`custom (reason: Any)` - описанные выше причины не всегда позволяют разграничить все возможные пользовательские сценарии, вы можете указать свою собственную причину, будь то какой-то примитив, типа строки или числа, или же состояние какого-нибудь конечного автомата в вашей логике.

* `phase` - этапы изменения состояния камеры
```swift
public enum CameraMovingPhase : Int, Sendable {
    /// Animation has begun
    case began 
    /// Animation during execution
    case changed
    /// One animation was finished
    case ended
    /// Animation was cancelled by gesture or camera moving
    case cancelled
    /// All animations were finished
    case finished
}
```
Где: \
`began` - ядро SDK приняло команду на анимированное изменение камеры. \
`changed` - анимация находится в процессе выполнения. \
`ended` -  закончилась текущая анимация из цепочки (цепочка может быть в том числе только из одной анимации). \
`canceled` - выполнение анимации было прервано либо пользователем, касанием экрана, либо вашим вызовом любого метода управления камерой в котором анимация была выключена. \
`finished` - цепочка анимаций завершилась. \
**ВАЖНО**: если вы перемещаете камеру кодом без указания параметров анимации или задаете нулевую длительность анимации, то ядро SDK отправит только одно событие `cameraDidMove`, в котором `phase` всегда будет в состоянии `.ended`

# 8. Настройка UI элементов карты
### 1. Компас

<img width="302" alt="image" src="https://github.com/user-attachments/assets/cdd895bf-1bd0-4c1d-99c6-d64b84266d71">


Управление отображением компаса:
```swift
mapView.showsCompass = true // включить
mapView.showsCompass = false // выключить
```
По умолчанию компас включен.

Нажатие на компас разворачивает карту в положение север сверху.

### 2. Кнопки зума

<img width="301" alt="image" src="https://github.com/user-attachments/assets/a72ce339-a117-49b3-97a8-8180abe303d1">

Управление отображением:
```swift
mapView.showsZoomButtons = true // включить
mapView.showsZoomButtons = false // выключить
```

По умолчанию кнопки отображаются.

### 3. Кнопка текущей позиции

<img width="300" alt="image" src="https://github.com/user-attachments/assets/ff540b34-4707-4aa8-95c9-157c0e8539ad">

Управление отображением:
```swift
mapView.isCurrentLocationButtonVisible = true // включить
mapView.isCurrentLocationButtonVisible = false // выключить
```
По умолчанию кнопка отображается.

**ВАЖНО**: в SDK предусмотрен публичный метод, который вызывает эта кнопка. Как следствие, вы можете нарисовать абсолютно любую кнопку и использовать вызов
```swift
mapView.onTapCurrentLocationButton()
```
который будет запускать штатную цепочку событий

### 4. Полоска зума

<img width="301" alt="image" src="https://github.com/user-attachments/assets/25efc0aa-c19e-4630-b336-ad9ef35d701c">

На данной иллюстрации ее контур специально выделен красным для понимания где она и какого размера. В реальности она невидима.

Управление включением:
```swift
mapView.isZoomScrollAreaEnabled = true // включить
mapView.isZoomScrollAreaEnabled = false // выключить
```
По умолчанию выключена

Действия - слайд вверх  - уменьшение зума, слайд вниз - увеличение зума.

### 5. Логотип

<img width="302" alt="image" src="https://github.com/user-attachments/assets/40cd5a06-25a0-4974-87ff-48eced2ca712"><img width="301" alt="image" src="https://github.com/user-attachments/assets/79a85174-dc90-4eca-9aaa-b45fdd63e584">
<img width="302" alt="image" src="https://github.com/user-attachments/assets/4d9df2ff-0e3f-41cd-9574-0f1868b5a566"><img width="302" alt="image" src="https://github.com/user-attachments/assets/82ba160c-3617-44c9-a870-d06d4a8075ea">

Для логотипа доступны несколько настроек:
```swift
mapView.logoAlignment = .bottomRight // правый нижний угол, по умолчанию
mapView.logoAlignment = .bottomLeft // левый нижний угол
mapView.logoAlignment = .topLeft // верхний левый угол
mapView.logoAlignment = .topRight // верхний правый угол
```

Логотип может игнорировать `safeArea` (по умолчанию учитывает)
```swift
mapView.logoIgnoresSafeArea = true // игнорировать
mapView.logoIgnoresSafeArea = false // учитывать, по умолчанию
```

Логотипу можно добавить дополнительные отступы от краев экрана
```swift
mapView.logoInsets = MapEdgeInsets(top: 10, left: 20, bottom: 30, right: 40)
```

**ВАЖНО**: при использовании карты вы не должны перекрывать логотип собственными UI элементами, когда карта занимает больше 70% экрана. 

# 9. Управление камерой
Все способы управления камерой консолидированы в свойстве `mapView.camera`

## Положение камеры
### 1. Изменение положения камеры.
Для изменения положения используйте методы `flyTo`:
```swift
func flyTo(
    coordinates: MapCameraCoordinates?,
    cameraOptions: MapCameraOptions? = nil,
    animationOptions: MapAnimationOptions? = nil,
    reason: Any? = nil,
    resetFollowingMode: Bool = false,
    completion: ((MapCameraAnimationResult) -> Void)? = nil
)
 
func flyTo(
    coordinates: MapCameraCoordinates?,
    cameraOptions: MapCameraOptions? = nil,
    animationOptions: MapAnimationOptions,
    reason: Any? = nil,
    resetFollowingMode: Bool = false
) async -> MapCameraAnimationResult
```
Где \
`MapCameraCoordinates`
```swift
public enum MapCameraCoordinates {
    case center(Coordinates)
    case anchor(Coordinates)
}
```
Позволяют задать лететь к точке или относительно точки

`MapCameraOptions`
```swift
/// State of camera, inlcude bearing, zoom, pitch and padding
public struct MapCameraOptions {
    public var bearing: Double?
    public var zoom: Double?
    public var pitch: Double?
    public var padding: MapEdgeInsets?
 
    /// Create object, which describes properties of camera.
    ///
    /// - Parameters:
    ///   - bearing: Bearing (rotation) of the map, measured in degrees counter-clockwise from north
    ///   - zoom: Zoom of the Map
    ///   - pitch: Angle of the Map's pitch
    ///   - padding: Dimensions in pt applied on each side of the viewport for shifting the center point.
    public init(
        bearing: Double? = nil,
        zoom: Double? = nil,
        pitch: Double? = nil,
        padding: MapEdgeInsets? = nil
    )
}
```
_bearing_ (`Double?`) - угол поворота камеры относительно направления на север (значение 0) в градусах \
_zoom_ (`Double?`) - уровень зума (по умолчанию диапазон 0.0 ... 20.0) \
_pitch_ (`Double?`) - угол наклона камеры в проекции 2.5D  в градусах (по умолчанию диапазон 0.0 ... 60.0) \
_padding_ (`MapEdgeInsets?`) - отступы по сторонам экрана для смещения центра камеры

`MapAnimationOptions`
```swift
public struct MapAnimationOptions {
    @frozen public enum Duration {
        case linear(value: TimeInterval)
        case max(value: TimeInterval)
    }
 
    var easing: MapAnimationEasing
    var duration: Duration?
 
    /// Create object, which describes properties of animation
    /// - Parameters:
    ///   - easing: The kind of easing interpolation.
    ///   - duration: The animation duration.
    public init(
        easing: MapAnimationEasing = .flyTo(curve: nil),
        duration: Duration? = nil
    )
}
 
public enum MapAnimationEasing {
    case flyTo(curve: Double?)
    case linear
    case easeIn
    case easeOut
    case easeInOut
}
```
_easing_ (`MapAnimationEasing`) - варианты функции `f(t)`:
* `flyTo` - анимация "колокола", имеет опциональный параметр curve (подробный разбор доступен в научной [статье](https://www.win.tue.nl/~vanwijk/zoompan.pdf))
* `linear` - линейная анимация
* `easeIn` - плавное начало, резкое окончание анимации
* `easeOut` - плавное окончание, резкое начало анимации
* `easeInOut` - плавное начало, резкий переход к окончанию, плавное окончание анимации

_duration_ (`MapAnimationOptions.Duration?`) - варианты длительности анимации:
* `linear(value: TimeInterval)` - строго заданная длительность анимации в секундах
* `max(value: TimeInverval)` - автоматический расчет длительности, на основании расстояния между точками, ограниченный по верхней границе.

> Пояснение: визуальная скорость анимации будет сильно разниться, если задать линейную длительность, допустим, 2 секунды, при пролетах камеры расстояния эквивалентного 1 км и 1000 км, именно для сохранения визуальной скорости перемещения камеры и служит параметр max(value:). Ядро SDK самостоятельно рассчитает длительность, но для особо длинных перелетов (например, Москва - Владивосток) вы можете ограничить по верхней границы, допустим, 5 секунд, таким образом, получится, что в 99% случаев скорость перемещения камеры будет одинаковой и только для особо далеких перелетов будет быстрее, чем обычно.

_reason_ (`Any?`) \
По умолчанию в методе `func mapView (_: MapView , didReceiveEvent event: MapEvent )` делегата `MapViewDelegate` на событие `cameraDidMove`  свойство `reason` будет иметь значение `.code`. Посколько это не всегда удобно для создания пользовательских сценариев, тут, в вызове `flyTo` можно передать любой объект в качестве причины, в таком случае свойство `reason` события `cameraDidMove` уже будет иметь значение `.custom(Any)`

_resetFollowingMode_ (`Bool`) \
должна ли карта перейти в режим `free` при обработке данного вызова `flyTo`

_completion_ ( `((MapCameraAnimationResult) → Void)?` ) \
опциональный блок кода, который будет вызван с результатом выполнения вызова `flyTo`
```swift
public enum MapCameraAnimationResult {
    /// Animation was ended successfully
    case ended 
    /// Animation was cancelled by other animation, gesture, force stopping by `MapView.camera.stopAnimation()` method or others.
    case cancelled
}
```
Где: \
`ended` - камера перемещена в заданное положение \
`canceled` - операция была отменена, либо касанием экрана пользователем во время анимации, либо другим вызовом `flyTo` без анимации.

обратный вызов блока `completion` можно заменить на `await` вызов `flyTo` в асинхронном контексте `Task`
```swift
Task {
    ...
    let result = await mapView.camera.flyTo(...)
    switch result {
    case .ended: break
    case .canceled: // run additional use case logic
    }
}
```

**Также доступны методы и свойства установки и запроса текущих значений по повороту, наклону и зуму.**

### 2. Получение текущего угла поворота камеры:
```swift
/// Get current camera bearing in degrees, measured in degrees clockwise from north.
///
/// A positive degrees value indicates that the camera is rotated clockwise relative to the north direction
/// (or in other words, the Map under the camera is rotated counterclockwise). If the value is negative, reverse logic is
/// used.
///
/// The Map always send actual bearing to `MapViewDelegate.mapView(_:didReceiveEvent:)` method in `MapView.cameraDidMove`
/// case.
 
@MainActor final public var bearing: Double { get }
```
_bearing_ (`Double`) - текущий угол поворота в градусах.

### 3. Установка угла поворота камеры:
```swift
/// Set camera bearing in degrees.
///
/// - Parameter  degrees:  value of new bearing in degrees.
/// Positive degrees value rotate the Map under the camera counterclockwise, negative angles rotate it clockwise.
/// - Parameter  animationDuration: duration of the camera moving animation.
/// Default value of `animationDuration` is `0.1` second. To disable
/// animation pass `0` value.
/// - Parameter  reason: reason of camera moving
/// You can pass any value for custom reason of camera moving into `reason` argument and read it in
/// `MapViewDelegate.mapView(_:didReceiveEvent:)` method.
/// If you pass any value, reason will be set to `CameraMovingReason.custom(reason: *your_instance*)`.
/// If you not pass any value, reason will be set to `CameraMovingReason.code`.
///
@MainActor @inlinable final public func setBearing(degrees: Double, animationDuration: TimeInterval = 0.1, reason: Any? = nil)
```
Где: 
* _degress_ (`Double`) - значение угла в градусах.
* _animationDuration_ (`TimeInterval`) - длительность анимации в секундах, значение 0 - без анимации
* _reason_ (`Any?`) - возможность указать свою собственную причину изменения угла для обработки в методе \
`func mapView (_: MapView , didReceiveEvent event: MapEvent)` делегата `MapViewDelegate` на событиe `cameraDidMove`. \
По умолчанию используется `.code`

### 4. Получение угла наклона камеры в проекции 2.5D
```swift
/// Get current camera angle of pitch
///
/// The Map always send actual pitch to `MapViewDelegate.mapView(_:didReceiveEvent:)` method in `MapView.cameraDidMove` case.
@MainActor final public var pitch: Double { get }
```
_pitch_ (`Double`) - текущий угол наклона камеры в градусах

### 5. Установка угла наклона камеры в проекции 2.5D
```swift
/// Set camera angle of pitch in degrees
///
/// - Parameter degrees: Value of new angle in degrees.
/// Zero angle is equivalent to looking from above, perpendicular to the ground plane.
/// - Parameter animationDuration: Duration of the camera moving animation
/// Default value of `animationDuration` is `0.1` second. To disable animation
/// pass `0` value.
/// - Parameter reason: Reason of camera moving.
/// You can pass any value for custom reason of camera moving into `reason` argument and read it in
/// `MapViewDelegate.mapView(_:didReceiveEvent:)` method.
/// If you pass any value, reason will be set to `CameraMovingReason.custom(reason: *your_instance*)`.
/// If you not pass any value, reason will be set to `CameraMovingReason.code`.
///
/// > Attention:
/// > Max angle is 60 degrees
@MainActor @inlinable final public func setPitch(degrees: Double, animationDuration: TimeInterval = 0.1, reason: Any? = nil)
```
Где:
* _degress_ (`Double`) - значение угла в градусах.
* _animationDuration_ (`TimeInterval`) - длительность анимации в секундах, значение 0 - без анимации
* _reason_ (`Any?`) - возможность указать свою собственную причину изменения угла для обработки в методе \
`func mapView (_: MapView , didReceiveEvent event: MapEvent)` делегата `MapViewDelegate` на событиe `cameraDidMove`. \
По умолчанию используется `.code`

### 6. Получение текущего уровня зума
```swift
/// Current zoom of camera
///
/// To set new zoom use `setZoom`, `zoomIn`, `zoomOut` or `flyTo` methods.
///
/// The Map always send actual zoom to `MapViewDelegate.mapView(_:didReceiveEvent:)` method in `MapView.cameraDidMove` case.
///
/// > Attention:
/// > Zoom is limited `minZoom` and `maxZoom` values.
@MainActor final public var zoom: Double { get }
```
_zoom_ (`Double`) - текущий уровень зума, по умолчанию находится в диапазоне `0.0 ... 20.0`, значения диапазоне доступны в свойствах `mapView.minZoom` и `mapView.maxZoom`:
```swift
/// Current min zoom of camera
@MainActor final public var minZoom: Double { get }
 
/// Current max zoom of camera
@MainActor final public var maxZoom: Double { get }
```

### 7. Установка уровня зума
```swift
/// Set level of zoom
///
/// - Parameter _: New level of zoom
/// - Parameter anchor: Anchor to zoom. Anchor is the point on the screen relative to which the zoom changes.
/// - Parameter animationDuration: Duration of the camera moving animation.
/// Default value of `animationDuration` is `0.1` second. To disable animation
/// pass `0` value.
/// - Parameter reason: Reason of camera moving.
/// You can pass any value for custom reason of camera moving into `reason` argument and read it in
/// `MapViewDelegate.mapView(_:didReceiveEvent:)` method.
/// If you pass any value, reason will be set to `CameraMovingReason.custom(reason: *your_instance*)`.
/// If you not pass any value, reason will be set to `CameraMovingReason.code`.
///
/// > Attention:
/// > When out of zoom range, send a warning message to the `MapViewDelegate.mapView(_:didFailWithError:)` method
@MainActor @inlinable final public func setZoom(_ zoom: Double, anchor: CGPoint? = nil, animationDuration: TimeInterval = 0.1, reason: Any? = nil)
```
Где:
* _zoom_ (`Double`) - новое значение зума. Если передаваемое значение находится вне диапазона (по умолчанию 0.0 ... 20.0 ) будет вызван метод делегата `MapViewDelegate.mapView(_:didFailWithError:)`.
* _anchor_ (`CGPoint?`) - якорь, точка экрана, которая после изменения зума окажется в центре карты.
* _animationDuration_ (`TimeInterval`) - длительность анимации в секундах, значение 0 - без анимации
* _reason_ (`Any?`) - возможность указать свою собственную причину изменения угла для обработки в методе \
`func mapView (_: MapView , didReceiveEvent event: MapEvent)` делегата `MapViewDelegate` на событиe `cameraDidMove`. \
По умолчанию используется `.code`

### 8. Установка собственного диапазона значений зума
```swift
/// Set a range of allowed values of zoom
///
/// - Parameter minZoom: Min bound of zoom
/// - Parameter maxZoom: Max bound of zoom
@MainActor final public func setZoomRange(minZoom: Double?, maxZoom: Double?)
```
Где:
* _minZoom_ (`Double?`) - значение нижней границы
* _maxZoom_ (`Double?`) - значение верхней границы

**Важно**: значение нижней границы должно быть меньше или равно значению верхней границы

### 9. Увеличение зума
```swift
/// Increase the zoom level by a value
///
/// - Parameter step: Value to increase the zoom level
/// - Parameter animationDuration: Duration of the camera moving animation.
/// Default value of `animationDuration` is `0.1` second. To disable animation
/// pass `0` value.
/// - Parameter reason: Reason of camera moving.
/// You can pass any value for custom reason of camera moving into `reason` argument and read it in
/// `MapViewDelegate.mapView(_:didReceiveEvent:)` method.
/// If you pass any value, reason will be set to `CameraMovingReason.custom(reason: *your_instance*)`.
/// If you not pass any value, reason will be set to `CameraMovingReason.code`.
@MainActor final public func zoomIn(step: Double, animationDuration: TimeInterval = 0.1, reason: Any? = nil)
```
Где:
* _step_ (`Double`) - шаг значения увеличения
* _animationDuration_ (`TimeInterval`) - длительность анимации в секундах, значение 0 - без анимации
* _reason_ (`Any?`) - возможность указать свою собственную причину изменения угла для обработки в методе \
`func mapView (_: MapView , didReceiveEvent event: MapEvent)` делегата `MapViewDelegate` на событиe `cameraDidMove`. \
По умолчанию используется `.code`

### 10. Уменьшение зума
```swift
/// Decrease the zoom level by a value
///
/// - Parameter step: Value to decrease the zoom level
/// - Parameter animationDuration: Duration of the camera moving animation.
/// Default value of `animationDuration` is `0.1` second. To disable animation
/// pass `0` value.
/// - Parameter reason: Reason of camera moving.
/// You can pass any value for custom reason of camera moving into `reason` argument and read it in
/// `MapViewDelegate.mapView(_:didReceiveEvent:)` method.
/// If you pass any value, reason will be set to `CameraMovingReason.custom(reason: *your_instance*)`.
/// If you not pass any value, reason will be set to `CameraMovingReason.code`.
@MainActor final public func zoomOut(step: Double, animationDuration: TimeInterval = 0.1, reason: Any? = nil)
```
Где:
* _step_ (`Double`) - шаг значения уменьшения
* _animationDuration_ (`TimeInterval`) - длительность анимации в секундах, значение 0 - без анимации
* _reason_ (`Any?`) - возможность указать свою собственную причину изменения угла для обработки в методе \
`func mapView (_: MapView , didReceiveEvent event: MapEvent)` делегата `MapViewDelegate` на событиe `cameraDidMove`. \
По умолчанию используется `.code`

### 11. Вписать заданный прямоугольник по географическим координатам в экран
```swift
/// Fit bounds into the Map
///
/// - Parameter _: Bounds to fitting
/// - Parameter padding: New padding of the map.
/// - Parameter animationDuration: Duration of the camera moving animation.
/// Default value of `animationDuration` is `0.1` second. To disable animation
/// pass `0` value.
/// - Parameter reason: Reason of camera moving.
/// You can pass any value for custom reason of camera moving into `reason` argument and read it in
/// `MapViewDelegate.mapView(_:didReceiveEvent:)` method.
/// If you pass any value, reason will be set to `CameraMovingReason.custom(reason: *your_instance*)`.
/// If you not pass any value, reason will be set to `CameraMovingReason.code`.
///
/// > Attention
/// > Current method change padding to passed. If you dont pass padding, that will be set to `.zero`.
@MainActor @inlinable final public func fitBounds(_ bounds: MapsNativeSDK.MapBounds, padding: MapsNativeSDK.MapEdgeInsets = .zero, animationDuration: TimeInterval = 0.1, reason: Any? = nil)
```
Где:
* _bounds_ (`MapBounds`) - географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если `bearing` равен нулю)
* _padding_ (`MapEdgeInsets`) - отступы по сторонам экрана для смещения центра камеры
* _animationDuration_ (`TimeInterval`) - длительность анимации в секундах, значение 0 - без анимации
* _reason_ (`Any?`) - возможность указать свою собственную причину изменения угла для обработки в методе \
`func mapView (_: MapView , didReceiveEvent event: MapEvent)` делегата `MapViewDelegate` на событиe `cameraDidMove`. \
По умолчанию используется `.code`

### 12. Установить отступы по сторонам экрана
```swift
/// Set padding of the map.
///
/// - Parameter _: New padding of the map.
/// - Parameter animationDuration: Duration of the camera moving animation.
/// Default value of `animationDuration` is `0.1` second. To disable
/// animation pass `0` value.
/// - Parameter reason: Reason of camera moving.
/// You can pass any value for custom reason of camera moving into `reason` argument and read it in
/// `MapViewDelegate.mapView(_:didReceiveEvent:)` method.
/// If you pass any value, reason will be set to `CameraMovingReason.custom(reason: *your_instance*)`.
/// If you not pass any value, reason will be set to `CameraMovingReason.code`.
@MainActor @inlinable final public func setPadding(_ padding: MapsNativeSDK.MapEdgeInsets, animationDuration: TimeInterval = 0.1, reason: Any? = nil)
```
Где:
* _padding_ (`MapEdgeInsets`) - отступы по сторонам экрана для смещения центра камеры
* _animationDuration_ (`TimeInterval`) - длительность анимации в секундах, значение 0 - без анимации
* _reason_ (`Any?`) - возможность указать свою собственную причину изменения угла для обработки в методе \
`func mapView (_: MapView , didReceiveEvent event: MapEvent)` делегата `MapViewDelegate` на событиe `cameraDidMove`. \
По умолчанию используется `.code`

### 13. Получить значение координат юго-западного и северо-восточного углов карты
```swift
/// Geographic bounds of the Map.
///
/// The Map always send actual bounds to `MapViewDelegate.mapView(_:didReceiveEvent:)` method in `MapView.cameraDidMove` case.
///
/// To fit bounds use `fitBounds` method.
@MainActor final public var mapBounds: MapsNativeSDK.MapBounds { get }
```
_mapBounds_ (`MapBounds`) - географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если `bearing` равен нулю)


### 14. Получить географические координаты центра карты
```swift
/// Coordinates of the Maps's center
///
/// The Map always send actual center coordinates to `MapViewDelegate.mapView(_:didReceiveEvent:)` method in
/// `MapView.cameraDidMove` case.
@MainActor final public var centerCoordinates: MapsNativeSDK.Coordinates { get }
```
_centerCoordinates_ (`Coordinates`) - географические координаты центра карты

### 15. Рассчитать значение координат юго-западного и северо-восточного углов карты
```swift
/// Calculate geographic bounds of the Map without affecting camera position.
@MainActor final public func calculateBoundingBox(coordinates: MapsNativeSDK.MapCameraCoordinates, cameraOptions: MapsNativeSDK.MapCameraOptions) -> MapsNativeSDK.MapBounds
```
Где:
* _coordinates_ (`MapCameraCoordinates`) - координаты центра .center или якоря .anchor, аналогичные вызову flyTo
* _cameraOptions_ (`MapCameraOptions`) - параметры камеры, такие как bearing, zoom, pitch и padding, аналогичные вызову flyTo
* _возвращаемое значение_ (`MapBounds`) - географические координаты юго-западного и северо-восточного углов карты (нижний левый угол и правый верхний, если bearing равен нулю)

> Примечание: вызов аналогичен в своей логике вызову `flyTo`, но без фактического перемещения камеры.

### 16. Рассчитать UI координаты по географическим координатам
```swift
/// Get point on the screen by coordinates
///
/// - Parameter _: Coordinates
@MainActor final public func viewPointByCoordinates(_ coords: MapsNativeSDK.Coordinates) -> CGPoint?
```
Где:
* _coords_ (`Coordinates`) - географические координаты
* _возвращаемое значение_ (`CGPoint?`) - UI координаты, значение не будет доступно, если при создании `MapConfiguration` в свойстве `cameraMode` было задано значение `.earth`, а запрашиваемые координаты находятся на "обратной" стороне планеты относительно текущего положения проекции.

### 17. Рассчитать географические координаты по UI координатам
```swift
/// Get coordinates by point on the screen
///
/// - Parameter _: Point on the screen
@MainActor final public func coordinatesByViewPoint(_ point: CGPoint) -> MapsNativeSDK.Coordinates?
```
Где:
* _point_ (`CGPoint`) - UI координаты интересующей вас точки
* _возвращаемое значение_ (`Coordinates?`) - географические координаты, значение может быть недоступно для точек, находящихся за пределами экрана, т.к. в некоторых случаях такой расчет приводит к делению на ноль.

### 18. Остановить анимацию
```swift
/// Stop current camera's animation
@MainActor final public func stopAnimation()
```
> В некоторых сценариях бывает необходимо остановить анимацию перемещения камеры не дожидаясь достижения камерой заданного положения.

### 19. Рассчитать количество точек экрана в метре географической длины на заданном зуме
```swift
///  Ratio of points to meters.
///
///  Shows how many points of screen in one meter.
///
///  Next example show how get current ratio in MapViewDelegate on each camera moving
///  ```
///   func mapView(_ mapView: MapView, didReceiveEvent event: MapEvent) {
///     switch event {
///         case let .cameraDidMove(state: state, reason: reason, phase: phase):
///             // Get current ratio
///             let ratio = mapView.camera.pointsPerMeter(zoom: state.zoom, coordinates: state.center)
///         // ...
///     }
///   }
///  ```
///
///  - Parameter  zoom: Zoom to calculate ratio
///  - Parameter  coordinates: Coordinates of the point on the screen to calculate ration
///
/// > Attention:
/// > Ratio can be very different when pitch is active or zoom is small
///
/// > Attention:
/// > Zoom argument not change current zoom of the Map. It use only for calculating.
/// > To get ratio relative current zoom pass `camera.zoom` value.
@MainActor final public func pointsPerMeter(zoom: Double, coordinates: MapsNativeSDK.Coordinates) -> Double
```
Где:
* _zoom_ (`Double`) - уровень зума для расчета
* _coordinates_ (`Coordinates`) - географические координаты точки для расчета
* _возвращаемое значение_ (`Double`) - количество точек экрана (не пикселей!)

### 20. Рассчитать расстояния в метрах в географической точки относительно заданного уровня зума
```swift
///  Ratio of meters to points.
///
///  Shows how many meters in one point on the screen.
///
///  Next example show how get current ratio in MapViewDelegate on each camera moving
///  ```
///   func mapView(_ mapView: MapView, didReceiveEvent event: MapEvent) {
///     switch event {
///         case let .cameraDidMove(state: state, reason: reason, phase: phase):
///             // Get current ratio
///             let ratio = mapView.camera.metersPerPoint(zoom: state.zoom, coordinates: state.center)
///         // ...
///     }
///   }
///  ```
///
/// - Parameter zoom: Zoom to calculate ratio
/// - Parameter coordinates: Coordinates of the point on the screen to calculate ration
///
/// > Attention:
/// > Ratio can be very different when pitch is active or zoom is small
///
/// > Attention:
/// > Zoom argument not change current zoom of the Map. It use only for calculating.
/// > To get ratio relative current zoom pass `camera.zoom` value.
@MainActor final public func metersPerPoint(zoom: Double, coordinates: MapsNativeSDK.Coordinates) -> Double
```
Где:
* _zoom_ (`Double`) - уровень зума для расчета
* _coordinates_ (`Coordinates`) - географические координаты точки для расчета
* _возвращаемое значение_ (`Double`) - расстояние в метрах

## Управление инерцией
Инерция движения камеры в зависимости от скорости жеста пользователя обычно улучшает пользовательский опыт. Однако бывают сценарии, где необходимо либо уменьшить силу инерции, либо полностью ее отключить.

SDK предоставляет возможность управлять инерцией сдвига (скролла), изменения масштаба (зума) и поворота.

### Инерция сдвига (скролла), скорость замедления
```swift
mapView.camera.scrollInertiaRate = .fast // быстрое замедление
mapView.camera.scrollInertiaRate = .normal // обычное замедление, по умолчанию
mapView.camera.scrollInertiaRate = .disabled // инерция сдвига выключена
```
> Значения `.fast` и `.normal` по своему поведению аналогичны стандартным значениям типа `UIScrollView.DecelerationRate`, однако вы можете создать свое собственное значение замедления используя конструктор `CameraController.DecelerationRate(rawValue:)`, передав в качестве значения число из диапазона 0.99 ... 0.998

### Инерция зума
```swift
mapView.camera.zoomInertiaRate = 10.0 // по умолчанию
mapView.camera.zoomInertiaRate = 5.0 // увеличение длительности инерции
mapView.camera.zoomInertiaRate = 15.0 // уменьшение длительности инерции
mapView.camera.zoomInertiaRate = .zero // инерция выключена
```
Значение (`Double`) измеряется в шагах в секунду

### Инерция поворота
```swift
mapView.camera.bearingInertiaRate = .degrees(360) // по умолчанию
mapView.camera.bearingInertiaRate = .radians(.pi) // увеличение длительности инерции
mapView.camera.bearingInertiaRate = .radians(.pi * 3) // уменьшение длительности инерции
mapView.camera.bearingInertiaRate = .zero // инерция выключена
```
> Ядро SDK оперирует значениями угла в радианах в секунду, однако для вашего удобства в качестве значения используется стандартный тип `Angle`, где вы можете задать угол как в градусах `.degress`, так и в радианах `.radians`

# 10. Управление отображением текущей позиции пользователя
Отображение текущей позиции пользователя на карте можно разбить на три этапа:
* Координаты
* Направление
* Погрешность координат

Все методы и свойства по управлению отображением текущей позиции консолидированы в свойстве `mapView.userPointer`

Для установки значений используйте один из перегруженных методов `setCurrentLocation`:
```swift
/// Set coordinates, bearing and accuracy of the user pointer.
///
/// - Parameters:
///   - coordinates: Coordinates of user pointer on the map. Pass `nil` to remove marker from the map.
///   - bearing: Bearing of user pointer in degrees. Pass `nil` to hide the bearing indicator.
///   Positive bearing value rotate the marker clockwise, negative angles rotate it counterclockwise.
///   - accuracy: Accuracy of user pointer in meters. Pass `nil` to hide the accaracy indicator.
///   - animationDuration: Duration of user pointer moving animation. Pass `nil` to disable animation.
///   Default value is `nil` (animation is disabled).
@MainActor final public func setCurrentLocation(
    coordinates: MapsNativeSDK.Coordinates?,
    bearing: Double?,
    accuracy: Double?,
    animationDuration: Double? = nil
)
 
/// Set coordinates and accuracy of the user pointer
///
/// - Parameters:
///   - coordinates: Coordinates of user pointer on the map. Pass `nil` to remove marker from the map.
///   - accuracy: Accuracy of user pointer in meters. Pass `nil` to hide the accaracy indicator.
///   - animationDuration: Duration of user pointer moving animation. Pass `nil` to disable animation.
///   Default value is `nil` (animation is disabled).
@MainActor final public func setCurrentLocation(
    coordinates: MapsNativeSDK.Coordinates?,
    accuracy: Double?,
    animationDuration: Double? = nil
)
 
/// Set bearing of the user pointer.
///
/// - Parameters:
///   - bearing: Bearing of user pointer in degrees. Pass `nil` to remove marker from the map.
///   Positive bearing value rotate the marker clockwise, negative - rotate it counterclockwise.
///   - animationDuration: Duration of user pointer moving animation. Pass `nil` to disable animation
///   Default value is `nil` (animation is disabled).
@MainActor final public func setCurrentLocation(
    bearing: Double?,
    animationDuration: Double? = nil
)
```
Где:
* _coordinates_ (`Coordinates?`) - координаты положения пользователя, передача `nil` в качестве значения выключит отображение позиции пользователя
* _bearing_ (`Double?`) - угол, в градусах, направления пользователя, значение 0.0 - направление на север, значение `nil` выключит отображение направления
* _accuracy_ (`Double?`) - погрешность координат в метрах, значение `nil` выключит отображение круга погрешности координат
* _animationDuration_ (`Double?`) - длительность анимации изменения указателя/перемещения в новые координаты, передача `nil` - без анимации.

> Примечание: в сценариях отображения позиции пользователя в реальном времени на карте (например при навигации) не используйте значение длительности анимации в 1 секунду, несмотря на то, что штатный датчик GPS в устройствах Apple работает на частоте в 1Гц. Вместо этого расчитывайте в рантайме время между вызовами от делегата `CoreLocation` и указывайте именно его. Анимация перемещения в таком случае будет непрерывной для пользователя, т.к. фактическое время будет колебаться в диапазоне от 0.9 до 1.2 секунды.

В свойствах `mapView.userPointer` вам будут доступны последние переданные значения
```swift
/// Current accuracy in meters of the user pointer position
@MainActor final public var accuracy: Double? { get }
 
/// Current bearing in degrees of the user pointer
///
/// A positive degrees value indicates that the marker is rotated clockwise relative to the north direction
/// If the value is negative, reverse logic is used.
@MainActor final public var bearing: Double? { get }
 
/// Current coordinates of the user pointer
@MainActor final public var coordinates: MapsNativeSDK.Coordinates? { get }
```

А также общий флаг - отображается ли в данный момент указатель позиции пользователя
```swift
/// Get visibility of the user pointer
@MainActor final public var isVisible: Bool { get }
```

# 11. Управление оверлеями
## Статичные маркеры

В общем случае для добавления на карту статичного маркера (картинки) через код вам потребуется:
* Подготовить саму картинку.
* Добавить картинку в стиль, назначив ей идентификатор.
* Описать структуру данных Marker, назначив идентификатор маркеру и указав id картинки из стиля.
* Добавить маркер на карту.

### Подготовка картинки
Для того, чтобы картинка отображалась пиксель в пиксель, без ресайза и интерполяции, плотность пикселей картинки должна совпадать с плотностью пикселей экрана: 1х, 2х и 3х. Для решения этой задачи в SDK добавлена поддержка `SVG` (**S**calable **V**ector **G**raphics).
```swift
guard let style = mapView.style,
      let overlayURL = Bundle.main.url(forResource: "marker", withExtension: "svg"),
      let overlayData = try? String(contentsOf: overlayURL)
else { return }
do {
     try style.addImage(iconID: "myMarkerImage", svgData: overlayData, scale: UIScreen.main.scale, size: .zero)
     mapView.setStyle(style)
} catch {
     print(error.localizedDescription)
}
```
> Помимо SVG вы также может использовать системный `CGImage` (рекомендуется) или `PNG` в сыром виде.

### Добавление картинки в стиль
В примере использован метод стиля:
```swift
/// Add image to runtime texture for use with `Marker`
/// - Parameters:
///   - iconID: Any ID, use this ID in `Marker.iconID`, multiple markers can use same ID
///   - svgData: SVG source data
///   - scale: Scale for image, if you create image from View screenshot - use scale of Screen
///   - size: size in points for render SVG to custom size, use `.zero` for SVG internal size
public func addImage(iconID: String, svgData: String, scale: CGFloat, size: CGSize = .zero) throws
```
Где:
* _iconID_ (`String`): ID картинки, с помощью которого вы будете указывать ядру SDK какую именно картинку использовать для отображения оверлея.
* _svgData_ (`String`): содержимое .svg файла
* _scale_ (`CGFloat`): какой использовать масштаб для перевода векторной картинки в растровую. В большинстве случаев, когда сама .svg добыта из Figma или аналогичного ПО, подразумевается, что картинка должна быть всегда одинакового размера, независимо от размера экрана телефона. Для такого поведения следует указывать текущий масштаб экрана, доступный через `UIScreen.main.scale`.
* _size_ (`CGSize`): какого размера (в поинтах, не в пикселях!) должна быть создана растровая картинка. Значение по умолчанию `.zero` подразумевает, что будет использован размер, указанный внутри самой .svg картинки.

> Таким образом, меняя значения scale и size вы можете получить все возможные варианты отображения одной и той же картинки.

Для добавления из .png следует использовать:
```swift
/// Add image to runtime texture for use with `Marker`
/// - Parameters:
///   - iconID: Any ID, use this ID in `Marker.iconID`, multiple markers can use same ID
///   - image: Image data
///   - scale: Scale for image, if you create image from View screenshot - use scale of Screen
public func addImage(iconID: String, pngImageData: Data, scale: CGFloat) throws
```
Где:
* _iconID_ (`String`): ID картинки, с помощью которого вы будете указывать ядру SDK какую именно картинку использовать для отображения оверлея.
* _pngImageData_ (`Data`): содержимое .png файла
* _scale_ (`CGFloat`): масштаб .png, выбранный при создании картинки, обычно 1x, 2x или 3x. Если указанный масштаб картинки не совпадает с масштабом экрана - ядро SDK произведет resize под нужный масштаб автоматически. 

Для добавления из CGImage следует использовать:
```swift
/// Add image to runtime texture for use with `Marker`
/// - Parameters:
///   - iconID: Any ID, use this ID in `Marker.iconID`, multiple markers can use same ID
///   - image: Image data
///   - scale: Scale for image, if you create image from View screenshot - use scale of Screen
public func addImage(iconID: String, image: CGImage, scale: CGFloat) throws
```
Где
* _iconID_ (`String`): ID картинки, с помощью которого вы будете указывать ядру SDK какую именно картинку использовать для отображения оверлея.
* _image_ (`CGImage`): bitmap картинки
* _scale_ (`CGFloat`): масштаб bitmap. Если указанный масштаб картинки не совпадает с масштабом экрана - ядро SDK произведет resize под нужный масштаб автоматически. Если `CGImage` извлекается из `UIImage` - масштаб тоже можно извлечь из `UIImage.scale`, а если CGImage был создан через `draw` метод нативного UI элемента - используйте `scale` экрана, как и в случае с SVG

### Создание маркера

Для создания маркера следует использовать структуру `Marker`:
```swift
public struct Marker {
    public let id: UInt32
    public let coordinates: MapsNativeSDK.Coordinates
    public let iconID: String
    public let alignment: MapsNativeSDK.MarkerImageAlignment
    public let zIndex: Int32
 
    public init(id: UInt32, coordinates: MapsNativeSDK.Coordinates, iconID: String, alignment: MapsNativeSDK.MarkerImageAlignment = .center, zIndex: Int32 = 0)
}
```
Где:
* _id_ (`UInt32`): идентификатор маркера, с помощь которого вы сможете понимать, на какой маркер нажал пользователь в методе делегата `func mapView(_: MapView, didReceiveEvent event: MapEvent)` при получении события `.markerDidSelect`
* _coordinates_ (`Coordinates`): GPS координаты точки, в которую необходимо закрепить маркер
* _iconID_ (`String`): идентификатор картинки, добавленной в стиль в предыдущем пункте
* _alignment_ (`MarkerImageAlignment`): параметры выравнивания картинки относительно GPS точки. Доступны как стандартные варианты всех углов и центра, так и смещение относительно заданного якоря:
```swift
let marker = Marker(
    id: ...,
    coordinates: ...,
    iconID: ...,
    alignment: .bottomRight.offset(x: 30, y: 20)
)
 
let another = Marker(
    id: ...,
    coordinates: ...,
    iconID: ...,
    alignment: MarkerImageAlignment(anchor: .center, offset: CGPoint(x: -10, y: -20))
)
```
Значение по умолчанию: `.center` (без смещения)
* _zIndex_ (`Int32`): По умолчанию 0, индекс глубины. С его помощью вы можете регулировать какой маркер окажется выше всех остальных при перекрытии на малых значениях зума.


### Добавление маркера на карту
Таким образом, создав необходимые экземпляры маркеров, вам необходимо вызвать метод `mapView.overlay.addMarker(_:)` для каждого из них.
```swift
/// Add marker
///
/// Markers use Metal functions and atlases.
@MainActor final public func addMarker(_ marker: MapsNativeSDK.Marker)
```
```swift
for marker in markers {
    let marker = Marker(
        id: UInt32(marker.id),
        coordinates: Coordinates(lng: marker.lon, lat: marker.lat),
        iconID: "base_marker"
    )
    mapView.overlay.addMarker(nativeMarker)
}
```
> ВАЖНО: если необходимо добавить большое количество маркеров, то, с точки зрения их появления на карте, предпочтительнее будет сначала добавить маркеры и только после этого обновить стиль с картинкой для них, т.к. в таком случае на экране они все появятся одновременно. Иначе возможно визуальное наблюдение как они добавляются, в зависимости от количества и производительности, заряда батареи и нагрева телефона в момент времени.

# 12. Стиль

Стиль — это документ, который определяет внешний вид карты: какие данные рисовать, порядок их рисования и как стилизовать данные при их рисовании. 

Документ стиля — это объект JSON с определенным корневым уровнем и вложенными свойствами.

В качестве схемы мы используем спецификацию стиля от [MapLibre](https://maplibre.org/maplibre-style-spec/) \
Список реализованных фич спецификации предоставляется по запросу.

SDK предоставляет несколько предустановленных стилей:
<table>
<tr>
<th>Основной светлый (.main)</th>
<th>Основной тёмный (.dark)</th>
<th>Упрощенный светлый (.simple)</th>
<th>Упрощенный темный (.simpleDark)</th>
</tr>
<tr>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/c905910e-c138-42ac-97fe-f4790c81b025"></td>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/d078c013-ae06-4bdd-97e6-00dc6f03b87f"></td>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/cd83d19e-506e-48f4-a694-b57e4b99475b"></td>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/d28bceb6-c85d-4dc5-bb5b-44eb092dc7bf"></td>
</tr>
<tr>
<th>Навигационный светлый (.navigationMain)</th>
<th>Навигационный темный (.navigationDark)</th>
<th>Светло-серый (.grayLight)</th>
<th>Пустой (let style = MapStyle())</th>
</tr>
<tr>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/c5034fb6-cb5a-4a4d-a7c4-cedbbccbe52b"></td>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/f58eaa55-c6a9-41df-bb2d-f4642bc0b6be"></td>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/b21f1ba9-7577-43de-b42d-b71316b51f0d"></td>
<td><img width="300" alt="image" src="https://github.com/user-attachments/assets/42727111-e3a2-4e51-9694-5116f242b976"></td>
</tr>
</table>

Все они (за исключением пустого) отличаются в деталях: в навигационных ярче дороги, в основных больше POI на низких зумах, простые и серый для размещения собственных гео объектов на карте, чтобы основной акцент был на них.

За выбор предустановленного стиля отвечает enum `MapPredefinedStyle`, значения которого вы можете передать в конфигурацию MapView c помощью инициализатора
```swift
   /// Map configuration with predefined style
   ///
   /// - Parameters:
   ///     - center: Coordinates of map's center
   ///     - zoom: Initial zoom
   ///     - predefinedStyle: Predefined style for map
   ///     - selectFeatures: Enabling or disabling features (points of interests) selection
   ///     - markersOverlap: Control overlap between markers and features
   ///     - cameraMode: Mode of camera.
   public init(
       center: MapsNativeSDK.Coordinates,
       zoom: Double, predefinedStyle
       predefinedStyle: MapsNativeSDK.MapPredefinedStyle,
       selectFeatures: MapsNativeSDK.FeaturesSelectionMode = .none,
       locale: String = "ru",
       markersOverlap: MapsNativeSDK.MarkersOverlapMode = .enabled,
       cameraMode: MapsNativeSDK.MapConfiguration.CameraMode = .perspective
   )
```
в параметре `predefinedStyle`
```
let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, predefinedStyle: .grayLight)
mapView = MapView(configuration: config)
mapView.delegate = self
```

Для runtime создания своего собственного стиля следует создать пустой стиль:
```swift
let style = MapStyle()
```
Наполнить его источниками и слоями
```swift
let geoJSON = """
{
  "type": "FeatureCollection",
  "features": [ ... ]
}
"""
let source = try MapDataSource(id: "myDataSource", json: geojson, receiveTapEvents: false)
let layer = try MapLayer(id: "myLayer", sourceID: "myDataSource", paint: LinePaintProperties(), layout: LayoutProperties())
 
try style.addSource(source)
try style.addLayer(layer)
```
После чего передать в MapView в качестве начальной конфигурации
```swift
let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, style: style)
mapView = MapView(configuration: config)
mapView.delegate = self
```
Либо переключить экземпляр `MapView` на новый стиль
```swift
mapView.setStyle(style)
```
Для использования заранее заготовленного собственно стиля следует передать его в сыром виде (`String`) в конфигурацию:
```swift
let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, customStyle: <String>)
mapView = MapView(configuration: config)
mapView.delegate = self
```
Либо переключить экземпляр `MapView` на новый стиль
```swift
Task {
    let style = try await MapStyle(json: <String>)
    await mapView.setStyle(style)
}
```
Дополнительно доступна возможность загрузки `JSON` из файловой системы по `URL`
```swift
Task {
    guard let url = Bundle.main.url(forResource: "mystyle", withExtension: "json") else { return }
    let style = try await MapStyle(url: url)
    await mapView.setStyle(style)
}
```
Поскольку изначально стиль - это текст, а в любом тексте возможны ошибки и опечатки, инициализаторы `MapStyle`, `MapDataSource` и `MapLayer` могут вернуть ошибку и причину её возникновения.
```swift
public enum MapError : Error, CustomStringConvertible, LocalizedError {
    case invalidArgument(message: String)
    case invalidState(message: String)
    case invalidStyle(message: String)
    case invalidSource(message: String)
    case invalidLayer(message: String)
    case cancelled(message: String)
    case currentPositionNotSet
}
```

# 13. Управление стилями
SDK предоставляет следующие API для управления стилями:

## Создание источника
Работа с источником начинается с создания экземпляра класса `MapDataSource` c помощью одного из трех инициализаторов:
```swift
public init(id: String, json: String, receiveTapEvents: Bool) throws
```
Где:
* _id_ (`String`): уникальный идентификатор источника
* _json_ (`String`): GeoJSON в виде строки
* _receiveTapEvents_ (`Bool`): флаг необходимости обработки тапов по геометрии переданного GeoJSON

```swift
public init(id: String, jsonData: Data, receiveTapEvents: Bool) throws
```
Где:
* _id_ (`String`): уникальный идентификатор источника
* _json_ (`Data`): GeoJSON в виде последовательность сырых байт.
* _receiveTapEvents_ (`Bool`): флаг необходимости обработки тапов по геометрии переданного GeoJSON

```swift
public init(id: String, encodedString: String, receiveTapEvents: Bool) throws
```
Где:
* _id_ (`String`): уникальный идентификатор источника
* _encodedString_ (`String`): Строка в формате закодированной ломаной линии [Google](https://developers.google.com/maps/documentation/utilities/polylinealgorithm?hl=ru)
* _receiveTapEvents_ (`Bool`): флаг необходимости обработки тапов по геометрии переданной ломаной.

> Инициализаторы могут вернуть ошибку MapError.invalidSource c указанием подробностей возникновения ошибки.

## Обновление данных источника
Обновление данных в источнике предусмотрено для ситуаций, когда необходимо обновить отображаемую геометрию на карте. Например, подрезать маршрут при движении по нему, без необходимости удалять источник из стиля. Это повлечет за собой каскадное удаление всех слоев, указывающих на данный источник, и добавление заново источника и всех слоев.

Для обновления данных в формате GeoJSON используйте метод экземпляра `MapDataSource`
```swift
final public func setGeoJSON(_ geoJSON: String)
```
Для обновления данных в формате кодированной ломаной линии
```swift
final public func setEncodedPolyline(_ polyline: String)
```

## Создание слоя

Слой описывает, как именно отображать геометрию источника. У каждого источника может быть несколько слоев. \
Для создания слоя вы можете воспользоваться двумя подходами: создание из заранее заготовленного JSON 
```swift
final public class MapLayer : Identifiable {
    public init(json: String) throws
    ...
}
```
так и собрать его в рантайме с помощью
```swift
final public class MapLayer : Identifiable {
    ...
    public init(
        id: String,
        sourceID: String,
        paint: any MapsNativeSDK.PaintProperties,
        layout: MapsNativeSDK.LayoutProperties = .default
    ) throws
    ...
}
```
Где:
* _id_ (`String`): Уникальный идентификатор слоя
* _sourceID_ (`String`): Уникальный идентификатор источника, к которому будет применен данный слой
* _paint_ (`any PaintProperties`): Параметры линии или заполнения (см. ниже)
* _layout_ (`LayoutProperties`): Дополнительные параметры, общие как для линии, так и для заполнения.

### PaintProperties
Протокол для параметров линии или заполнения.
```swift
public protocol PaintProperties {
    var type: MapsNativeSDK.RenderingType { get }
}
```

Ему соответствуют:
```swift
public struct LinePaintProperties : MapsNativeSDK.PaintProperties {
    public let lineColor: MapsNativeSDK.PaintColor
    public let lineWidth: Double
    public let lineOpacity: MapsNativeSDK.PaintOpacity
    public let dashes: MapsNativeSDK.LineDashes?
 
    public init(
        lineColor: MapsNativeSDK.PaintColor = .hexcolor,
        lineWidth: Double = 1.0,
        lineOpacity: MapsNativeSDK.PaintOpacity = .value(1.0),
        dashes: MapsNativeSDK.LineDashes? = nil
    )
}
```
Где:
* _lineColor_ (`PaintColor`): цвет линии
* _lineWidth_ (`Double`): ширина линии в поинтах
* _lineOpacity_ (`Double`): прозрачность линии  в процентах (0.0 ... 1.0)
* _dashes_ (`LineDashes?`): параметры шаблона штриховки линии

А так же
```swift
public struct FillPaintProperties : MapsNativeSDK.PaintProperties {
    public let fillColor: MapsNativeSDK.PaintColor
    public let fillOpacity: MapsNativeSDK.PaintOpacity
 
    public init(
        fillColor: MapsNativeSDK.PaintColor = .hexcolor,
        fillOpacity: MapsNativeSDK.PaintOpacity = .value(1.0)
    )
}
```
Где:
* _fillColor_ (`PaintColor`): цвет заливки
* _fillOpacity_ (`Double`): прозрачность заливки  в процентах (0.0 ... 1.0)

Вспомогательные типы этих сущностей:
### PaintColor
```swift
public enum PaintColor {
    case uiColor(UIColor)
    case source(propertiesField: String)
    case hex(String)
 
    public static let hexcolor = PaintColor.source(propertiesField: "hexcolor")
}
```
В качестве источника данных для цвета линии вам доступны:
1. Платформенный `UIColor`, обратите внимание, что `dynamicProvider` поддерживается, но не применяется автоматически при смене цветовой схемы устройства.
2. `source(propertiesField: String)`: вы можете задать цвет в свойствах ( `properties` ) источника ( GeoJSON ). Ключи блока properties схемой GeoJSON не регламентированы, поэтому вам нужно указать по какому именно ключу искать значение цвета. Поддерживается запись в hex и hsl форматах.
3. `hex(String)`: цвет в hex формате, вида `#RRGGBBAA`, где каждый канал имеет значение от 00 до FF
4. `hexcolor` (Свойство типа): предустановленный вариант поиска цвета в источнике по ключу `hexcolor`

### PaintOpacity
```swift
public enum PaintOpacity: Encodable, Sendable {
    case value(Double)
    case source(propertiesField: String)
 
    public static let opacity = PaintOpacity.source(propertiesField: "opacity")
}
```
В качестве источника данных прозрачности линии вам доступны:
1. `value(Double)`: прямое указание значения в процентах (0.0 ... 1.0)
2. `source(propertiesField: String)`: указание ключа в свойствах ( `properties` ) источника ( GeoJSON ). Значение должно быть указано в диапазоне от 0.0 до 1.0 включительно.
3. `opacity` (Свойство типа): предустановленный вариант поиска цвета в источнике по ключу `opacity`

### LineDashes
```swift
public struct LineDashes: Encodable {
    public let dash: Double
    public let gap: Double
 
    public init(dash: Double, gap: Double)
}
```
Настройки шаблона штриховки для линии, где:
* _dash_ (`Double`): длина штриха, относительно ширины линии
* _gap_ (`Double`): длина проблема, относительно ширины линии
> Для указания верного значения длины штриха и пробела разделите желаемую длину штриха или пробела на ширину линии и укажите это значение.

### LayoutProperties
```swift
public struct LayoutProperties {
 
    public enum LineCap {
        case butt
        case round
        case square
    }
 
    public enum LineJoin {
        case bevel
        case round
        case miter
    }
 
    public enum Visibility {
        case visible
        case none
    }
 
    public let lineCap: MapsNativeSDK.LayoutProperties.LineCap
    public let lineJoin: MapsNativeSDK.LayoutProperties.LineJoin
    public let lineMiterLimit: Double?
    public let lineRoundLimit: Double?
    public let lineSortKey: Double?
    public let visibility: MapsNativeSDK.LayoutProperties.Visibility
 
    public init(
        lineCap: MapsNativeSDK.LayoutProperties.LineCap = .butt,
        lineJoin: MapsNativeSDK.LayoutProperties.LineJoin = .miter,
        lineMiterLimit: Double? = nil,
        lineRoundLimit: Double? = nil,
        lineSortKey: Double? = nil,
        visibility: MapsNativeSDK.LayoutProperties.Visibility = .visible
    )
 
    public static let `default`: MapsNativeSDK.LayoutProperties
}
```
Где:
* _lineCap_ (`LayoutProperties.LineCap`): Варианты окончания линии: `butt`  - квадратная точно на конце линии, `round` - закругленная  с радиусом за пределами линии, но центром строго на конце линии, `square` - квадратная, за пределами линии, строго на половину ширины линии.
* _lineJoin_ (`LayoutProperties.LineJoin`): Варианты соединения линий: `bevel` - прямоугольное соединение, за конечной точкой, на расстоянии половины ширины линии; `round` - закругленное соединение, за конечной точной, радиусом в половину ширины линии и центром на конце линии; `miter` - остроугольное соединение, рисуется с внешними стронами за конечной точкой до момента встречи двух линий
* _lineMiterLimit_ (`Double?`): используется только если `lineJoin == .miter` , для автоматического преобразования из `.miter` в `.bevel` 
* _lineRoundLimit_ (`Double?`): используется только если `lineJoin == .round` , для автоматического преобразования из `.round` в `.miter` 
* _lineSortKey_ (`Double?`): используется для переопределения zIndex
* _visibility_ (`LayoutProperties.Visibility`): установка начальной видимости слоя, `.visible` - отображается, `.none`  - не отображается.

> `default` (Свойство типа): аналогичен .init(), но статичен

## Скрытие слоя
Без удаления и пересоздания слоя вам доступно обновление видимости слоя:
```swift
final public class MapLayer {
    ...
    final public var isVisible: Bool
    ...
}
```
через свойство `isVisible`  вы можете как запросить у ядра информацию о видимости, так и установить новое значение параметра видимости.
Если ваш сценарий подразумевает изменение правил отрисовки в зависимости от действий пользователя, то оптимальным решением будет предварительное создание всех возможных слоев и изменение их видимости в зависимости от состояния сценария.
Пример:
```swift
guard let currentStyle = mapView.style else { return }
style.layer(by: "lightLayerID")?.isVisible = false
style.layer(by: "darkLayerID")?.isVisible = true
mapView.setStyle(currentStyle)
```

## Удаление слоя
В общем случае вам вряд ли потребуется точечное удаление слоев из стиля, т.к. удаление источника вызывает каскадное удаление всех связанных с ним слоев, однако в ядре предусмотрена такая функциональность:
```swift
/// Remove layer from style
///
/// - Parameter _: Layer, that will be removed
public func removeLayer(_ layer: MapsNativeSDK.MapLayer)
```
Где:
* _layer_ (`MapLayer`): Экземпляр слоя.

## Получение списка всех слоев
Доступно через свойство `layers` стиля:
```swift
/// Layers of style
public var layers: [MapsNativeSDK.MapLayer] { get }
```

## Поиск слоя по идентификатору
```swift
/// Load layer with given ID
///
/// - Parameter at: ID of source, that will be removed
public func layer(by id: String) -> MapsNativeSDK.MapLayer?
```
Где:
* _id_ (`String`): тот идентификатор, который вы указали в поле `id` при создании слоя кодом, или в заранее заготовленном JSON


## Получение слоя по индексу
```swift
/// Load layer with given index in layers array
///
/// - Parameter at: ID of source, that will be removed
public func layer(at index: Int) -> MapsNativeSDK.MapLayer?
```
Где:
* _index_ (`Int`): индекс экземпляра, соответствующий индексу в свойстве `layers`  стиля.

## Вставка слоя перед другим слоем по индексу
```swift
/// Add layer to style to the given position
///
/// - Parameter _: Layer, that will be added
/// - Parameter at: Position to add layer
public func insertLayer(_ layer: MapsNativeSDK.MapLayer, at index: Int) throws
```
Где:
* _layer_ (`MapLayer`): Экземпляр слоя
* _index_ (`Int`): индекс того слоя, перед которым необходимо установить новый слой.

## Вставка слоя перед другим слоев по идентификатору
```swift
/// Add layer to style before given layer
///
/// - Parameter _: Layer, that will be added
/// - Parameter before: Id of the layer before which to add layer
public func insertLayer(_ layer: MapsNativeSDK.MapLayer, before layerId: String) throws
```
Где:
* _layer_ (`MapLayer`): Экземпляр слоя
* _layerId_ (`String`): Идентификатор того слоя, перед которым необходимо установить новый.

## Удаление источников
Обратите внимание, что один и тот же слой не может быть переиспользован для разных источников, в виду необходимости явного указания, к какому источнику он относится. В связи с этим удаление источника из стиля вызывает каскадное удаление всех связанных с ним слоев.
```swift
/// Remove source from style
///
/// - Parameter _: Source, that will be removed
public func removeSource(_ source: MapsNativeSDK.MapDataSource)
 
/// Remove source from style by id
///
/// - Parameter by: ID of source, that will be removed
public func removeSource(by id: String)
```
По аналогии с API слоев вам доступно удаление источника как через передачу экземпляра источника, так и через передачу идентификатора источника.

## Получение списка всех источников
доступно через свойство `sources` стиля:
```swift
/// Sources of style
public var sources: [MapsNativeSDK.MapDataSource] { get }
```

## Получение источника по индексу
```swift
/// Source with given index in sources array
///
/// - Parameter at: Index of source, that will be loaded
public func source(at index: Int) -> MapsNativeSDK.MapDataSource?
```
Где:
* _index_ (`Int`): индекс экземпляра, соответствующий индексу в свойстве sources  стиля.

## Поиск источника по идентификатору
```swift
/// Source with given ID
///
/// - Parameter by: ID of source, that will be loaded
public func source(by id: String) -> MapsNativeSDK.MapDataSource?
```
Где:
* _id_ (`String`): тот идентификатор, который вы указали в поле `id` при создании слоя кодом, или в заранее заготовленном JSON.

## Добавление слоев и источников в стиль
```swift
/// Add source to style
///
/// - Parameter _: Source, that will be added
public func addSource(_ source: MapsNativeSDK.MapDataSource) throws
 
/// Add layer to style
///
/// - Parameter _: Layer, that will be added
public func addLayer(_ layer: MapsNativeSDK.MapLayer) throws
 
/// Add sources and layers to style
///
/// - Parameter _: Sources, that will be added
/// - Parameter andLayers: Layer, that will be added
public func addSources(_ sources: [MapsNativeSDK.MapDataSource], andLayers layers: [MapsNativeSDK.MapLayer]) throws
```
Используйте методы стиля `addSource` и `addLayer` для точечного добавления источника или слоя, а `addSources(_: andLayers:)` в случаях массового добавления слоев и/или источников.

## Добавление одиночных картинок
Добавление картинок в стиль необходимо для использования маркеров в целях уменьшения потребления памяти и снижения нагрузки на GPU.
Подробно об этом вы можете прочитать в разделе [[управление оверлеями|https://github.com/maps-mailru/vk-maps-distribution/wiki/VK-Maps-SDK-(iOS)#11-управление-оверлеями]]

## Удаление одиночных картинок
```swift
/// Remove image from runtime texture
/// - Parameter iconID: Any ID, that used in `Marker.iconID`
public func removeImage(iconID: String)
```
Где:
* _iconID_ (`String`): идентификатор, который вы указывали при добавлении картинки

## Добавление атласа картинок

Атлас представляет из себя текстуру, максимальный размер которой может быть 4096х4096 пикселей, в которой картинки упакованы каким-либо [алгоритмом](https://habr.com/ru/articles/136225/), например maxrects.
К текстуре в обязательном порядке должен быть приложен манифест, в котором будут перечислены все идентификаторы, содержащихся в текстуре картинок, а также их координаты ( `x` , `y` ), размеры ( `width` , `height` ) и масштаб ( `pixelRatio` )

Пример манифеста:
```json
{
    "poi": {
        "width": 32, // in pixels
        "height": 32, // in pixels
        "x": 0, // in pixels
        "y": 0, // in pixels
        "pixelRatio": 1 // integer
    }
}
```

Для установки атласа воспользуйтесь методом `setSprite`
```swift
/**
         Append or replace to style a new sprite.\
         A sprite's image file is a PNG image containing the sprite data.
     
         - Attention: The maximum size of a sprite is 4096×4096 pixels.
         - Parameters:
         - data: Data type container
         - metaData: A sprite's index file is a JSON document containing a description of each image contained in the sprite. The content of this file must be a JSON object whose keys form identifiers to be used as the values of the above style properties, and whose values are objects describing the dimensions (width and height properties) and pixel ratio (pixelRatio) of each individual image and its location within the sprite (x and y).
         - key: Any sprite ID
  
*/
public func setSprite(data: Data, metaData: String, key: String) throws
```
Где:
* _data_ (`Data`):  сырые байты текстуры в формате png
* _metaData_ (`String`): манифест (JSON)
* _key_ (`String`): идентификатор атласа

## Удаление атласа картинок

Для удаления атласа из памяти воспользуйтесь методом `removeSprite`
```swift
/// Destroy sprite from memory
/// - Parameter key: Any sprite ID
public func removeSprite(key: String) throws
```
> Обратите внимание: все, что вы добавите в стиль, хранится в этом стиле. При смене стиля (например, на предустановленный темный) вам будет необходимо добавить все заново в новый стиль перед его фактической установкой через `setStyle`.

# 14. Дополнительные возможности

## Синхронизация перерисовки карты с вашим UI
Бывают редкие случаи, когда необходимо, отключив все анимации в карте, сделать так, что каждый новый кадр на карте обновлялся синхронно с вашим UI. Например, пользователю необходимо максимально эффективно тратить заряд батареи телефона.
Для этих целей вы можете воспользоваться методом `setPresentWithTransactionIfNotSupports(_:)`
```swift
/// If MTLDevice supports features of a specific family, the
/// presentWithTransactions feature will not be enabled
@MainActor final public func setPresentWithTransactionIfNotSupports(gpuFamily: MTLGPUFamily)
```
Где:
* _gpuFamily_ (`MTLGPUFamily`): семейство фич GPU, https://developer.apple.com/documentation/metal/mtlgpufamily
> **Обратите внимание**: вам нужно указать минимально необходимое семейство, относительно моделей SoC Apple, так например указав .apple4 в качестве семейства синхронизация включится на устройствах с A7, A8, A9 и A10

## Выделение и снятие выделения встроенных в карту POI
Помимо автоматического выделения, которое можно запросить через `MapConfiguration` установив в свойство `selectFeatures` значения `.all` либо `.drawSelection `, вы можете сообщить ядру необходимость выделения встроенного POI через метод `selectMapFeature(refID:)` 
```swift
/// Selecting a feature, the same as if it were selected by touching it \
/// when the setting `MapConfiguration.selectFeatures` \
/// equals  to `.all` or `.drawSelection`
@MainActor final public func selectMapFeature(refId: String)
```
Где:
* _refId_ (`String`): идентификатор POI, узнать который можно либо из события `MapEvent.mapFeatureDidSelect` метода делегата `mapView(_: MapView, didReceiveEvent event: MapEvent)` по нажатию на POI, либо воспользовавшись конечными точками `/api/search`  и `/api/places` нашего серверного Web API

> **Обратите внимание**: выделить можно только один элемент в момент времени, отправка последовательности выделит последний refID в последовательности.

Для снятия выделения используйте
```swift
/// Remove selection from map feature, selected by touch \
/// if `MapConfiguration.selectFeatures` equals  \
/// to `.all` or `.drawSelection`,\
/// or by call `func selectMapFeature(refId: String)`
@MainActor final public func deselectMapFeature()
```
