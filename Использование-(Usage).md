# Использование библиотеки `NewsLetterSubscriptionLibrary`

Библиотека `NewsLetterSubscriptionLibrary` предназначена для управления подписками на рассылку. Она предоставляет функциональность добавления, обновления, деактивации и поиска подписчиков по различным критериям.

## Подключение библиотеки

Добавьте ссылку на сборку `NewsLetterSubscriptionLibrary.dll` в ваш проект:

```csharp
using NewsLetterSubscriptionLibrary;
```

## Основные типы

### Subscriber

Структура, описывающая подписчика:

```csharp
public struct Subscriber
{
    public int Id { get; set; }
    public string Email { get; set; }
    public bool IsActive { get; set; }
    public DateTime SubscriptionDate { get; set; }
    public string Preferences { get; set; }
}
```

### SubscriptionManager

Класс, реализующий логику управления подписками.

## Примеры использования

### Создание менеджера подписок

```csharp
SubscriptionManager manager = new SubscriptionManager();
```

### Добавление подписчика

```csharp
manager.Subscribe("user@example.com", "Tech,News");
```

### Обновление данных подписчика

```csharp
manager.UpdateSubscription(1, "newmail@example.com", "Science");
```

### Отписка пользователя

```csharp
manager.Unsubscribe(1);
```

### Получение подписчика по ID

```csharp
Subscriber? sub = manager.GetSubscriptionById(1);
if (sub.HasValue)
{
    Console.WriteLine(sub.Value.Email);
}
```

### Получение всех подписчиков

```csharp
List<Subscriber> all = manager.GetAllSubscribers();
```

### Фильтрация подписчиков по статусу

```csharp
List<Subscriber> activeSubscribers = manager.GetSubscribersByStatus(true);
```

### Поиск по дате подписки

```csharp
List<Subscriber> byDate = manager.GetSubscribersByDate(DateTime.Today);
```

### Поиск по предпочтениям

```csharp
List<Subscriber> withPreference = manager.GetSubscribersByPreferences("Tech");
```

### Количество всех подписчиков

```csharp
int count = manager.GetSubscriberCount();
```
