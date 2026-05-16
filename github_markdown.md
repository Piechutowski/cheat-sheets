# GitHub Markdown Syntax Reference

A single-file reference covering every feature GitHub renders in `.md` files.
Each section shows the source you'd write and a note about how it renders.
Open this file on GitHub to see the live rendering side-by-side with the source.

---

## Table of Contents

- [Headings](#headings)
- [Text formatting](#text-formatting)
- [Paragraphs and line breaks](#paragraphs-and-line-breaks)
- [Lists](#lists)
- [Task lists](#task-lists)
- [Links](#links)
- [Images](#images)
- [Blockquotes](#blockquotes)
- [Alerts (admonitions)](#alerts-admonitions)
- [Code](#code)
- [Tables](#tables)
- [Horizontal rules](#horizontal-rules)
- [Footnotes](#footnotes)
- [Math (LaTeX)](#math-latex)
- [Mermaid diagrams](#mermaid-diagrams)
- [Collapsible sections](#collapsible-sections)
- [Allowed inline HTML](#allowed-inline-html)
- [Theme-aware images](#theme-aware-images)
- [Emoji](#emoji)
- [GitHub-specific autolinking](#github-specific-autolinking)
- [Escaping special characters](#escaping-special-characters)
- [Comments (hidden text)](#comments-hidden-text)

---

## Headings

Use `#` for heading levels 1 through 6. The number of `#` characters sets the level.
Every heading auto-generates an anchor: lowercased, spaces become dashes, punctuation
stripped. So `## My Section` becomes `#my-section`.

```markdown
# H1 — page title
## H2 — major section
### H3 — subsection
#### H4
##### H5
###### H6
```

You can also use the underline style for H1 and H2, though the `#` form is more common:

```markdown
H1 underline style
==================

H2 underline style
------------------
```

---

## Text formatting

```markdown
**bold** or __bold__
*italic* or _italic_
***bold italic***
~~strikethrough~~
`inline code`
==highlighted text==   (NOTE: GitHub does NOT render this — it shows literally)
H<sub>2</sub>O         (subscript via HTML)
x<sup>2</sup>          (superscript via HTML)
<kbd>Ctrl</kbd>+<kbd>C</kbd>  (keyboard keys)
```

Renders as: **bold**, *italic*, ***bold italic***, ~~strikethrough~~, `inline code`,
H<sub>2</sub>O, x<sup>2</sup>, <kbd>Ctrl</kbd>+<kbd>C</kbd>.

---

## Paragraphs and line breaks

A blank line separates paragraphs.

```markdown
First paragraph.

Second paragraph.
```

For a hard line break inside a paragraph, end the line with two trailing spaces or
use a `<br>` tag:

```markdown
Line one.··
Line two.

Line one.<br>
Line two.
```

(The `··` represents two trailing spaces.)

---

## Lists

Unordered lists use `-`, `*`, or `+` (pick one and stay consistent):

```markdown
- First item
- Second item
  - Nested item (indent 2 spaces)
  - Another nested
    - Deeper nesting (indent 4 spaces)
- Third item
```

Ordered lists use numbers. The actual numbers don't matter — GitHub renumbers
sequentially — but using `1.` everywhere keeps diffs clean when you reorder:

```markdown
1. First
1. Second
1. Third
   1. Nested ordered
   1. Another nested
```

Mixed lists work too:

```markdown
1. Step one
   - Sub-bullet
   - Another sub-bullet
1. Step two
```

---

## Task lists

Checkboxes inside list items. On issue and PR comments these become clickable;
in `.md` files they render but aren't interactive.

```markdown
- [x] Done item
- [ ] Pending item
- [ ] Another pending
  - [x] Nested done
  - [ ] Nested pending
```

---

## Links

```markdown
[Inline link](https://example.com)
[Link with title](https://example.com "Hover text")
[Reference-style link][ref-id]
[Reference using link text itself][]
<https://autolink.example.com>
<email@example.com>

[ref-id]: https://example.com
[Reference using link text itself]: https://example.com
```

**Relative links inside the repo:**

```markdown
[See the contributing guide](./CONTRIBUTING.md)
[Source file](src/main.go)
[Section in this file](#headings)
[Section in another file](./other.md#some-section)
```

**Linking to specific lines of code in the repo:**

```markdown
[See line 42](./src/main.go#L42)
[Lines 10–20](./src/main.go#L10-L20)
```

---

## Images

Same syntax as links, with a leading `!`:

```markdown
![alt text](path/to/image.png)
![alt text](path/to/image.png "Hover title")
![reference style][img-ref]

[img-ref]: ./assets/diagram.png
```

**Sized images** require HTML:

```markdown
<img src="./assets/logo.png" alt="Logo" width="200">
<img src="./assets/banner.png" alt="Banner" width="100%">
```

**Linked images** wrap an image in a link:

```markdown
[![alt text](./thumb.png)](https://example.com)
```

---

## Blockquotes

Use `>` at the start of the line. Stack `>>` for nested quotes.

```markdown
> Single-line quote.

> Multi-line quote
> spanning two lines.

> Outer quote
>
> > Nested quote
> > with two lines.
>
> Back to outer.
```

Blockquotes can contain other markdown — lists, code, headings, even tables.

---

## Alerts (admonitions)

GitHub's special blockquote variants. Five types, each with its own color and icon.
The tag must be on its own line right after the `>`.

```markdown
> [!NOTE]
> Useful information that users should know, even when skimming.

> [!TIP]
> Helpful advice for doing things better.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

> [!NOTE]
> Note rendered in blue.

> [!TIP]
> Tip rendered in green.

> [!IMPORTANT]
> Important rendered in purple.

> [!WARNING]
> Warning rendered in yellow.

> [!CAUTION]
> Caution rendered in red.

---

## Code

**Inline code** with single backticks: `` `func main()` ``.

**Fenced code blocks** with triple backticks. Add a language tag for syntax highlighting:

````markdown
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, world!")
}
```
````

**Common language tags** GitHub highlights: `go`, `rust`, `c`, `cpp`, `python`,
`js` / `javascript`, `ts` / `typescript`, `java`, `kotlin`, `swift`, `ruby`,
`php`, `sh` / `bash` / `shell`, `html`, `css`, `json`, `yaml`, `toml`, `xml`,
`sql`, `dockerfile`, `makefile`, `diff`, `markdown`, `mermaid`.

**Diff blocks** are particularly useful for showing changes:

````markdown
```diff
- removed line
+ added line
  unchanged line
```
````

**Code with no highlighting** — leave the language tag empty:

````markdown
```
plain text, no highlighting
```
````

**Indented code** (4-space indent, legacy style — fenced blocks are preferred):

```markdown
    this is also a code block
    via 4-space indentation
```

**Showing a fenced block inside a fenced block** — wrap the outer block with four
backticks (or more) than the inner one uses. That's how every fenced example in
*this* file is shown.

---

## Tables

Pipe-delimited, with a separator row containing dashes. Colons in the separator
control alignment: `:---` left, `:---:` center, `---:` right.

```markdown
| Column 1   | Column 2 (center) | Column 3 (right) |
| :--------- | :---------------: | ---------------: |
| left-align | centered          |       right-align |
| `code`     | **bold**          |          *italic* |
| [link](#)  | normal            |             100.0 |
```

| Column 1   | Column 2 (center) | Column 3 (right) |
| :--------- | :---------------: | ---------------: |
| left-align | centered          |       right-align |
| `code`     | **bold**          |          *italic* |
| [link](#)  | normal            |             100.0 |

You don't need to align pipes visually — most editors do it for you. Tables
support inline markdown in cells (links, bold, italic, code, images) but **not**
block elements (no lists, no code blocks, no nested tables). To get a line break
inside a cell, use `<br>`.

---

## Horizontal rules

Three or more dashes, asterisks, or underscores on a line by themselves:

```markdown
---
***
___
```

All three render identically.

---

## Footnotes

```markdown
Here's a sentence with a footnote.[^1]

You can also use named footnotes.[^note]

[^1]: This is the first footnote definition.
[^note]: Named footnotes are easier to reorder. They can span
    multiple lines if you indent the continuation.
```

Footnotes render at the bottom of the document with auto-generated back-links.

---

## Math (LaTeX)

GitHub renders LaTeX via KaTeX.

**Inline math** uses single dollars: `$E = mc^2$` renders as $E = mc^2$.

**Block math** uses double dollars on their own lines:

```markdown
$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
```

Or a `math` fenced block:

````markdown
```math
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
```
````

> [!NOTE]
> If you need a literal dollar sign next to math, escape it as `\$` to keep KaTeX
> from grabbing it.

---

## Mermaid diagrams

Diagrams as text, rendered as SVG. Use a `mermaid` fenced code block.
Each example below shows the source first, then the live rendering.

### Flowchart

Source:

````markdown
```mermaid
flowchart LR
    A[Start] --> B{Decision}
    B -->|Yes| C[Do thing]
    B -->|No| D[Skip]
    C --> E[End]
    D --> E
```
````

Rendered:

```mermaid
flowchart LR
    A[Start] --> B{Decision}
    B -->|Yes| C[Do thing]
    B -->|No| D[Skip]
    C --> E[End]
    D --> E
```

Direction tags: `LR` left-to-right, `RL` right-to-left, `TB` / `TD` top-to-bottom,
`BT` bottom-to-top. Node shapes: `[rect]`, `(round)`, `([stadium])`, `[[subroutine]]`,
`[(database)]`, `((circle))`, `{diamond}`, `{{hex}}`, `[/parallelogram/]`.

### Sequence diagram

Source:

````markdown
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant DB as Database
    C->>S: Request
    S->>DB: Query
    DB-->>S: Rows
    S-->>C: Response
    Note over C,S: Connection closes
```
````

Rendered:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant DB as Database
    C->>S: Request
    S->>DB: Query
    DB-->>S: Rows
    S-->>C: Response
    Note over C,S: Connection closes
```

Arrow types: `->` plain, `-->` dashed, `->>` solid arrowhead, `-->>` dashed arrowhead,
`-x` lost message, `--x` dashed lost message.

### State diagram

Source:

````markdown
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: start
    Running --> Idle: stop
    Running --> [*]: shutdown
```
````

Rendered:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: start
    Running --> Idle: stop
    Running --> [*]: shutdown
```

`[*]` is the start/end pseudo-state. The `-v2` suffix selects the newer
state-diagram engine — always use it.

### Class diagram

Source:

````markdown
```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +eat()
        +sleep()
    }
    class Dog {
        +String breed
        +bark()
    }
    class Cat {
        +bool indoor
        +meow()
    }
    Animal <|-- Dog
    Animal <|-- Cat
```
````

Rendered:

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +eat()
        +sleep()
    }
    class Dog {
        +String breed
        +bark()
    }
    class Cat {
        +bool indoor
        +meow()
    }
    Animal <|-- Dog
    Animal <|-- Cat
```

Relationship arrows: `<|--` inheritance, `*--` composition, `o--` aggregation,
`-->` association, `..>` dependency, `..|>` realization.

### Entity-relationship diagram

Source:

````markdown
```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    PRODUCT ||--o{ LINE_ITEM : "ordered in"
    CUSTOMER {
        int id PK
        string name
        string email
    }
    ORDER {
        int id PK
        int customer_id FK
        date placed_at
    }
    LINE_ITEM {
        int order_id FK
        int product_id FK
        int quantity
    }
    PRODUCT {
        int id PK
        string name
        decimal price
    }
```
````

Rendered:

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    PRODUCT ||--o{ LINE_ITEM : "ordered in"
    CUSTOMER {
        int id PK
        string name
        string email
    }
    ORDER {
        int id PK
        int customer_id FK
        date placed_at
    }
    LINE_ITEM {
        int order_id FK
        int product_id FK
        int quantity
    }
    PRODUCT {
        int id PK
        string name
        decimal price
    }
```

Cardinality on each end of the relationship: `|o` zero or one, `||` exactly one,
`}o` zero or many, `}|` one or many.

### Gantt chart

Source:

````markdown
```mermaid
gantt
    title Project Schedule
    dateFormat YYYY-MM-DD
    section Design
    Research        :a1, 2026-01-01, 7d
    Mockups         :a2, after a1, 5d
    section Build
    Implementation  :b1, after a2, 14d
    Testing         :b2, after b1, 5d
    section Launch
    Deploy          :milestone, after b2, 0d
```
````

Rendered:

```mermaid
gantt
    title Project Schedule
    dateFormat YYYY-MM-DD
    section Design
    Research        :a1, 2026-01-01, 7d
    Mockups         :a2, after a1, 5d
    section Build
    Implementation  :b1, after a2, 14d
    Testing         :b2, after b1, 5d
    section Launch
    Deploy          :milestone, after b2, 0d
```

### Pie chart

Source:

````markdown
```mermaid
pie title Language usage
    "Go" : 45
    "C" : 25
    "Rust" : 20
    "Other" : 10
```
````

Rendered:

```mermaid
pie title Language usage
    "Go" : 45
    "C" : 25
    "Rust" : 20
    "Other" : 10
```

### Git graph

Source:

````markdown
```mermaid
gitGraph
    commit id: "init"
    commit id: "feat-a"
    branch develop
    checkout develop
    commit id: "feat-b"
    commit id: "feat-c"
    checkout main
    merge develop
    commit id: "release"
```
````

Rendered:

```mermaid
gitGraph
    commit id: "init"
    commit id: "feat-a"
    branch develop
    checkout develop
    commit id: "feat-b"
    commit id: "feat-c"
    checkout main
    merge develop
    commit id: "release"
```

### Mindmap

Source:

````markdown
```mermaid
mindmap
  root((Project))
    Frontend
      React
      CSS
    Backend
      Go
      Postgres
    DevOps
      Docker
      CI/CD
```
````

Rendered:

```mermaid
mindmap
  root((Project))
    Frontend
      React
      CSS
    Backend
      Go
      Postgres
    DevOps
      Docker
      CI/CD
```

### Timeline

Source:

````markdown
```mermaid
timeline
    title Language history
    1972 : C
    1983 : C++
    1991 : Python
    1995 : Java
         : JavaScript
    2009 : Go
    2015 : Rust
```
````

Rendered:

```mermaid
timeline
    title Language history
    1972 : C
    1983 : C++
    1991 : Python
    1995 : Java
         : JavaScript
    2009 : Go
    2015 : Rust
```

### User journey

Source:

````markdown
```mermaid
journey
    title User signup flow
    section Discovery
        Visit landing page: 5: User
        Read features: 4: User
    section Signup
        Click signup: 5: User
        Fill form: 2: User
        Verify email: 3: User
    section First use
        Open dashboard: 5: User
        Complete tutorial: 4: User
```
````

Rendered:

```mermaid
journey
    title User signup flow
    section Discovery
        Visit landing page: 5: User
        Read features: 4: User
    section Signup
        Click signup: 5: User
        Fill form: 2: User
        Verify email: 3: User
    section First use
        Open dashboard: 5: User
        Complete tutorial: 4: User
```

Scores are 1-5, representing how positive each step feels.

> [!NOTE]
> If a Mermaid block fails to parse, GitHub shows a syntax error in place of
> the diagram instead of crashing the page. The other content keeps rendering
> normally.

### A note on grammars and BNF

GitHub markdown has **no native BNF or EBNF rendering**. For grammar specs,
the convention used by Go's spec, Rust's reference, and most other language
docs on GitHub is a plain code block:

````markdown
```
expression  ::= term ( ("+" | "-") term )*
term        ::= factor ( ("*" | "/") factor )*
factor      ::= NUMBER | "(" expression ")"
```
````

Rendered:

```
expression  ::= term ( ("+" | "-") term )*
term        ::= factor ( ("*" | "/") factor )*
factor      ::= NUMBER | "(" expression ")"
```

You can also tag the block as `ebnf` for partial syntax coloring, but the plain
form is more portable and reads just as well.

---

## Collapsible sections

The single most useful HTML feature for long docs. Hides content behind a
clickable summary.

```markdown
<details>
<summary>Click to expand</summary>

Hidden content goes here. **Markdown works inside** — including code blocks,
lists, tables, everything.

```go
fmt.Println("hidden code")
```

</details>
```

> [!IMPORTANT]
> The blank lines around inner content matter. If you cram markdown directly
> against the `<summary>` or `</details>` tags, GitHub renders it as raw HTML
> instead of parsing it as markdown.

**Open by default:**

```markdown
<details open>
<summary>Already expanded</summary>

Visible from the start.

</details>
```

---

## Allowed inline HTML

GitHub sanitizes HTML but allows a useful subset:

| Tag                       | Use                                          |
| :------------------------ | :------------------------------------------- |
| `<details>` / `<summary>` | Collapsible sections                         |
| `<sub>` / `<sup>`         | Subscript / superscript                      |
| `<kbd>`                   | Keyboard keys                                |
| `<br>`                    | Line break inside a paragraph or table cell  |
| `<picture>` / `<source>`  | Theme-aware images (see next section)        |
| `<img>`                   | Sized or aligned images                      |
| `<a name="...">`          | Custom anchors (rarely needed)               |
| `<table>` / `<tr>` / `<td>` | When you need rowspan/colspan or block content in cells |
| `<div align="...">`       | Center or align a block (deprecated HTML but still works) |

Stripped silently: `<script>`, `<style>`, `<form>`, `<input>`, `on*` event
attributes, `style` attributes, anything that could execute JS.

---

## Theme-aware images

Show a different image depending on whether the viewer uses GitHub in light or
dark mode:

```markdown
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./assets/logo-light.png">
  <img alt="Logo" src="./assets/logo-light.png">
</picture>
```

The `<img>` fallback inside `<picture>` is required — that's what older renderers
and RSS feeds will use.

---

## Emoji

Two ways: paste actual Unicode emoji 🚀, or use shortcodes:

```markdown
:rocket: :+1: :tada: :warning: :fire: :sparkles: :bug: :memo:
```

Renders as: 🚀 👍 🎉 ⚠️ 🔥 ✨ 🐛 📝.

The full list lives at <https://github.com/ikatyang/emoji-cheat-sheet>.

---

## GitHub-specific autolinking

These only work on GitHub (not in plain markdown renderers), but they're
incredibly handy for project docs:

```markdown
#123                  → links to issue/PR #123 in this repo
GH-123                → same thing, alternative form
user/repo#123         → issue/PR in another repo
@username             → mentions a user (links to profile)
@org/team             → mentions a team
SHA (e.g. a1b2c3d4)   → autolinks to a commit if it looks like a SHA
```

---

## Escaping special characters

Prefix any markdown metacharacter with `\` to render it literally:

```markdown
\* not italic \*
\# not a heading
\[not a link\]
\`not code\`
\\ literal backslash
```

The full list of escapable characters: `` \ ` * _ { } [ ] ( ) # + - . ! | < > ``.

---

## Comments (hidden text)

HTML comments work and don't render. Useful for TODOs, notes-to-self, and
section markers that shouldn't appear in the output:

```markdown
<!-- This is a comment. It won't appear in the rendered output. -->

<!--
Multi-line comments
work too. Great for
TODOs and editorial notes.
-->
```

---

## Quick lookup: which features render where?

| Feature                    | README on GitHub | Issue/PR comments | GitHub Wiki | Plain CommonMark |
| :------------------------- | :--------------: | :---------------: | :---------: | :--------------: |
| Headings, lists, links     |        ✓         |         ✓         |      ✓      |        ✓         |
| Tables                     |        ✓         |         ✓         |      ✓      |        ✗         |
| Task lists                 |        ✓         |   ✓ (clickable)   |      ✓      |        ✗         |
| Strikethrough              |        ✓         |         ✓         |      ✓      |        ✗         |
| Syntax-highlighted code    |        ✓         |         ✓         |      ✓      |        ✗         |
| Alerts (`[!NOTE]`)         |        ✓         |         ✓         |      ✓      |        ✗         |
| Mermaid diagrams           |        ✓         |         ✓         |      ✓      |        ✗         |
| LaTeX math                 |        ✓         |         ✓         |      ✓      |        ✗         |
| Footnotes                  |        ✓         |         ✓         |      ✓      |        ✗         |
| Emoji shortcodes           |        ✓         |         ✓         |      ✓      |        ✗         |
| `<details>` collapsibles   |        ✓         |         ✓         |      ✓      |   ✓ (raw HTML)   |
| `#123` issue autolinks     |        ✓         |         ✓         |      ✓      |        ✗         |
| `@user` mentions           |        ✓         |         ✓         |      ✓      |        ✗         |

---

## Tips for single-file documentation

A few patterns that work well when your whole doc is one `.md` file:

1. **Build a manual TOC at the top** using anchor links. GitHub also auto-renders
   a TOC button in the file header on the website, but a hand-built one renders
   on every other markdown viewer too.
2. **Wrap long code samples in `<details>`** so the page stays scannable. Open
   them by default with `<details open>` if the example is core to the section.
3. **Use alerts for the "gotchas".** They draw the eye in a way bold text doesn't.
4. **Lean on tables for API surface summaries.** A function-name / signature /
   purpose three-column table reads faster than prose.
5. **Mermaid for any architecture, lifecycle, or state machine.** Text-based
   diagrams version-control cleanly and stay in sync with the code.
6. **Footnotes for asides** that would break the main narrative — caveats,
   credits, related-but-tangential context.

---

<!-- End of reference. Keep this file open in a tab while writing your own docs. -->