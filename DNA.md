Wyvern.Dna will contain the tools for interacting with a string of DNA as a whole, passing the actual gene manipulation to 

Each tool will take a list containing one of each of the Gene types.

```elixir
defmodule Wyvern.Dna do
  defstruct gender: Wyvern.Gene.Gender.new(), melanin: Wyvern.Gene.Melanin.new()

  def new() do
    %Wyvern.Dna{}
  end
  def new(dna1, dna2) do
    %Wyvern.Dna{
      gender: Wyvern.Gene.Gender.new(dna1.gender, dna2.gender)
      melanin: Wyvern.Gene.Melanin.new(dna1.melanin, dna2.melanin)
    }
  end
```

## Functions
### new/0
#### Specs
`new() :: list())`  
For each gene, make a new one, using its specific version of new

### new/2
#### Specs
`new(list(), list()) :: list())`  
For each gene, make a new one, using its specific version of new


