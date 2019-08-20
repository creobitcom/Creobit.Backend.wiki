Модуль для работы с **PlayFab** посредством **Android**.

## Установка
* Выполнить шаги для установки [**Creobit.Backend.PlayFab**](https://github.com/Creobit-Ltd/Creobit.Backend#creobitbackendplayfab);
* Добавить директиву препроцессора **CREOBIT_BACKEND_ANDROID**.

## Инициализация
```csharp
var playFabAuth = new PlayFabAuth(titleId: "");
var playFabLink = new PlayFabLink();

var androidPlayFabAuth = new AndroidPlayFabAuth(playFabAuth);
var androidPlayFabLink = new AndroidPlayFabLink(playFabLink, androidPlayFabAuth);
```