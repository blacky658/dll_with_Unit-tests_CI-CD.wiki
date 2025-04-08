# Использование библиотеки `procents_operations`

Библиотека `procents_operations` предоставляет базовые методы для работы с процентами. Она может быть полезна для вычислений в финансовых или математических задачах.

## Подключение библиотеки

Добавьте ссылку на сборку `procents_operations.dll` в ваш проект:

```csharp
using procents_operations;# Использование библиотеки `procents_operations`

Библиотека `procents_operations` предоставляет базовые методы для работы с процентами. Она может быть полезна для вычислений в финансовых или математических задачах.

## Подключение библиотеки

Добавьте ссылку на сборку `procents_operations.dll` в ваш проект:

```csharp
using procents_operations;
```

## Основной класс

### Class1

Класс содержит два статических метода для работы с процентами:

```csharp
public class Class1
{
    public static double PercentageOfTheNumber(double number, double percent)
    {
        return number * (percent / 100);
    }

    public static double FindTheOriginalNumber(double number, double percent)
    {
        return (number / (percent / 100));
    }
}
```

## Примеры использования

### Получение процента от числа

```csharp
double result = Class1.PercentageOfTheNumber(200, 15);
// result = 30
```

### Нахождение исходного числа по проценту

```csharp
double original = Class1.FindTheOriginalNumber(30, 15);
// original = 200
```

---

Методы являются статическими, поэтому их можно вызывать напрямую без создания экземпляра класса.

```

## Основной класс

### Class1

Класс содержит два статических метода для работы с процентами:

```csharp
public class Class1
{
    public static double PercentageOfTheNumber(double number, double percent)
    {
        return number * (percent / 100);
    }

    public static double FindTheOriginalNumber(double number, double percent)
    {
        return (number / (percent / 100));
    }
}
```

## Примеры использования

### Получение процента от числа

```csharp
double result = Class1.PercentageOfTheNumber(200, 15);
// result = 30
```

### Нахождение исходного числа по проценту

```csharp
double original = Class1.FindTheOriginalNumber(30, 15);
// original = 200
```

---

Методы являются статическими, поэтому их можно вызывать напрямую без создания экземпляра класса.
