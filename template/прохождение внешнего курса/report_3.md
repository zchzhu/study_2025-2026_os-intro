---
title: "Прохождение третьего этапа Stepik Ответ"

author: |
   | Чжу Жуйи
   | Группа: НПИбд-02-25
   | Студенческий билет: 1032254675
   | Российский университет дружбы народов

header-includes: |
  \usepackage{float}
  \let\origfigure\figure
  \let\endorigfigure\endfigure
  \renewenvironment{figure}[1][2] {
      \expandafter\origfigure\expandafter[H]
  } {
      \endorigfigure
  }
---


\newpage


\tableofcontents


\newpage




# 1. Цель работы

- Освоить основные команды Linux и написание скриптов на bash для работы с текстом, файлами и графиками.


\newpage


# 2. Задание

- Выполнить интерактивные задания на Stepik по vim, bash, grep, sed, find, gnuplot и управлению правами доступа.


\newpage


# 3. Прохождение третьего этапа Stepik Ответ

## 3.1 Вопрос 1
В нормальном режиме vim нажмите : для перехода в командный режим, введите q (сокращение от quit) и нажмите Enter.



![Рисунок 3.1: Вопрос 1](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 02-59-07.png)


\newpage


## 3.2 Вопрос 2
В vim word разделяется знаками препинания, а WORD — только пробелами, поэтому перемещение W быстрее и не останавливается на точках.



![Рисунок 3.2: Вопрос 2](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 02-59-16.png)


\newpage



## 3.3 Вопрос 3
Эти команды сначала удаляют "one two", затем вставляют или заменяют "four" в нужных позициях.



![Рисунок 3.3: Вопрос 3](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 02-59-24.png)


\newpage



## 3.4 Вопрос 4
Команда :%s/Windows/Linux заменяет первое вхождение Windows на Linux в каждой строке.



![Рисунок 3.4: Вопрос 4](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 02-59-32.png)



\newpage


## 3.5 Вопрос 5
Визуальный режим включается клавишей v из нормального режима, в нём можно выделять текст, удалять, копировать и перемещаться.



![Рисунок 3.5: Вопрос 5](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 02-59-40.png)



\newpage



## 3.6 Вопрос 6
Каждая оболочка имеет свою независимую историю команд, поэтому во вложенной оболочке видны только её собственные команды.



![Рисунок 3.6: Вопрос 6](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 02-59-49.png)




\newpage



## 3.7 Вопрос 7
Скрипт сначала переходит в /home/bi/, затем создаёт файл в этой директории.



![Рисунок 3.7: Вопрос 7](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 02-59-57.png)




\newpage



## 3.8 Вопрос 8
Имена переменных в bash могут содержать буквы, цифры и знак подчёркивания, но не могут начинаться с цифры или содержать спецсимволы.




![Рисунок 3.8: Вопрос 8](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-00-04.png)




\newpage



## 3.9 Вопрос 9
$1 и $2 — это аргументы скрипта, обратный слеш перед $1 и $2 нужен для вывода символов как есть.




![Рисунок 3.9: Вопрос 9](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-00-20.png)




\newpage



## 3.10 Вопрос 10
-n $0 всегда истинно, потому что $0 всегда не пусто; -z "" всегда истинно, потому что пустая строка пуста.



![Рисунок 3.10: Вопрос 10](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-00-35.png)



\newpage




## 3.11 Вопрос 11
Значения 3 и 5 не попадают ни в одно из условий, поэтому оба раза выполняется ветка else.




![Рисунок 3.11: Вопрос 11](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-00-49.png)




\newpage



## 3.12 Вопрос 12
Конструкция case проверяет первый аргумент и выводит нужное сообщение в зависимости от количества студентов.



![Рисунок 3.12: Вопрос 12](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-01-01.png)




\newpage




## 3.13 Вопрос 13
Цикл выполняется 5 раз, continue пропускает finish для некоторых элементов, поэтому finish выводится на один раз меньше.



![Рисунок 3.13: Вопрос 13](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-01-16.png)




\newpage




## 3.14 Вопрос 14
Бесконечный цикл читает имя и возраст, при пустом имени или возрасте 0 выходит, иначе определяет группу и выводит сообщение.


![Рисунок 3.14: Вопрос 14](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-02-11.png)




\newpage



## 3.15 Вопрос 15
Команда let выполняет арифметические операции, остальные варианты не производят сложения.



![Рисунок 3.15: Вопрос 15](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-02-45.png)




\newpage




## 3.16 Вопрос 16
Обратные кавычки выполняют команду pwd, которая выводит текущую директорию после cd /home/bi/.



![Рисунок 3.16: Вопрос 16](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-03-02.png)




\newpage




