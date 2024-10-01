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