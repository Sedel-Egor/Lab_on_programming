## 📌 Оценка 4:

1. Переключаюсь на ветку mybranch. В ней будет файл sort.c из предыдущих шагов с функцией сортировки
2. Перезаписываю содержимое в sort.c добавив функцию main(), в которой
объявляю массив из нескольких чисел и вызваю функцию сортировки для этого массива.
3. git diff говорит где произошли изменения в файле
<img width="719" alt="image" src="https://github.com/user-attachments/assets/5a24f2f0-0c7c-453e-ba3d-2bb1d98606f5" />

4. git --staged пустой 
5. Добавляю в staged файл sort.c
6. git diff ничего не говорит
7. git diff --staged выводил то, что раньше показывал git diff
<img width="709" alt="image" src="https://github.com/user-attachments/assets/0177d34b-5009-4ff0-b7aa-002e46ed569f" />