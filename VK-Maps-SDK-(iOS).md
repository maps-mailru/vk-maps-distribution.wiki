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
