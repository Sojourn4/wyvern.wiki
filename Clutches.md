# Clutch
Clutches are collections of wyverns that were laid by a set of parents. It keeps the date for paired, laid, hatched, as well as father, mother.

```elixir
%Wyvern.Clutch{
  id: // auto-incremented id number,
  father: // %Wyvern.Wyvern{},
  mother: // %Wyvern.Wyvern{},
  paired: // Date - This is the date that the father and mother were mated
  laid: // Date - this is the date the mother will/did lay her eggs
  hatched: // Date - this is the date the eggs all hatch
  wyverns: [] // list containing all the %Wyvern.Wyvern{} in this clutch
```
## Functions
### age/2
#### Specs
`age(Wyvern.Clutch(), Calendar.date()) :: integer()`  
Given the %Wyvern.Clutch{} and the current date (from Wyvern.Gamestate), return the days since then (use Date.diff/2)