# Overview
This wiki article explains what a ruleset is, as well as showing how to write one yourself.
# What is a Ruleset?
A _ruleset_ is the object referenced by Ct2 to give it its functionality. Specifically, it defines the set of _loops_ that Ct2 reads. A ruleset has the following properties: A _title_, and a list of _loops_, grouped in _sections_ which can be distributed on a number of _layers_.
## Title
The title of a ruleset is purely visual. When using Ct2's menus, most of the time a ruleset will be identified by this string.
## Loops
A loop is a small bit of logic that Ct2 uses to type special characters. A loop consists of an _entry symbol_, and all of the following _loop symbols_. Here's an example of a loop found in the `french` ruleset:
	`e: é → è → ê → ë`
This loop has an entry symbol `e` and the loop symbols are the last four characters **é**, **è**, **ê**, and **ë**. When you activate the loop with the entry character `e`, you will initially type the first loop symbol **é**, and successive times activating this loop you will go to the next. It is called a loop because you at the end, you end up going all the way back around. That is, if you have typed **ë** and then activate it, you will end up with **é**. An individual activation of this loop is called a step.

If you have ever used LINK! typeit.com, it is the same method.

It is important that you can step through these loops, and do so with your keyboard. Therefore the only entry symbols you should use are symbols readily available on your keyboard. Do not fret, you will not run out, see Layers.
## Sections
A section is a group of loops. It is nothing more than visual. It is meant to allow ruleset writers the option to separate their loops.
## Layers
A layer is the same in Ct2 like in anything else related to keyboards. It provides another set of keys to bind to different functionality. In Ct2's case, the base layer is _layer 0_ and subsequent layers are _layer 1, 2, 3_ and so on. Any loop _must_ be assigned a layer to activate on, but loops in the same section need not be on the same layer. A layer is assigned a modifier key combination via the Ct2 Settings window. In order to step through a loop in a given layer, press down the associated modifier keys and then type the entry symbol of that loop.
# How Do I Make My Own Ruleset?
Now that you hopefully understand the basics of what a ruleset is, you can start to write your own.
## `.yaml` Basics
Rulesets are encoded with YAML, a data serialization language similar to JSON. While it's not necessary, it might be helpful to take a look: LINK!
## Features of a Ruleset in a File
This is the ruleset from the French keyboard preset `french.yaml`:
```yml
title: french
layers: 2
sections:
  characters:
    - 0 a: [à, â, æ]
    - 1 A: [À, Â, Æ]
    - 0 c: [ç]
    - 1 C: [Ç, €]
    - 0 e: [é, è, ê, ë]
    - 1 E: [É, È, Ê, Ë]
    - 0 u: [ù, û, ü]
    - 1 U: [Ù, Û, Ü]
```
- The `title` key holds the title of the ruleset.
- The `layers` key is a little more complicated: This number should be the maximum number of layers that this ruleset uses. Because layers start at 0, the actual value should be _at least_ one more than the highest numbered layer.
* The value to the `sections` key is another object. Each key in this sub-object is the name of a section, and the value associated with that key is a list of loops. In this ruleset, there is only one section, but you could theoretically have as many as you want, assuming there are no duplicates.
#### Writing Loops
Writing loops is slightly confusing. Each loop is an object, composed of one key and one value. For example, let's look at a small section of the `french.yaml` file: `0 e: [é, è, ê, ë]`
* The key is `0 e`. This is the layer number for this specific loop, a space, and then the entry symbol. These must be separated by a space and it must have a number, even if it's 0. If multiple loops have the same entry symbol and layer, one of them will be ignored.
* The value is `[é, è, ê, ë]`, which is the list of loop symbols, separated by commas.

## Tips for Ruleset Writing
* Some characters have special meaning in YAML. Using an editor that can do syntax highlighting is useful, such as VS Code. To fix these issues, it's possible to add explicit quotations around text to ensure that it's read as a string literal.