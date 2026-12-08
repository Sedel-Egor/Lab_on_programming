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

8. Удаляю число 1 из массива
9. git diff указывает на изменения в файле 
10. git diff --stated пустой
<img width="706" alt="image" src="https://github.com/user-attachments/assets/e9eff86e-ea34-47b6-b34f-af7793090d08" />

11. Вывод этих двух команд происходит таким образом потому, что: <br>
- git diff показывает что изменилось в файле с моента последнего git add
- git dif --staged показывает что сейчас подготовленно для следующего коммита
12. Запускаю git status и вижу, что sort.c присутствует дважды 
13. Запускаю git restore --staged sort.c, чтобы отменить индексацию изменения
14. git status теперь говорит что файл ещё не готов к комиту, пропал последний индекс
<img width="717" alt="image" src="https://github.com/user-attachments/assets/ac471d8b-71e0-4c75-a40e-102180cf1611" />

15. индексирую изменения и делаю коммит
16. смотрю в журнал 
