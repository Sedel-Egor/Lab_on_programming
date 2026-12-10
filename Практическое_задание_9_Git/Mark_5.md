## 📌 Оценка 5:
1) Создаю ветку branch1, переключаюсь на нее
2) Выполняю команду
 echo "This is a relevant fact" > file.txt
3) Коммичу это изменение
<img width="777" alt="image" src="https://github.com/user-attachments/assets/a236b630-e376-47fb-9f64-8802d5621291" />

4) Переключаюсь на главную ветку и выполняю команду
echo "This is an indispensable truth!" > file.txt
5) Коммичу изменения в main
<img width="777" alt="image" src="https://github.com/user-attachments/assets/f1673f10-8a79-42eb-a5c8-a05c8906936a" />

6) Смотрю вывод git log --oneline --graph --all
<img width="777" alt="image" src="https://github.com/user-attachments/assets/8b7a4eaf-02dd-4b49-9d7d-33ae0545fa93" />

7) Использую команду git merge чтобы смержить ветку branch1 в main,
получаю конфликт
8) git status указывает на файл в котором произошел конфликт 
<img width="777" height="355" alt="image" src="https://github.com/user-attachments/assets/452fa6d5-4880-43ba-ab2e-c0f47c0dd7dd" />

9) Посмотрю содержимое файла file.txt и в исправляю конфликт в vs code.
<img width="777" alt="image" src="https://github.com/user-attachments/assets/5a83647e-2ee6-4925-bd4f-c86a51063ec0" />

10) Смотрю что показывает git log --oneline –graph
<img width="777" alt="image" src="https://github.com/user-attachments/assets/6a9859e3-20a4-470a-bea3-8a4bf8ac3829" />

11) Пушу изменения

## Merge конфликты для сортировки MergeSort на python.

1) Находясь в ветке master создадим файл mergesort.py с содержимым из
base.py (см. приложение)
2) Проиндексируем файл и закоммитим
3) Создадим новую ветку Mergesort-Impl и переключимся на нее.
<img width="777" alt="image" src="https://github.com/user-attachments/assets/1dd64982-a17f-45ad-953a-73c31dbce160" />

4) Содержимое файла mergesort.py заменим на код из righty.py
5) Коммитим изменения.
<img width="777" alt="image" src="https://github.com/user-attachments/assets/9d2976b9-8cb3-4ab3-a69b-05d07ad6893a" />

6) Переключаемся на master и меняем все содержимое mergesort.py на
lefty.py
7) Коммитим изменения.
<img width="777" alt="image" src="https://github.com/user-attachments/assets/2c331c48-6306-4373-bd2e-40f8497ea7c4" />

8) Что показывает git log --oneline –graph?
<img width="777" alt="image" src="https://github.com/user-attachments/assets/198429dc-7cd7-4539-9ed0-6f43487e8e98" />

9) Что показывает git branch?
<img width="777" alt="image" src="https://github.com/user-attachments/assets/a024f285-20ab-4421-bb33-0e25ff1e1362" />

10) Необходимо смержить Mergesort-Impl в master.
11) После исправления всех merge конфликтов запушить в master
изменения.
12) Запушить документ с результатами вашей работы