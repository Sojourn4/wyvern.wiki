```elixir
defprotocol Gene do
  @spec type(t) :: String.t()
  def phenotype(value)
  def new(value)
end
```

Each gene will have its own module, for example:

```elixir
defmodule Wyvern.Genes.Gender do
  defimpl Gene do
    def phenotype(gene) do
      case gene do
        [:x, :y] -> "male"
        [:x, :x] -> "female"
    end
    def new([a, b], [c, d]) do
      case Enum.random(1..4) do
        1 -> [a, c]
        2 -> [a, d]
        3 -> [b, c]
        4 -> [b, d]
      end
     end
    def new() do
      case Enum.random(1..2) do
        1 -> [:x, :x]
        2 -> [:x, :y]
      end
    end
  end
end
```