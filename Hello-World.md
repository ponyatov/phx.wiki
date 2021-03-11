В качестве образца вы можете использовать готовый проект этой веб-книги:

```
$ git clone -o gh https://github.com/ponyatov/phx ~/phx
$ cd ~/phx ; make install
```

Но пожалуй логичнее будет взять один из таториалов по платформе `Phoenix` 
* [Phoenix Framework Tutorial Part 1 (elixir part 6)](https://www.youtube.com/watch?v=irDC1nWKhZ8)

и пройти по первым типовым шагам создания примитивного веб-приложения:

```
$ cd ~/phx
$ mix phoenix.new hello
```
```
** (Mix) The task "phoenix.new" could not be found
Note no mix.exs was found in the current directory
```
Ошибка возникает если у вас ещё не установлены шаблоны проектов: https://hexdocs.pm/phoenix/installation.html#phoenix

```
$ mix archive.install hex phx_new 1.5.8
$ mix phoenix.new hello
```

Платформа `Phoenix` создавалась руби-программистами как Rails-on-Elixir, полная функциональная замена Ruby-on-Rail с исправлением многих проблем Ruby (в основном скорость работы).


