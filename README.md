# Домашнее задание к варианту 18
## 1. Условие задачи
Запись «Поезд»:
No поезда
Пункт и время прибытия
Пункт и время отбытия
Вывести все сведения о поездах, время пребывания в пути
которых превышает 7 часов 20 минут.
## 2. Алгоритм
1. Объявление структур: Создаются структура Time (часы, минуты) и Train (номер, пункт/время отправления, пункт/время прибытия).
2. Инициализация: Создается массив поездов с тестовыми данными. Задается лимит времени в пути (7 ч 20 мин = 440 минут).
3. Цикл по массиву: Программа перебирает каждый поезд.
4. Расчет времени: Время отправления и прибытия переводится в минуты. Вычисляется разница (время в пути). Если разница отрицательная (поезд ехал через ночь), прибавляются сутки (1440 минут).
5. Проверка условия: Если время в пути больше 440 минут, программа выводит все данные об этом поезде и его время в пути в формате «чч мин».
## 3. Блок-схема и код
![Блок-схема](https://github.com/Lerik612/domashka18/blob/master/block-diagr.jpg)
```c
#include <stdio.h>
#include <string.h>
#include <locale.h>


struct Time {
    int hours;
    int minutes;
};

struct Train {
    int train_number;

    char arrival_point[50];
    struct Time arrival_time;

    char departure_point[50];
    struct Time departure_time;
};

int main() {
    setlocale(LC_ALL, ".UTF-8");
    struct Train trains[3] = {
    {101, "Москва", {12, 30}, "Санкт-Петербург", {8, 0}},
    {102, "Казань", {18, 45}, "Москва", {10, 15}},
    {103, "Сочи", {9, 20}, "Москва", {3, 5}}
    };

    int num_trains = 3;
    int limit_minutes = 7 * 60 + 20; // 7 часов 20 минут в минутах = 440 минут

    printf("--- Поезда, время в пути которых превышает 7 часов 20 минут ---\n\n");

    // Проходим по всем поездам
    for (int i = 0; i < num_trains; i++) {
        int dep_minutes = trains[i].departure_time.hours * 60 + trains[i].departure_time.minutes;
        int arr_minutes = trains[i].arrival_time.hours * 60 + trains[i].arrival_time.minutes;

        int travel_time = arr_minutes - dep_minutes;

        if (travel_time < 0) {
            travel_time += 24 * 60; 
        }

        // Проверяем условие задания
        if (travel_time > limit_minutes) {
            
            printf("Номер поезда: %d\n", trains[i].train_number);
            printf("Пункт отправления: %s (Время: %02d:%02d)\n",
                trains[i].departure_point,
                trains[i].departure_time.hours, trains[i].departure_time.minutes);
            printf("Пункт прибытия: %s (Время: %02d:%02d)\n",
                trains[i].arrival_point,
                trains[i].arrival_time.hours, trains[i].arrival_time.minutes);

            printf("Время в пути: %d ч. %d мин.\n", travel_time / 60, travel_time % 60);
            printf("--------------------------------------------------\n");
        }
    }

    return 0;
}
```
## 4. Пример работы программы
--- Поезда, время в пути которых превышает 7 часов 20 минут ---
Номер поезда: 102
Пункт отправления: Москва (Время: 10:15)
Пункт прибытия: Казань (Время: 18:45)
Время в пути: 8ч 30мин
## 5. Информация о разработчике
Баженова Валерия Андреевна 6ТИИ-261 1 ПОДГРУППА
