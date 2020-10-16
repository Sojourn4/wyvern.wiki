There are going to be quite a few genes for these Wyverns. Below, they will be described in as much detail as possible. But first, lets explain how genes work in Wyvern.

For simplicity's sake, all genes will use some variant of Mendalian genetics. Each gene will have two alleles, represented by atoms: `[:a, :b]` Also, order of alleles doesn't matter: `[:a, :b]` is the same as `[:b, :a]`

Gene variants can be:
 - dominant
 - co-dominant
 - recessive

### Dominant
Dominant traits will be the most prominent, needing only one allele to show up. For example, the :y gene in gender:
[:x, :x] = female
[:x, :y] = male

### Co-dominant
Co-dominant traits "mix" with the normal type, such as the Anaconda (Conda) trait, which reduces or removes all pattern, depending on whether it is heterozygous or homozygous: (:n is normal, :c is conda)
[:n, :n] = normal
[:c, :n] = reduced pattern
[:c, :c] = removed pattern

### recessive
Recessive traits must have both alleles in order to show the trait, such as the Amelanistic trait (:n is normal, :a is amel)
[:n, :n] = normal
[:a, :n] = normal
[:a, :a] = Amelanistic

# Gender
## Alleles
 - :x (recessive)
 - :y (dominant)

## Phenotypes
[:x, :x] = female
[:x, :y] = male

# Melanin
## Alleles
 - :a (recessive)
 - :n (dominant)
 - :h (recessive)

## Phenotypes
[:a, :a] = albino (lack of melanin)
[:a, :n] = normal
[:a, :h] = normal
[:n, :n] = normal
[:n, :h] = normal
[:h, :h] = hypermelanistic (extra melanin)

# Yellow
## Alleles
 - :a (recessive)
 - :n (dominant)
 - :h (recessive)

## Phenotypes
[:a, :a] = axanthic
[:a, :n] = normal
[:a, :h] = normal
[:n, :n] = normal
[:n, :h] = normal
[:h, :h] = hyperxanthic (extra melanin)
 
