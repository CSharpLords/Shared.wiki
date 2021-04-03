Скачайте и установите [Visual Studio](https://visualstudio.microsoft.com/vs/). Нам будет достаточно комьюнити-версии

Установите рабочую нагрузку ASP.NET and web development. Позже открыть окно установки рабочих нагрузок можно в меню Tools > Get Tools and Features

![](https://raw.githubusercontent.com/CSharpLords/Shared/master/resources/img/Visual%20Studio%20Workloads.png)

Чтобы создать проект, запустите Visual Studio и нажмите кнопку Create a New Project. Иначе открыть окно создания проекта можно через меню File > New > Project

Чтобы создать консольное приложение, выберите Console App (.Net Core) или Console App (.Net Framework)

![](https://raw.githubusercontent.com/CSharpLords/Shared/master/resources/img/Create%20Project.png)

Заполните имя, расположение проекта и тд и нажмите кнопку Create. Автоматически создастся проект с единственным классом Program

Запустите программу, для чего нажмите на панели задач кнопку с зеленым треугольником, или выберите в меню Debug > Start Debugging / Start Without Debugging, или воспользуйтесь горячей клавишей F5 или Ctrl+F5

При нажатии F5 программа запустится с отладчиком, а при нажатии Ctrl+F5 - без. Еще отличие в том, что при запуске с помощью F5 программа выше сразу закроется после запуска. Чтобы не дать ей закрыться, вы можете добавить вызов метода `Console.ReadLine();` в конец метода Main

![](https://raw.githubusercontent.com/CSharpLords/Shared/master/resources/img/Example%20App.png)