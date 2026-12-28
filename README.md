# Домашнее задание к работе 13
## Условие задачи
Напишите программу, которая вычисляет размер основных типов данных в байтах.

## 1. Алгоритм и блок-схема

### Алгоритм
1. **Начало**
2. Ввод строки
3. Поиск конца первого слова
4. Поиск начала последнего слова
5. Подсчёт количества букв между концом первого слова и началом последнего слова
6. **Конец**

### Блок-схема
![Блок-схема алгоритма](lab13_home_flowchart.png)

## 2. Реализация программы

```C
#include <stdio.h>
#include <locale.h>
#include <ctype.h>

int main(void)
{
    setlocale(LC_CTYPE, "RUS.UTF-8");

    char string[50];
    printf("Введите строку:\n");
    scanf("%49[^\n]", string);

    int first_idx = -1;
    int last_idx = -1;
    int count = 0;

    // Поиск конца первого слова
    for (int i = 0; string[i] != '\0'; i++)
    {
        if (isalpha(string[i]))
        {
            first_idx = i;
        }
        else if (first_idx > -1)
        {
            first_idx = i + 1;
            break;
        }
    }

    // Поиск начала последнего слова
    for (int i = (int)sizeof(string) - 1; i >= 0; i--)
    {
        if (isalpha(string[i]))
        {
            last_idx = i;
        }
        else if (last_idx > -1)
        {
            last_idx = i;
            break;
        }
    }

    for (int i = first_idx; i < last_idx; i++)
    {
        if (isalpha(string[i]))
            count++;
    }
    
    printf("Количество букв после первого и до последнего слова: %d", count);

    return 0;
}
```
## 3. Результаты работы программы

\>\> Hello, my dear friend!  
\<\< Количество букв после первого и до последнего слова: 6

## 4. Информация о разработчике

бТИИ-261 Иголкин Максим Александрович
