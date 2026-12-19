# Article template

Every article covers one concept and uses these sections in this order. Leave
out a section only if it truly doesn't apply. "See also" and "References" are
never optional.

Copy the block below to start a new article. File it according to {doc}`index`.

````markdown
(topic-label)=
# Topic name

One or two sentences: what this is and what problem it solves.

## Intuition

The idea in words and pictures, before any algebra. What would you tell
someone at a whiteboard?

## Prerequisites

Links to the articles this one builds on: {ref}`other-label`.

## Derivation

Assumptions first, then the derivation, step by step. Justify each move. Don't
skip algebra that took effort to work out. Number the results that the code
implements:

$$
...
$$ (eq-topic-result)

## Numerical considerations

Conditioning, singularities, degenerate inputs, stability. What goes wrong in
floating point, and how the implementation guards against it.

## Implementation

Design decisions and how the code maps to the derivation. Name the equation
each function implements and embed the code:

```{literalinclude} ../topic.hpp
:language: cpp
:start-after: "[doc:topic]"
:end-before: "[/doc:topic]"
```

Testing strategy: oracles, invariants, and edge cases. Link the test file.

## Examples

Worked examples by hand, plus pointers to runnable targets in `examples/`.

## Exercises

Problems to work, by hand or in code, one `exercise` block each. Give each a
short title naming its source ("HW 1 §2.A", "Note 1, Problem 2", "Coding")
and `:nonumber:`, since numbers would run across the whole wiki. Cite course
and textbook problems by source and number, with a link, rather than copying
them. For coding exercises, name the target to build. Label each one
`topic-label-ex-short-name`, and link to one with explicit text:
`` {ref}`HW 1 §2.A <topic-label-ex-short-name>` ``. A worked solution goes
in a `solution` block right after its exercise, collapsed with
`:class: dropdown`. Keep the heading, even if empty, until the article is
finished.

```{exercise} HW 1 §2.A
:label: topic-label-ex-short-name
:nonumber:

ROB 530 [Homework 1](https://github.com/UMich-CURLY-teaching/UMich-ROB-530-public/blob/main/homework/homework-01/NA568_HW1_W22.pdf), §2.A: what the problem asks, in a few words.
```

```{solution} topic-label-ex-short-name
:class: dropdown

The worked solution.
```

## See also

- {ref}`related-label`: one line on how it relates

## References

{cite}`key` for specific claims. Books and papers go in `docs/references.bib`.

````

## Writing rules

- **Use symbols from {ref}`notation`.** Add any new symbol there when it is
  first introduced.
- **Define glossary terms on first use** with `` {term}`Term` ``, and add new
  terms to the {doc}`/docs/glossary`.
- **Link generously.** Every concept mentioned that has an article gets a link,
  in the text where it appears and in "See also".
- **Directives use backtick fences** (```` ```{exercise} ````), and links inside
  them are inline: a directive's body is parsed on its own, so it can't see
  reference-style link definitions elsewhere in the file.
- **Write it to be read later.** Say why each step holds, not only what the step
  is.
- **Structural topics** (a state machine, a behavior tree) have a model to work
  out rather than equations to derive. Their articles title the Derivation
  section "Model" and leave out "Numerical considerations".
