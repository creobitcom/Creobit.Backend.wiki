# Creobit.Backend.CustomPlayFab
Модуль для работы с **PlayFab** посредством **CustomId**.

## Установка
* Выполнить шаги для установки [**Creobit.Backend.PlayFab**](https://github.com/Creobit-Ltd/Creobit.Backend#creobitbackendplayfab).

## Инициализация
```csharp
var playFabAuth = new PlayFabAuth(titleId: "");
var playFabLink = new PlayFabLink();

var customPlayFabAuth = new CustomPlayFabAuth(playFabAuth, customId: "");
var customPlayFabLink = new CustomPlayFabLink(playFabLink, customPlayFabAuth);
```