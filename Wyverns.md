Wyverns are two-winged, two-legged dragons. Elixir-wise, these creatures are contained in the module `Wyvern.Wyvern`
```elixir
%Wyvern.Wyvern{
  id: // auto-incremented id number,
  name: // generated or user-inputted string
  clutch_id: // id of the clutch this wyvern came from
  dna: // %Wyvern.Dna{} struct
  death_date: // Date type
```

## Functions

### new/2
Takes two wyverns, returns a new wyvern. Passes most of the work to Dna.new()

### pair/2
This takes two wyverns, one male and one female, and returns a clutch.

### age/2
This takes one wyvern and the current date and returns the age since hatching. Uses Clutch.age/2

### display/1
Nicely displays the viewable information about the wyvern passed in. Returns the same, unchanged wyvern (so that it can be inserted into a pipeline) Right now, it'll just `IO.inspect(wyvern)`