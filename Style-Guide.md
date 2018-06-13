<details><summary>Пробелы и отступы</summary>

### Отступы

Добавляй отступ на каждую открывающую скобку `{` и удаляй - на каждую закрывающую `}`

### Скобки в условиях и циклах

*Always use {} on control statements.* With Java's control statements such as `if` and `for`, the `{}` braces are technically optional if the body of the control statement contains only a single line. Regardless of this, *always* use the `{}` braces. Always :) The reason is that if you come back later to add additional statements to the bodies, you may forget to add braces, and your code will not work as you expect.

```csharp
if (beepersPresent())
    pickBeeper();
```

```csharp
if (beepersPresent()) {
    pickBeeper();
}
```

### Переносы строк

Добавляй перенос строки после каждого `{` 

![#c5f015](https://placehold.it/10/f03c15/000000?text=+) Плохо

```csharp
if (beepersPresent()) { pickBeeper(); }
```

![#c5f015](https://placehold.it/10/c5f015/000000?text=+) Хорошо

```csharp
if (beepersPresent()) {
    pickBeeper();
}
```

### Одно выражение на строке

Располагай каждое выражение на отдельной строке

![#c5f015](https://placehold.it/10/f03c15/000000?text=+) Плохо

```csharp
move();  move();  pickBeeper();
```

![#c5f015](https://placehold.it/10/c5f015/000000?text=+) Хорошо

```csharp
move();
move();
pickBeeper();	
```

### Избегай длинных строк

Избегай строк длиной более 100 символов. Длинных строки разбивай на более короткие. Например, с помощью дополнительных переменных

### Строки-разелители

Разделяй методы, а также группируй выражения с помощью пустых строк

```csharp
private void foo() {
	...
}
					// здесь пустая строка-разделитель
private void bar() {
	...
}	
```

</details>

<details><summary>Классы</summary>

### Минимизируй область видимости

Предпочитай создавать локальные переменные (определяются внутри метода), а не экземплярные (определяются на уровне класса)

Не используй  экземплярные переменные для хранения временных значений, используемых только внутри отдельного метода

Добавляй экземплярные переменные, только когда это требуется для реализации конкретной функциональности или переменная должна хранить своё значения между вызовами метода

![#c5f015](https://placehold.it/10/f03c15/000000?text=+) Плохо

```csharp
public class Summator {
	private int sum = 0; // экземплярная переменная

	public int GetSum(int a, int b) {
		sum = a + b;
		return sum;
	}
}
```

![#c5f015](https://placehold.it/10/c5f015/000000?text=+) Хорошо

```csharp
public class Summator {
	public int GetSum(int a, int b) {
		int sum = a + b; // локальная переменная
		return sum;
	}
}
```

### Пустой конструктор без аргументов - лишний

Не пиши конструктор, если объект не нужно инициализировать

![#c5f015](https://placehold.it/10/f03c15/000000?text=+) Плохо

```csharp
public class Player {
	...
	public Player() {}
}			
```

### Вспомогательные и внутренние методы

Если ты добавляешь в класс вспомогательный метод, который не планируешь вызывать из внешнего кода, то делай его приватным `private` 

```csharp
public class Player {
	...
	private double ComputeScoreHelper() {
		...
	}
}
```

### Экземплярные поля против статических

*Статическое поле* класса существует в единственном экземляре и используется совместно всеми объектами этого класса. А *экземплярное поле* у каждого отдельного объекта свое. При проектировании своих классов учитывай, что те данные, которые уникальны для каждого отдельного объекта должны быть экземплярным полем. Это верно даже если в твоей программе всего один экземпляр этого класса

```csharp
public class Player {
	private static int numberOfLives;  // все игроки используют общий счетчик жизней (плохо)
	private int numberOfLives;  // каждый игрок имеет свой счетчик жизней (хорошо)

	public Player() {
		numberOfLives = 10;
	}
}
```

</details>