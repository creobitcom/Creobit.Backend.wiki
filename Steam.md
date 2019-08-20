Модуль для работы со **Steam**.

## Установка
* Импортировать пакет **[Assets/Creobit/Backend/Steam/Packages/Facepunch.Steamworks.unitypackage](https://github.com/Creobit-Ltd/Creobit.Backend/blob/master/Steam/Packages/Facepunch.Steamworks.unitypackage)** и выполнить [шаги для установки](https://github.com/Facepunch/Facepunch.Steamworks);
* Добавить директиву препроцессора **CREOBIT_BACKEND_STEAM**.

## Инициализация
```csharp
var steamAuth = new SteamAuth(appId: 0);
var steamUser = new SteamUser();
```

## Основные интерфейсы

### ISteamAuth
Интерфейс аутентификации.

```csharp
// Получить идентификатор приложения.
uint AppId { get; }

// Создать код для авторизации.
string CreateAuthSessionTicket();

// Уничтожить код для авторизации.
void DestroyAuthSessionTicket(string authSessionTicket);
```