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