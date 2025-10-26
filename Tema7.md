# Тема 7. Работа с файлами (ввод и вывод)
Отчет по Теме №7 выполнила:
- Аликина Дарья Андреевна
- АИС-23-1

| Задание    | Лаб_раб | Сам_раб |
|------------|---------|---------|
| Задание 1  | +       | +       |
| Задание 2  | +       | +       |
| Задание 3  | +       | +       |
| Задание 4  | +       | +       |
| Задание 5  | +       | +       |
| Задание 6  | +       |         |
| Задание 7  | +       |         |
| Задание 8  | +       |         |
| Задание 9  | +       |         |
| Задание 10 | +       |         |

знак "+" - задание выполнено; знак "-" - задание не выполнено;


## Лабораторная работа №1
### Составьте текстовый файл и положите его в одну директорию с программой на Python. Текстовый файл должен состоять минимум из двух строк.


### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/1.png)

### Выводы

Положили текстовый файл

## Лабораторная работа №2
### Напишите программу, которая выведет только первую строку из вашего файла, при этом используйте конструкцию open()/close().

```python
f = open('input.txt', 'r')
print(f.readline())
f.close()
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/2.png)

### Выводы

Через `f.readline()` читаем строку кода

## Лабораторная работа №3
### Напишите программу, которая выведет все строки из вашего файла в массиве, при этом используйте конструкцию open()/close().

```python
f = open('input.txt', 'r')
print(f.readlines())
f.close()
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/3.png)

### Выводы

Через `f.readlines()` читаем строки
  
## Лабораторная работа №4
### Напишите программу, которая выведет все строки из вашего файла в массиве, при этом используйте конструкцию with open().


```python
with open('input.txt') as f:
    print(f.readlines())
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/4.png)

### Выводы

При помощи `with open('input.txt') as f:` открываем файл

## Лабораторная работа №5
### Напишите программу, которая выведет каждую строку из вашего файла отдельно, при этом используйте конструкцию with open().


```python
with open('input.txt') as f:
    for line in f:
        print(line)
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/5.png)

### Выводы

При помощи for проходимся по строкам

## Лабораторная работа №6
### Напишите программу, которая будет добавлять новую строку в ваш файл, а потом выведет полученный файл в консоль. Вывод можно осуществлять любым способом. Обязательно проверьте сам файл, чтобы изменения в нем тоже отображались.


```python
with open('input.txt', 'a+') as f:
    f.write('\nIm additional line')

with open('input.txt', 'r') as f:
    result = f.readlines()
    print(result)
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/6.png)

### Выводы

Данный код открывает файл в режиме добавления, записывает строку, затем читает и выводит всё содержимое файла

## Лабораторная работа №7
### Напишите программу, которая перепишет всю информацию, которая была у вас в файле до этого, например напишет любые данные из произвольно вами составленного списка. Также не забудьте проверить что измененная вами информация сохранилась в файле.


```python
lines = ['one', 'two', 'three']
with open('input.txt', 'w') as f:
    for line in lines:
        f.write('\nCycle run ' + line)
    print('Done!')
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/7.png)

### Выводы

При помощи `with open('input.txt', 'w') as f:` осуществляем перезапись файла

## Лабораторная работа №8
### Выберите любую папку на своем компьютере, имеющую вложенные директории. Выведите на печать в терминал ее содержимое, как и всех подкаталогов при помощи функции print_docs(directory).


```python
import os

def print_docs(directory):
    all_files = os.walk(directory)
    for catalog in all_files:
        print(f'Папка {catalog[0]} содержит:')
    print(f'Директории: {", ".join([folder for folder in catalog[1]])}')
    print(f'Файлы: {", ".join([file for file in catalog[2]])}')
    print('-' * 48)

print_docs('C:/Users/vladi/Downloads/d1')
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/8.png)

### Выводы

При помощи os можем пройтись по директориям

## Лабораторная работа №9
### Документ «input.txt» содержит следующий текст: Приветствие
### Спасибо
### Извините
### Пожалуйста
### До свидания
### Ты готов?
### Как дела?
### С днем рождения!
### Удача!
### Я тебя люблю.
### Требуется реализовать функцию, которая выводит слово, имеющее максимальную длину (или список слов, если таковых несколько). Проверьте работоспособность программы на своем наборе данных

```python
def longest_words(file):
    with open(file, encoding='utf-8') as f:
        words = f.read().split()
        max_length = len(max(words, key=len))
        for word in words:
            if len(word) == max_length:
                sought_words = word

        if len(sought_words) == 1:
            return sought_words[0]
        return sought_words

print(longest_words('input.txt'))
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/9.png)

### Выводы

Данный код выводит слово, имеющее максимальную длину

## Лабораторная работа №10
### Требуется создать csv-файл «rows_300.csv» со следующими столбцами:
### • № - номер по порядку (от 1 до 300);
### • Секунда – текущая секунда на вашем ПК;
### • Микросекунда – текущая миллисекунда на часах.
### Для наглядности на каждой итерации цикла искусственно приостанавливайте скрипт на 0,01 секунды.


```python
import csv
import datetime
import time

with open('rows_300.csv', 'w', encoding='utf-8', newline='') as f:
    writer = csv.writer(f)
    writer.writerow(['№', 'Секунда', 'Микросекунда'])
    for line in range(1, 301):
        writer.writerow([line, datetime.datetime.now().second,
                         datetime.datetime.now().microsecond])
        time.sleep(0.01)
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/10.png)

### Выводы

В данном коде создали csv-файл «rows_300.csv»

## Самостоятельная работа №1
### Найдите в интернете любую статью (объем статьи не менее 200 слов), скопируйте ее содержимое в файл и напишите программу, которая считает количество слов в текстовом файле и определит самое часто встречающееся слово. Результатом выполнения задачи будет: скриншот файла со статьей, листинг кода, и вывод в консоль, в котором будет указана вся необходимая информация.

```python
from collections import Counter

