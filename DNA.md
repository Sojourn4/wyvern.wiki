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
`new() :: Dna())`  
For each gene, make a new one, using its specific version of new

### new/2
#### Specs
`new(Dna(), Dna()) :: Dna())`  
For each gene, make a new one, using its specific version of new

### phenotype/1
#### Specs
`phenotype(Dna()) :: string()`
Given a DNA, return a nicely formatted sentence/phrase describing the Wyvern's visual appearance
#### Examples
```elixir
iex(1)> Wyvern.Dna.phenotype(%Wyvern.Dna{gender: [:x, :x], melanin: [:a, :a]})
"female albino"
iex(2)> Wyvern.Dna.phenotype(%Wyvern.Dna{gender: [:x, :y], melanin: [:n, :n]})\
"male normal"
```
