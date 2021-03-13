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
Ошибка возникает потому что генератор проектов обновился, или у вас ещё не установлены шаблоны проектов: https://hexdocs.pm/phoenix/installation.html#phoenix

```
$ mix archive.install hex phx_new 1.5.8
$ mix phx.new hello
```
```
* creating hello/config/config.exs
* creating hello/config/dev.exs
* creating hello/config/prod.exs
* creating hello/config/prod.secret.exs
* creating hello/config/test.exs
...

Fetch and install dependencies? [Yn] Y
* running mix deps.get
* running mix deps.compile
* running cd assets && npm install && node node_modules/webpack/bin/webpack.js --mode development

We are almost there! The following steps are missing:

    $ cd hello

Then configure your database in config/dev.exs and run:

    $ mix ecto.create

Start your Phoenix app with:

    $ mix phx.server

You can also run your app inside IEx (Interactive Elixir) as:

    $ iex -S mix phx.server

ponyatov@debian:~/phx$ 
```

Платформа `Phoenix` создавалась руби-программистами как *Rails-on-Elixir*,
полная функциональная замена *Ruby-on-Rails* с исправлением многих проблем Ruby
(в основном скорость работы). Как следствие этого, даже для пустого проекта нам
придется разгрести ворох файлов, чтобы понять как устроено типичное
*Phoenix-приложение*. 

Ну так, для запаха -- просто структура каталогов:

```
hello/
    priv/
        gettext/
            en/
                LC_MESSAGES
        repo/
            migrations
        static/
            js
            images
            css
    config
    lib/
        hello
        hello_web/
            views
            templates/
                page
                layout
            channels
            controllers
    test/
        hello_web/
            views
            channels
            controllers
        support
    assets/
    deps/
    _build/
```

[[Из чего состоит веб платформа?]]

### файл описания модуля

[[mix.exs]]

[[mix deps.get]]
