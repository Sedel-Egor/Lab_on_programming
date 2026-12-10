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