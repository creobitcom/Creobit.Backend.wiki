Модуль для работы с **PlayFab** посредством **iOS**.

## Установка
* Выполнить шаги для установки [**Creobit.Backend.PlayFab**](https://github.com/Creobit-Ltd/Creobit.Backend#creobitbackendplayfab);
* Добавить директиву препроцессора **CREOBIT_BACKEND_IOS**.

## Инициализация
```csharp
var playFabAuth = new PlayFabAuth(titleId: "");
var playFabLink = new PlayFabLink();

var iosPlayFabAuth = new IosPlayFabAuth(playFabAuth);
var iosPlayFabLink = new IosPlayFabLink(playFabLink, iosPlayFabAuth);
```