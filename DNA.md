Wyvern.Dna will contain the tools for interacting with a string of DNA as a whole, passing the actual gene manipulation to Wyvern.Gene

```elixir
%Wyvern.Dna{
  gender: [_, _] // :x or :y
  melanin: [_, _] // :h (hypomelanistic - extra melanin/black), :n (normal), :a (amelanistic, albino, lacking melanin/black)
  yellow: [_, _] // :h, :n, :a
  conda: [_, _] // :n, :c (conda)
}

#WIP