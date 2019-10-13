# **HW4**

[Double linked list](https://www.internet-technologies.ru/articles/strukturirovanie-dannyh-s-pomoschyu-javascript-spiski.html)
[presentation](https://docs.google.com/presentation/d/1FTOTNaGvbTnq4yycbunDu57JdGlpr8niW2-inUxeeE0/edit#slide=id.p2)
***

## **Реализовать структуру данных, называемую ArrayList, которая хранит набор однотипных данных (чисел), поле size, и реализует следующие методы:**

* init([array]) returns nothing;
* clear() returns nothing;
* getSize() returns size;
* toString() returns string, i.e. “[1, 0, -8]”;
* toArray() returns array of values [1, 0, -8];

* push(number) returns new size of ArrayList. Принимает в качестве аргумента число или undefined;
* pop() returns the last element of ArrayList;
* unshift(number) returns new size of ArrayList. Принимает в качестве аргумента число или undefined;
* shift() returns the first element of ArrayLIst;

* slice(start, end) returns new array, containing elements from start (including) to end (excluding);
* splice(start, numberToSplice, ...newElements) returns array of deleted elements or empty array. New Elements - может отсутствовать, тогда происходит только удаление элементов. Иначе - и добавление тоже. Указываются через запятую. При удалении элементов с несуществующими индексами возвращать пустой массив. При удалении количества элементов больше, чем length - удалять все элементы до length - 1 включительно; (Примечание: должен работать, как и splice у JavaScript array).

* sort(function(first, seconod) returns nothing (сортирует массив на месте);

* get(index) returns element in ArrayLIst by index;
* set(index, value) changes element in ArrayLIst by index;

## **Реализовать структуру данных LinkedList (однонаправленную), реализующую те же свойства и методы.**

* Использовать готовые свойства и методы js Array НЕЛЬЗЯ(!). Кроме length;

