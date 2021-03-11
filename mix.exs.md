#  `mix.exs`
## файл описания модуля (проекта, библиотеки)

```elixir
defmodule Hello.MixProject do
  use Mix.Project

  def project do
    [
      app: :phxbook,
      version: "0.0.1",
      elixir: "~> 1.7",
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
