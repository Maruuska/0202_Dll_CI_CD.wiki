# Инструкции по запуску тестов и CI/CD
## Запуск unit-тестов
Открыть обозреватель тестов в проекте Visual Studio 2022 можно по следующему пути вкладок: Тест/Обозреватель тестов. <br> <br>
![](https://github.com/Maruuska/0202_Dll_CI_CD/blob/master/pyt.png)  <br> <br>

Затем необходимо выбрать нужный режим запуска тестов. <br> <br>
![](https://github.com/Maruuska/0202_Dll_CI_CD/blob/master/test2.png) 

Результаты прохождения тестов отразятся на экране <br> <br>
![](https://github.com/Maruuska/0202_Dll_CI_CD/blob/master/test3.png) <br> <br>

## Запуск CI/CD
Для того чтобы запустить CI/CD необходимо сделать push или pull request. <br>
Для того чтобы сделать push в репозиторий необходимо: <br>
1. Внести какие-либо изменения в проект <br>
2. Зафиксировать изменения поместив их в индекс, а затем сделав коммит <br>
`git add *` <br>
`git commit -m "comment"` <br>
`gir push -u your_name_remote master` <br>

Результат запуска Action <br>
![](https://github.com/Maruuska/0202_Dll_CI_CD/blob/master/act.png)
