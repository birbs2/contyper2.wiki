This wiki article explains what a ruleset is, as well as showing how to write one yourself.
# What is a Ruleset?
A _ruleset_ is the object referenced by Ct2 to give it its functionality. Specifically, it defines the set of _loops_ that Ct2 reads. A ruleset is encoded in a `.yaml` file.
## Anatomy of a Ruleset
As an example, let's look at the code for the preset `french.yaml`.
```
title: french
layers: 2
sections:
  characters:
    - 0 a: [à, â, æ]
    - 0 c: [ç]
    - 0 e: [é, è, ê, ë]
    - 0 u: [ù, û, ü]
  symbols:
    - 1 c: [€]
```
* Every ruleset has a title, the value to the `title` key. Your ruleset will show up with this name.
* The `layers` key describes the number of layers this ruleset _can_ use. Layers start at 0 (see layers, later in this page), therefore to have the right number you must have one larger than the highest layer. The actual number can be higher than this, but it cannot be lower. There's no reason for it to be higher though.
* The acutal meat of the ruleset is under the `sections` key. The value assigned to this key should be another object. Each key-value pair of this sub-object is a section, which is only for visual purposes and has no effect on the actual