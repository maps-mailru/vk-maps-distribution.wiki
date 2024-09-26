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