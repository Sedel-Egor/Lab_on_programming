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
<img width="716" height="89" alt="image" src="https://github.com/user-attachments/assets/78de9098-4634-4018-bd25-04676dacbee1" />

16. смотрю в журнал
<img width="692" alt="image" src="https://github.com/user-attachments/assets/d14ee84f-5257-41cd-9027-4b8986cbc54e" />

17. Добавляю в sort.c в main() printf("hello git\n");
18. Содержимое в файле sort.c изменилось, новая строчка
19. git status указывает на up date в ветке main
20. запускаю git restore sort.c
21. строчка в файле исчезла
22. git status показывает что изменений нет
<img width="702" height="298" alt="image" src="https://github.com/user-attachments/assets/342bc1f5-debf-4f9a-9c4d-881ef0b8b1ad" />

23. Пушу на удаленный репозиторий ветку

## Ветки и ff-merge

1. Создал файл greeting.txt, проиндексировал его и закоммитил с
сообщением “Add file greeting.txt”.
2. Добавил в этот файл слово hello, индексировал и закоммитил с текстом
"Add content to greeting.txt"
<img width="777" alt="image" src="https://github.com/user-attachments/assets/28436637-d07b-429b-9f33-87a39f6bffc9" />

3. Создал ветку с именем feature/uppercase
<img width="777" alt="image" src="https://github.com/user-attachments/assets/669a9193-ff90-4014-8820-a0281c70c49a" />

4. Переключаюсь на эту ветку
5. git status показывает что непроиндексированных изменений нет
<img width="777" alt="image" src="https://github.com/user-attachments/assets/eced934a-255f-4fa6-83e1-c9acaecad82c" />

6. Отредактировал greeting.txt, чтобы он содержал приветствие в верхнем
регистре
7. Добавил файл greeting.txt и закоммитил его
8. Каков вывод git branch?
<img width="777" alt="image" src="https://github.com/user-attachments/assets/58b22693-a4c5-40c0-a963-c6d1b8cd6c25" />

9. Сделал вывод git log --oneline --graph --all
<img width="777" alt="image" src="https://github.com/user-attachments/assets/191cc6c8-e320-44a7-97b2-b30c2d240777" />

10. Переключаюсь на главную ветку
<img width="777" alt="image" src="https://github.com/user-attachments/assets/8ba976c4-21ac-4db4-ae7e-e086ad964a3c" />

11. Использую cat, чтобы увидеть содержимое файла greetings.txt
<img width="777" alt="image" src="https://github.com/user-attachments/assets/7707da11-5d83-4897-85f5-ba80a4a3c750" />

12.Сравниваю ветки
<img width="777" alt="image" src="https://github.com/user-attachments/assets/779d540a-f52d-46d2-9e71-15fc0ab6a69c" />

13. Объединяю ветки
14.Использую cat, чтобы увидеть содержимое файла greetings.txt
15.Удаляю ветку с заглавными буквами (feature/uppercase)
16.Смержить ветку mybranch в master (git merge)
<img width="777" alt="image" src="https://github.com/user-attachments/assets/bf016b39-0594-4c2c-ad18-9d3763937efd" />

17. Смотрю что выводит git log --oneline --graph –all
<img width="777" alt="image" src="https://github.com/user-attachments/assets/deca65de-d731-4b3e-9db7-bdebdfca17f5" />

18. Пушу изменения ветки main на удаленный репо.
<img width="777" alt="image" src="https://github.com/user-attachments/assets/3b6a6064-73fd-43d7-88f3-83060a1e29cf" />

19. Пушу документ с результатами работы
