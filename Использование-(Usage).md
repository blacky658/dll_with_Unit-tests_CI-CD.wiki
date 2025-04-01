# Руководство по использованию

Проект предоставляет интерфейс командной строки для работы с вычислениями процентов.

(не забудьте подключить данную библиотеку в проекте, прописав:
using procents_operations)

## Методы для работы с процентами:

В проекте реализованы два метода для работы с процентами.

1. **PercentageOfTheNumber**: Находит процент от числа.
   - **Сигнатура метода**: `public static double PercentageOfTheNumber(double number, double percent)`
   - **Пример использования**:
     ```csharp
     double result = Class1.PercentageOfTheNumber(500, 20);
     Console.WriteLine($"20% от 500 = {result}");
     ```
     Это вернет: `100`.

2. **FindTheOriginalNumber**: Находит исходное число, если известно число и его процент.
   - **Сигнатура метода**: `public static double FindTheOriginalNumber(double number, double percent)`
   - **Пример использования**:
     ```csharp
     double original = Class1.FindTheOriginalNumber(100, 20);
     Console.WriteLine($"Если 20% от числа = 100, то исходное число = {original}");
     ```
     Это вернет: `500`.

Эти методы могут быть полезны, если вам нужно быстро вычислить процент от числа или найти исходное число по известному проценту.
