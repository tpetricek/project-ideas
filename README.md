# Tomas' project ideas

These are various project ideas that I'd love someone to work on! This is a less polished version of the [project ideas page](https://d3s.mff.cuni.cz/students/topics/) for my students, because I want something that will be (even) easier to update as I collect ideas. 

Some of the project ideas below are more suitable for undergraduate (Bc.) theses, some are more elaborate and may be a better fit for graduate (Mgr.) students or even PhD. Some are also possibly too wacky to be useful for any of these, but I like them anyway. If you are curious about any of those, get in touch and we can figure out how to adapt them.

:mortar_board: This is a "serious" academic topic  
:collision: This is a bit more experimental idea   
:1234: This is a more theoretical project   
:iphone: This is more about human-computer interaction and design

## Document-oriented programming systems

Document-oriented programming systems are systems where programming is done by interacting with some kind of document that contains data and code. See [draft paper](https://github.com/d3sprog/design-choices/blob/master/paper.pdf) that explains the idea. One particular system I've worked on is [Denicek](https://dl.acm.org/doi/10.1145/3746059.3747646).

### Rethinking conflict resolution in Denicek :mortar_board:

In Denicek, document is represented as a sequence of edit operations (a bit like git commits). There can be branches in the history and Denicek can merge histories (a bit like git rebase). The current implementation sort of works - but it could be a lot cleaner. For example, it should guarantee that edits that change data can be safely merged with edits that change document structure. 

### Formalizing conflict resolution in Denicek :mortar_board: :1234:

Extending the above, an interesting challenge is to use some suitable programming language theory formalism and actually prove that certain merge operations behave in a reasonable way (e.g. merging _e1_ into _e2_ is the same as merging _e2_ into _e1_). This property could be formalized using a proof assistant like Lean, Agda or Rocq.

### More complete implementation of BootstrapLab :collision: :iphone:

The [BootstrapLab project](https://tomasp.net/academic/papers/self-sustainability/onward.pdf) is an attempt to implement a self-sustainable system in a document - that is, a system that can be improved from within itself. The document contains a small "assembler" and on top of that, the rest of the system (including GUI and high-level language) is built. But the we only have a very incomplete prototype and need a more complete implementation!

## Tiny programming systems

The aim is to implement a small version of a programming system to clearly illustrate 
some central idea of the system. For example, see my [Commodore 64 BASIC 
demo](https://tomasp.net/commodore64/).

### Language with flexible syntax (Tiny Smalltalk 72) :collision:

In Smalltalk 72, a method defined a parser for the message sent to it (method arguments)
and so you could call methods with arbitrary syntactic structures as arguments. This 
means, for example that `if a>10 then "big" else "small"` can be seen as sending an
`if` message consisting of expression, the `then` keyword, another expression etc.

### Minimal programmable editor (Tiny Vim) :collision:

What would be the smallest fully programmable text editor? Design a system where everything is done through a customizable keybinding. So, if you hit `e` to enter edit mode, this triggers a function which changes keybindings to bindings that edit the text. Users can customize the editor by defining their own logic from within the editor.

### On-the-fly programming for Elm architecture :collision: :iphone:

Normally, you first write code and then run it. But what if you started program with holes and, only when the program tries to execute the hole, had to fill the actual implementation? The idea is to do this for the [Elm architecture](https://guide.elm-lang.org/architecture/). You define the state of your application and rendering, but empty logic. When some event is triggered, you fill in the logic for the particular case that needs to be handled - eventually constructing a complete program.

## Educational tools

### Tutor for statically-typed OO language misconceptions :mortar_board: :iphone:

[SMoL tutor](https://blog.brownplt.org/2024/04/12/behavior-misconceptions.html) is a project that teaches students basic programming language ideas by asking them about program behaviour. It is based on understanding "misconceptions" that students may have about how basic things like variables work. Are there similar misconceptions for more advanced language features in statically-typed object-oriented languages like C# and Java? Can we create a similar tool for C# and Java coruses at MFF?

## Theorem provers

Our group also has various projects related to interactive theorem provers. Check out 
[Pablo's work](https://pablogician.refl.fr/) and a [Jan's position paper](https://arxiv.org/abs/2409.13872). We can think about various projects in this space. The following are some possible ideas, but may depend on whether our prototypes are in the right state!

### Interactive GUI for tactic-based theorem proving :collision: :iphone:

In tactic-based theorem provers (like Rocq), proofs are constructed by invoking tactics to construct a proof. This is typically done through a text-based interaface. We would like to build an interactive GUI that lets users construct proofs, but also suggests tactics that make sense in a given context.

### Refactoring between tactic-based and term-based proofs :mortar_board: :1234:

In some theorem provers (like Lean), you can write proofs in two different styles - either as a sequence of tactic invocations, or as a term that provides the proof. The idea is to build a tool that will make it possible to refactor between the two representations.

## Critical software artifacts

In post-modern architecture, architects often use the language of architecture (buildings and plans) to express critical comment about architecture. See the examples at the start of my [article about the topic](https://tomasp.net/architecture/). Can software do something like this as well? We can look at various esoteric languages through this perspective, but perhaps there are more serious projects that one could build...

## Fancy type systems

### Applications of graded types :mortar_board: :1234:

Graded type systems (like the one in [Granule](https://granule-project.github.io/)) can
track how many times a variable can be used. This has been used for things like information flow tracking or program synthesis. Two potential other use cases for this is system is avoiding "1+N selects" problem in ORM (by preventing N reuses of the result) or avoiding side channel leakage (by making sure that loops do not terminate early).

## Data science tooling

The general idea is that we need better languages and tools for programming that happens when data scientists write code to explore data, for example in languages like R or tools like Jupyter notebooks. The [PRIMUS grant](https://d3s.mff.cuni.cz/projects/primus24/) has some more information.

### Types for data frame operations :mortar_board: :1234:

The primary data structure in data exploration is the data frame - a table of data with named columns. Many operations do interesting transformations on data frames, for example by dropping columns, adding columns, changing their types, etc. We want a type system that can track this!

### Integrating runtime and static type information :mortar_board:

When you open a Jupyter notebook, you do not know much about the type of anything. It may read data from some CSV file and so the types would depend on what's in the file. But once the user runs the first cell with the loading code, we know what the types are and we can check the rest of the notebook for errors using this information.

### Explaining program execution :mortar_board: :iphone:

When a data science script produces some unexpected result, it would be great if we could ask why that happened. The [Fluid project](https://f.luid.org/) does something like this and is able to track what data contributes to values that we see in a chart. Can we do something like this more generally, or perhaps provide a more detailed explanation?

### Fuzzing data frame functions with LLMs :mortar_board:

Fuzzing is a technique where function is called with some suitable randomly generated input, created in a way that it tests whether the function works correctly. It would be interesting to use fuzzing to figure out what the behaviour of functions in the standard library is (and whether it matches a given type signature). We could try generating suitable inputs using LLMs, to get better coverage of typical scenarios.


