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
