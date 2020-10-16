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
  defimpl Gene, for: 