## 3.17 Вопрос 17
$? содержит код возврата последней команды, а подстановка команды захватывает stdout, а не код возврата.




![Рисунок 3.17: Вопрос 17](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-03-10.png)




\newpage




## 3.18 Вопрос 18
c1 объявлен локальным, поэтому не изменяется; c2 увеличивается на 2*(1+2+...+10)=110.



![Рисунок 3.18: Вопрос 18](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-03-18.png)




\newpage




## 3.19 Вопрос 19
Алгоритм Евклида реализуется через цикл или рекурсию, вычитая большее из меньшего до равенства.



![Рисунок 3.19: Вопрос 19](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-03-54.png)




\newpage




## 3.20 Вопрос 20
Скрипт читает три аргумента, проверяет операцию через case и выполняет вычисление, при ошибке выводит "error".



![Рисунок 3.20: Вопрос 20](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-04-23.png)




\newpage




## 3.21 Вопрос 21
-iname не чувствителен к регистру, поэтому находит STARS.txt, а -name чувствителен — нет.



![Рисунок 3.21: Вопрос 21](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-05-00.png)




\newpage





## 3.22 Вопрос 22
-name сравнивает только имя файла, а -path сравнивает полный путь, поэтому результаты могут отличаться в обе стороны.



![Рисунок 3.22: Вопрос 22](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-05-11.png)




\newpage





## 3.23 Вопрос 23
Параметры -mindepth и -maxdepth ограничивают глубину поиска, поэтому некоторые файлы исключаются.



![Рисунок 3.23: Вопрос 23](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-05-22.png)




\newpage





## 3.24 Вопрос 24
-C 1 добавляет строку до и после каждой найденной строки, поэтому файл получается наибольшим.



![Рисунок 3.24: Вопрос 24](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-05-37.png)




\newpage





## 3.25 Вопрос 25
Регулярное выражение ищет возможный префикс из букв x,k,X,L,K,L, затем "buntu" в конце строки.



![Рисунок 3.25: Вопрос 25](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-05-44.png)




\newpage





## 3.26 Вопрос 26
Без -n sed печатает каждую строку, а команда p печатает её ещё раз, итого дважды.



![Рисунок 3.26: Вопрос 26](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-05-51.png)




\newpage





## 3.27 Вопрос 27
[A-Z]\{2,\} ищет две и более заглавные буквы и заменяет их на "abbreviation ", результат сохраняется в файл.



![Рисунок 3.27: Вопрос 27](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-01.png)




\newpage





## 3.28 Вопрос 28
Опция -persist сохраняет графики на экране после закрытия gnuplot.



![Рисунок 3.28: Вопрос 28](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-12.png)




\newpage





## 3.29 Вопрос 29
set key autotitle columnhead использует первую строку как заголовок, все 10 строк данных отображаются.



![Рисунок 3.29: Вопрос 29](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-20.png)




\newpage





## 3.30 Вопрос 30
Конкатенация строк через . объединяет текст и значение переменной для создания меток на осях.


![Рисунок 3.30: Вопрос 30](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-27.png)




\newpage





## 3.31 Вопрос 31
Изменение знака приращения zrot меняет направление вращения, уменьшение pause ускоряет вращение.



![Рисунок 3.31: Вопрос 31](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-32.png)





\newpage





## 3.32 Вопрос 32
Число 764 означает rwxrw-r--, а символьные команды добавляют нужные права пошагово.



![Рисунок 3.32: Вопрос 32](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-41.png)




\newpage





## 3.33 Вопрос 33
Чтобы пользователь из группы мог писать в директорию, нужно дать группе права на запись или сменить владельца.



![Рисунок 3.33: Вопрос 33](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-50.png)




\newpage





## 3.34 Вопрос 34
Команда wc по умолчанию выводит количество строк, слов и байтов.



![Рисунок 3.34: Вопрос 34](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-06-57.png)




\newpage






## 3.35 Вопрос 35
du -h -s . (или du -sh .) показывает суммарный размер текущей директории в удобочитаемом формате.


![Рисунок 3.35: Вопрос 35](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-07-04.png)




\newpage





## 3.36 Вопрос 36
Фигурные скобки {1,2,3} раскрываются в три аргумента, создавая три директории одной командой.



![Рисунок 3.36: Вопрос 36](/home/zchzhu/Pictures/Screenshots/Screenshot From 2026-05-16 03-07-14.png)




\newpage



# 4. Выводы
  В результате выполнения практических заданий были закреплены навыки работы с vim, bash, grep, sed, find, gnuplot и управлением правами доступа в Linux. Полученные умения позволяют эффективно обрабатывать текстовые данные, автоматизировать задачи с помощью скриптов и визуализировать результаты.
