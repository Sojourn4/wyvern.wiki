```elixir
defprotocol Genes do
  @spec type(t) :: String.t()
  def phenotype(value) // one or two word description of result
  def new(value1, value2) // if you have two parents, use Wyvern.Gene.new(gene1, gene2)
  def new() // if it is wild caught, define your defaults. In the case of gender, it'll either be [:x, :y] or [:x, :x]
end
```
```elixir
defmodule Genes do
  def new([a, b], [c, d]) do
      case Enum.random(1..4) do
        1 -> [a, c]
        2 -> [a, d]
        3 -> [b, c]
        4 -> [b, d]
      end
  end
```

Each gene will have its own module, for example:

```elixir
defmodule Wyvern.Gene.Gender do
  defimpl Gene do
    def phenotype(gene) do
      case gene do/fair destroy
        [:x, :y] -> "male"
        [:x, :x] -> "female"
    end
    def new(gene1, gene2) do
      Wyvern.Gene.new(gene1, gene2)
    end
    def new() do
      Wyvern.Gene.new([:x, :x], [:x, :y])
    end
  end
end
```