with open('article.txt', 'r', encoding='utf-8') as file:
    text = file.read()

words = text.split()
word_count = len(words)

most_common = Counter(words).most_common(1)[0]


print(f"Всего слов: {word_count}")
print(f"Самое частое слово: '{most_common[0]}'")
print(f"Оно встречается: {most_common[1]} раз")
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/11.png)

### Выводы

Данный код подсчитывает общее количество слов и находит самое частое слово в текстовом файле

## Самостоятельная работа №2
### У вас появилась потребность в ведении книги расходов, посмотрев все существующие варианты вы пришли к выводу что вас ничего не устраивает и нужно все делать самому. Напишите программу для учета расходов. Программа должна позволять вводить информацию о расходах, сохранять ее в файл и выводить существующие данные в консоль. Ввод информации происходит через консоль. Результатом выполнения задачи будет: скриншот файла с учетом расходов, листинг кода, и вывод в консоль, с демонстрацией работоспособности программы.

```python
import datetime


def add_expense():
    with open('expenses.txt', 'a', encoding='utf-8') as f:
        date = datetime.datetime.now().strftime("%d.%m.%Y")
        amount = input("Сумма: ")
        category = input("Категория: ")
        f.write(f"{date} | {amount} руб. | {category}\n")
    print("Добавлено!\n")


def show_expenses():
    try:
        with open('expenses.txt', 'r', encoding='utf-8') as f:
            print("\nРАСХОДЫ:")
            print(f.read())
    except FileNotFoundError:
        print("Расходов нет\n")


while True:
    print("1. Добавить расход")
    print("2. Показать расходы")
    print("3. Выйти")
    choice = input("> ")

    if choice == '1':
        add_expense()
    elif choice == '2':
        show_expenses()
    elif choice == '3':
        break
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/12.png)
![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/12.1.png)

### Выводы

Данный код создаёт консольное приложение для учета личных расходов с записью в файл
  
## Самостоятельная работа №3
### Имеется файл input.txt с текстом на латинице. Напишите программу, которая выводит следующую статистику по тексту: количество букв латинского алфавита; число слов; число строк.
### • Текст в файле:
### Beautiful is better than ugly.
### Explicit is better than implicit.
### Simple is better than complex.
### Complex is better than complicated.
### • Ожидаемый результат:
### Input file contains:
### 108 letters
### 20 words
### 4 lines


```python
with open('input.txt', 'r') as f:
    text = f.read()

letters = sum(c.isalpha() for c in text)
words = len(text.split())
lines = text.count('\n') + 1

print(f"Input file contains:\n{letters} letters\n{words} words\n{lines} lines")
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/13.png)

### Выводы

Данный код подсчитывает и выводит количество букв, слов и строк в файле
  
## Самостоятельная работа №4
### Напишите программу, которая получает на вход предложение, выводит его в терминал, заменяя все запрещенные слова звездочками * (количество звездочек равно количеству букв в слове). Запрещенные слова, разделенные символом пробела, хранятся в текстовом файле input.txt. Все слова в этом файле записаны в нижнем регистре. Программа должна заменить запрещенные слова, где бы они ни встречались, даже в середине другого слова. Замена производится независимо от регистра: если файл input.txt содержит запрещенное слово exam, то слова exam, Exam, ExaM, EXAM и exAm должны быть заменены на ****.
### • Запрещенные слова:
### hello email python the exam wor is
### • Предложение для проверки:
### Hello, world! Python IS the programming language of thE future. My EMAIL is.... PYTHON is awesome!!!!
### • Ожидаемый результат:
### *****, ***ld! ****** ** *** programming language of *** future. My ***** **.... ****** ** awesome!!!!


```python
with open('input.txt') as f:
    bad_words = f.read().split()

text = input()

for word in bad_words:
    text = text.replace(word, '*' * len(word))
    text = text.replace(word.title(), '*' * len(word))
    text = text.replace(word.upper(), '*' * len(word))

print(text)
```
### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/14.png)

### Выводы

Данный код цензурирует запрещённые слова из файла, заменяя их на звёздочки в любом регистре
  
## Самостоятельная работа №5
### Самостоятельно придумайте и решите задачу, которая будет взаимодействовать с текстовым файлом.

```python
def show_tasks():
    try:
        with open('todo.txt', 'r') as f:
            tasks = f.readlines()
            if tasks:
                print("\nМой список дел:")
                for i, task in enumerate(tasks, 1):
                    print(f"{i}. {task.strip()}")
            else:
                print("Список дел пуст!")
    except FileNotFoundError:
        print("Список дел пуст!")


def add_task():
    task = input("Введите новую задачу: ")
    with open('todo.txt', 'a') as f:
        f.write(task + '\n')
    print("Задача добавлена!")


while True:
    print("\n1. Показать задачи")
    print("2. Добавить задачу")
    print("3. Выйти")
    choice = input("Выберите: ")

    if choice == '1':
        show_tasks()
    elif choice == '2':
        add_task()
    elif choice == '3':
        break
```

### Результат.

![Меню](https://github.com/daryaalikina2005-arch/Tema7/blob/master/7/15.png)

### Выводы

Данный код создаёт простое консольное приложение для ведения списка дел с сохранением в файл

## Общие выводы по теме
Я базово освоила работу с файлами в питоне. Практика на python помогла закрепить изученный материал 
