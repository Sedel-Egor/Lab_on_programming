## 📌 Оценка 3:
1. Использую git status, чтобы узнать в какой я ветке
2. Смотрю git log
3. Создаю файл sort.c и вставляю функцию пузырьковой сортировки
4. Смотрю как выглядит git status
5. Добавляю файл в область stage с помощью add
<img width="675" height="671" alt="1-5" src="https://github.com/user-attachments/assets/20a7ed84-f0d1-4c29-ae5b-d78cb1863739" />

6. Смотрю git status
7. Коммичу файл в репозиторий
<img width="756" height="292" alt="6-7" src="https://github.com/user-attachments/assets/d2ec6f89-408e-4fde-bf90-b82dde2afcaa" />

8. Смотрб как выглядит git status
<img width="638" height="91" alt="8" src="https://github.com/user-attachments/assets/bd70e746-c98e-4224-9cf5-271a2f620b9d" />

9. Добавляю комментарий в файл
<img width="780" height="381" alt="9" src="https://github.com/user-attachments/assets/c95518b7-a467-4e14-bb24-acc070e04f19" />

10. Смотрю git status
11. Добавляю изменение файла (add)
12. Смотрю git status
13. Ещё раз изменяю файл 
<img width="803" height="746" alt="10-13" src="https://github.com/user-attachments/assets/135dde18-a5ec-45fc-88e0-2e1dce4aa609" />

14. Делаю коммит
15. Смотрю git status и журнал log
<img width="785" height="586" alt="14-15" src="https://github.com/user-attachments/assets/d36d8f88-b2a7-44f4-96f8-bb05e90d5330" />

16. Добавляю в stage и коммичу последнее изменение 
17. Пушу на удаленный репо (git push)
<img width="809" height="261" alt="16-17" src="https://github.com/user-attachments/assets/9ec6d99f-7974-48ed-919b-913373e0a13b" />

## Ветки 
1. Использую git branch mybranch, чтобы создать новую ветку с именем mybranch.
2. Снова использую git branch, чтобы увидеть новую созданную ветку.
3. Использую git switch mybranch, чтобы переключиться на новую ветку.
4. Вижу что git status отобразил переключенее между main и новой веткой, 
коммитов нету
5. Убеждаюсь, что нахожусь на своей ветке mybranch, прежде чем
продолжить
<img width="714" height="400" alt="(1-5)" src="https://github.com/user-attachments/assets/23d671f7-18cd-4048-94d3-db1f48acda77" />

6. Создаю файл с именем file1.txt и своим именем.
7. Добавляю файл и коммичу это изменение.
<img width="896" height="502" alt="(6-7)" src="https://github.com/user-attachments/assets/955cb005-87b1-4576-9658-9eb47d7837f2" />

8. Использую git log --oneline --graph, чтобы увидеть, что моя ветка
указывает на новый коммит.
9. Возвращаюсь к ветке с именем main.
10. Использую git log --oneline --graph, не отображается последний коммит сделанный в другой ветке
11. Создаю новый файл с именем file2.txt и коммичу его.
<img width="816" height="724" alt="(8-11)" src="https://github.com/user-attachments/assets/212be53a-4ec0-49a2-ac95-e07383ae0ae4" />

12. Использую git log --oneline --graph --all, чтобы увидеть, что ветка
указывает на новый коммит, и что теперь у двух веток разные коммиты.
13. Переключаюсь на ветку mybranch.
14. file2.txt пропал
15. Использую git diff mybranch master, чтобы увидеть разницу между
двумя ветками.
<img width="889" height="312" alt="(12-15)" src="https://github.com/user-attachments/assets/09eeb204-ae7a-4619-8a22-787c9c24a8bd" />

16. Добавляю текстовый документ со скриншотами в ветку mybranch.
коммичу и пушу на удаленный репо ветку mybranch
17. Убеждаюсь, что в github.com две ветки main и mybranch. Не забываю
запушить изменения main ветки