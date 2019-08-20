Модуль для работы с **PlayFab** посредством **AppStore**.

## Установка
* Выполнить шаги для установки [**Creobit.Backend.PlayFab**](https://github.com/Creobit-Ltd/Creobit.Backend#creobitbackendplayfab);
* Выполнить шаги для установки [**UnityIAP**](https://docs.unity3d.com/Manual/UnityIAPSettingUp.html);
* Добавить директиву препроцессора **CREOBIT_BACKEND_APPSTORE**.

## Инициализация
```csharp
var playFabStore = new PlayFabStore(catalogVersion: null, storeId: null)
{
    CurrencyMap = new List<(string CurrencyId, string VirtualCurrency)>
    {
        ( "Money", "RM" ),
        ( "Coins", "CC" )
    },
    ProductMap = new List<(string ProductId, string ItemId)>
    {
        ("AppBox", "PlayFabBox"),
        ("AppKey", "PlayFabKey")
    }
};

var appStorePlayFabStore = new AppStorePlayFabStore(playFabStore)
{
    ProductMap = new List<(string ProductId, ProductType ProductType)>
    {
        ("GooglePlayBox", ProductType.Consumable),
        ("GooglePlayKey", ProductType.Consumable)
    }
};
```