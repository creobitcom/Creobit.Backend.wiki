Модуль для работы с **GooglePlay**.

## Установка
* Импортировать пакет **[Assets/Creobit/Backend/GooglePlay/Packages/GooglePlayGamesPlugin-0.9.64.unitypackage](https://github.com/Creobit-Ltd/Creobit.Backend/blob/master/GooglePlay/Packages/GooglePlayGamesPlugin-0.9.64.unitypackage)** и выполнить [шаги для установки](https://github.com/playgameservices/play-games-plugin-for-unity);
* Импортировать пакет **[Assets/Creobit/Backend/GooglePlay/Packages/Injection.unitypackage](https://github.com/Creobit-Ltd/Creobit.Backend/blob/master/GooglePlay/Packages/Injection.unitypackage)**;
* Добавить директиву препроцессора **CREOBIT_BACKEND_GOOGLEPLAY**.

## Инициализация
```csharp
var googlePlayAuth = new GooglePlayAuth();
var googlePlayUser = new GooglePlayUser();
```

## Основные интерфейсы

### IGooglePlayAuth
Интерфейс аутентификации.

```csharp
// Получить код для авторизации.
void GetServerAuthCode(Action<string> onComplete, Action onFailure);
```