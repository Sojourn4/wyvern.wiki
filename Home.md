# Welcome to the wyvern wiki!

Basic structure:

Each game save will have a collection of **Wyverns**

## Wyverns
Wyverns are two-winged, two-legged dragons. Elixir-wise, these creatures are contained in the module `Wyvern.Wyvern`
```elixir
%Wyvern.Wyvern{
  id: // auto-incremented id number,
  name: // generated or user-inputted string
  clutch_id: // id of the clutch this wyvern came from
  dna: // %Wyvern.Dna{} struct
  death_date: // Date type
```

### Functions

#### pair/2
This takes two wyverns, one male and one female, and returns a clutch.

#### age/2
This takes one wyvern and the current date and returns the age since hatching. Uses Clutch.age/2

#### display/1
Nicely displays the viewable information about the wyvern passed in. Returns the same, unchanged wyvern (so that it can be inserted into a pipeline) Right now, it'll just `IO.inspect(wyvern)`

## Clutch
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

#### age/2
##### Specs
`age(Wyvern.Clutch(), Calendar.date()) :: integer()`  
Given the %Wyvern.Clutch{} and the current date (from Wyvern.Gamestate), return the days since then (use Date.diff/2)