# DarkScriptOffical
1. Что такое DarkScript
2. Установка
3. Первая программа
4. Синтаксис
5. Управление памятью
6. Встроенные функции
7. Примеры
8. Команды CLI

---

1. Что такое DarkScript

DarkScript — язык программирования, созданный Семёном. Сочетает простой синтаксис (проще Python) и полный контроль над памятью (как в C++).

Особенности:

· Нет отступов
· Нет скобок у print
· Нет self
· Указатели и ручное управление памятью
· Скорость машинного кода

---

2. Установка

Требования: Python 3.8 или выше

```
pip install DarkScript
```

Проверка установки:

```
dark --version
```

---

3. Первая программа

Создай файл hello.ds:

```
print "Hello, World!"
```

Запуск:

```
dark hello.ds
```

---

4. Синтаксис

Переменные

```
x = 10
name = "Semion"
pi = 3.14
is_ok = true
```

С указанием типа:

```
x: int = 10
name: string = "Semion"
```

Вывод

```
print "текст"
print x
print "Значение: " + x
```

Ввод

```
name = input "Как тебя зовут?"
print "Привет, " + name
```

Условия

```
if x > 5 {
    print "больше"
} elif x == 5 {
    print "ровно"
} else {
    print "меньше"
}
```

Циклы

```
for i = 0 to 10 {
    print i
}

while x > 0 {
    print x
    x = x - 1
}

items = [1, 2, 3]
for item in items {
    print item
}
```

Функции

```
func add(a, b) {
    return a + b
}

func sayHello(name) {
    print "Привет, " + name
}

result = add(3, 5)
sayHello("Semion")
```

Лямбда-функции:

```
multiply = (a, b) => a * b
```

Массивы

```
arr = [1, 2, 3, 4, 5]
arr[0] = 10
arr.append(6)
arr.pop()
print len(arr)
```

Словари

```
user = {
    name: "Semion",
    age: 25
}

print user.name
print user["age"]
```

Классы

```
class Person {
    name = ""
    age = 0
    
    func introduce() {
        print "Я " + this.name + ", мне " + this.age + " лет"
    }
}

p = Person()
p.name = "Semion"
p.age = 25
p.introduce()
```

---

5. Управление памятью

Выделение и освобождение памяти:

```
ptr = alloc(int)
*ptr = 42
value = *ptr
free(ptr)
```

Массивы в памяти:

```
arr = alloc_array(int, 100)
*(arr + 50) = 999
free(arr)
```

Арифметика указателей:

```
ptr = alloc_array(int, 10)
for i = 0 to 9 {
    *(ptr + i) = i * 10
}
free(ptr)
```

Отключение сборщика мусора:

```
set_gc false
```

---

6. Встроенные функции

Работа с файлами

```
write_file("test.txt", "content")
content = read_file("test.txt")
append_file("test.txt", "new line")
exists = file_exists("test.txt")
delete_file("test.txt")
```

Работа с сетью

```
response = http_get("https://api.example.com")
response = http_post("https://api.example.com", '{"key":"value"}')
```

Веб-сервер

```
server = create_server(8080)
on request {
    send "Hello from DarkScript"
}
server.start()
```

Математика

```
abs(-10)
sqrt(16)
pow(2, 8)
sin(3.14)
cos(3.14)
rand()         // число от 0 до 1
randint(1, 100)
```

Работа с датой

```
now()           // текущая метка времени
formatDate(now(), "%Y-%m-%d")
sleep(1000)     // пауза в миллисекундах
```

Многопоточность

```
t = spawn {
    heavy_function()
}
wait(t)
```

JSON

```
json_str = '{"name":"Semion"}'
obj = parse_json(json_str)
print obj.name

to_json({name: "Semion", age: 25})
```

---

7. Примеры

Веб-сервер с роутингом

```
server = create_server(8080)

on request {
    if request.path == "/" {
        send "Home page"
    } elif request.path == "/api" {
        send '{"status":"ok"}'
    } else {
        send "Not found", 404
    }
}

server.start()
```

Парсер CSV

```
data = read_file("data.csv")
lines = split(data, "\n")

for line in lines {
    cols = split(line, ",")
    print cols[0] + " - " + cols[1]
}
```

Игра "Угадай число"

```
secret = randint(1, 100)
attempts = 0

while true {
    guess = input("Угадай число: ").toInt()
    attempts = attempts + 1
    
    if guess == secret {
        print "Угадал! Попыток: " + attempts
        break
    } elif guess < secret {
        print "Больше"
    } else {
        print "Меньше"
    }
}
```

---

8. Команды CLI

Запуск файла:

```
dark script.ds
```

С аргументами:

```
dark script.ds arg1 arg2
```

Интерактивный режим:

```
dark
```

С отладкой:

```
dark --debug script.ds
```

Проверка синтаксиса без выполнения:

```
dark --check script.ds
```

Справка:

```
dark --help
```

---

Лицензия

MIT License

Автор

Семён
