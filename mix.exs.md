#  `mix.exs`
## файл описания модуля (проекта, библиотеки)

```elixir
defmodule Hello.MixProject do
  use Mix.Project

  def project do
    [
      app: :phxbook,
      version: "0.0.1",
      elixir: "~> 1.7", # Phoenix compat
      deps: deps()
    ]
  end

  # modules will be run on `mix run`
  def application do
    [
      extra_applications: [:logger]
    ]
  end

  # libs from https://hex.pm
  defp deps do
    []
  end
end
```

Описание проекта состоит минимум из трёх частей
* `project` параметры проекта
* `application` настройки запуска приложения через [[mix run]]
* `deps` зависимости от внешних библиотек

Как видите, все настройки реализуются на языке Эликсир в виде обычных функций -- для этого не нужны никакие парсеры и слоноконфиги в странных форматах типа `.yaml` и `.xml`. Сам язык вполне способен справиться не только с описанием настроек в виде структур данных, но и в некоторых случаях может выполнить несколько *функций для вычисления настроек*.

