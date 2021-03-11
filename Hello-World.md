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

Платформа `Phoenix` создавалась руби-программистами как Rails-on-Elixir, полная функциональная замена Ruby-on-Rail с исправлением многих проблем Ruby (в основном скорость работы). Как следствие этого, даже для пустого проекта нам придется разгрести ворох файлов, чтобы понять как устроено типичное Phoenix-приложение. 




hello/
hello/priv
hello/priv/gettext
hello/priv/gettext/en
hello/priv/gettext/en/LC_MESSAGES
hello/priv/repo
hello/priv/repo/migrations
hello/priv/static
hello/priv/static/js
hello/priv/static/images
hello/priv/static/css
hello/config
hello/lib
hello/lib/hello
hello/lib/hello_web
hello/lib/hello_web/views
hello/lib/hello_web/templates
hello/lib/hello_web/templates/page
hello/lib/hello_web/templates/layout
hello/lib/hello_web/channels
hello/lib/hello_web/controllers
hello/test
hello/test/hello_web
hello/test/hello_web/views
hello/test/hello_web/channels
hello/test/hello_web/controllers
hello/test/support
