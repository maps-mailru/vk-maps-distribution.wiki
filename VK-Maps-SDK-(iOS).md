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
```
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
```
import MapsNativeSDK
```
и сделайте вызов
```
MapsSDKConfigurator.setup(apiKey: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
```
указав API_KEY, полученный согласно [[инструкции|https://github.com/maps-mailru/vk-maps-distribution/wiki/VK-Maps-SDK-(iOS)#1-получение-доступа]], где `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` пример того как может выглядеть ваш ключ (**не является реальным ключем доступа**).

**ВАЖНО**: повторный вызов метода setup не приведет к переконфигурированию SDK!

Указанный выше пример является минимально необходимым, но не исчерпывающим все возможные настройки.\
Для получения подробных сведений изучите [[страницу расширенных настроек|https://github.com/maps-mailru/vk-maps-distribution/wiki/VK-Maps-SDK-(iOS)#4-расширенные-настройки-конфигурации-sdk]].
2. **Необязательно**.
Существует возможность получения отладочной информации от ядра SDK.
Для этого импортируйте модули **CoreBridge** и **CoreSwiftBridge**:
```
import CoreSwiftBridge
import CoreBridge
```
Создайте class или actor, в котором реализуйте требования протокола CoreNativeLoggerDelegate, вида:
```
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
```
CoreNativeLogger.default.delegate = MapsSDKLoggerDelegate.shared
```
после чего настройте желаемый уровень сообщений, используя метод `setLevel(level:)`
```
CoreNativeLogger.default.setLevel(level: .warning)
```

**ВАЖНО**:
Обратите внимание на использование отдельной очереди в примере реализации протокола `CoreNativeLoggerDelegate`. При указании уровня логирования `.trace` без использования отдельного потока главный поток будет перегружен обращениями к операционной системе на вывод сообщения в консоль!

# 4. Расширенные настройки конфигурации SDK
Рассмотрим подробно все параметры, которые возможно указать при начальном конфигурировании SDK.
```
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
```
@MainActor
init(
    frame: CGRect = .zero,
    configuration: MapConfiguration,
    delegate: (any MapViewDelegate)? = nil
)
```
**ВАЖНО**: совместимость с Swift 6 не гарантируется, но будет добавлена позже.

Рассмотрим простой пример на базе `SwiftUI`:
```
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
```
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
```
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
```
func onAppear() {
        let config = MapConfiguration(center: Coordinates(lng: 0, lat: 40), zoom: 10, predefinedStyle: .main)
        mapView = MapView(configuration: config)
        mapView?.delegate = self
    }
```

Однако обработка событий делегата неудобна с точки зрения реакции на возможную проблему в моменте, поэтому попробуем усовершенствовать пример создания экземпляра карты:
```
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
```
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
```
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

