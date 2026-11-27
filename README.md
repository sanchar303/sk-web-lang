<div align="center">
  <img src="favicon.png" alt="SK Web Lang" width="72" height="72" />
  <h1>SK Web Lang</h1>
  <p>A browser-based programming language, IDE, and standalone web app exporter built in a single <code>index.html</code> file.</p>
  <p>
    <a href="#features">Features</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#language-syntax">Language Syntax</a> •
    <a href="#built-in-functions">Built-in Functions</a>
  </p>
</div>

---

## Project Structure

```text
├── index.html      # Complete browser IDE, lexer, parser, runtime, and .html exporter
└── favicon.png     # Application and virtual window icon
```

---

## Features

- **Single-File Architecture:** Runs directly in any browser from `index.html` with zero backend or build setup.
- **Workspace:** Split-screen editor with live syntax highlighting, line numbers, error line markers, quick keyword chips, and a virtual execution window.
- **Categorized Navigation:**
  - **Workspace:** Live `.sk` code editor and interactive runtime window.
  - **Examples:** Ready-to-run presets grouped under `Basics`, `Branching`, `Loops`, `Functions`, and `Voice & Run`.
  - **Syntax:** Reference cards grouped under `Window & I/O`, `Variables`, `Conditions & Loops`, `Functions`, and `Built-ins` with one-click insertion.
  - **Tokens:** Live lexer token stream inspector displaying token types, values, and line numbers.
- **Interactive I/O & Speech:** Inline terminal prompts for user input and browser text-to-speech (`speak`) via the Web Speech API.
- **Standalone Web Export:** Export any `.sk` program into a self-contained `.html` file (`File → Export .html`).

---

## Quick Start

1. Clone or download this repository.
2. Keep `index.html` and `favicon.png` in the same folder.
3. Open `index.html` in your browser (or deploy directly to GitHub Pages, Cloudflare Pages, or Netlify).

### Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `F5` | Run current `.sk` program |
| `Ctrl + N` | New `.sk` file |
| `Ctrl + O` | Open `.sk` file from disk |
| `Ctrl + S` | Save `.sk` file |
| `Tab` | Insert 4 spaces |

---

## Language Syntax

### Comments & Indentation
- Single-line comments begin with `//`.
- Code blocks use consistent indentation (`spaces` or `tabs`).
- Strings support `\n`, `\t`, `\"`, `\'`, and `\\` escapes.

```sk
// Single-line comment
```

### Window Header & Icon (`head`, `with`)
Sets the virtual window title (and exported `.html` page title) with an optional icon path. Must be declared at the top level.

```sk
head 'My SK App'
head 'My SK App' with 'favicon.png'
```

### Output, Line Breaks, Speech & Commands (`say`, `line`, `speak`, `run`)
- `say` prints one or more space-separated expressions concatenated on a line.
- `line` prints `1` blank line, or `line <count>` prints `<count>` blank lines.
- `speak` speaks text aloud using browser speech synthesis.
- `run` executes built-in shell commands (`echo`, `date`, `time`, `whoami`, `ver`, `cls`/`clear`, `dir`/`ls`) or captures their output in an expression.

```sk
say 'Hello, ' user '!'
line
line 2
speak 'Hello from SK Web Lang'

run 'echo Ready'
store run 'date' into today
say 'Date: ' today
```

### Variables, Input Prompts & Compound Store (`store`, `into`, `in`)
Both `into` and `in` are supported.
- **Double quotes (`"..."`)** evaluate as string literals.
- **Single quotes (`'...'`)** directly before `into`/`in` prompt the user for input in the runtime window (numeric responses automatically convert to numbers).

```sk
store 10 into count
store "SK Web Lang" in title
store True into active

// Interactive input prompt
store 'Enter your name: ' into user

// Compound prefix mutations
store + 5 into count
store - 2 into count
store * 3 into count
store / 2 into count
store % 4 into count
```

### Data Types & Operators
- **Types:** Numbers, Strings, Booleans (`True` / `true`, `False` / `false`).
- **Arithmetic:** `+`, `-`, `*`, `/`, `%`, unary `-` (`+` concatenates if either operand is a string).
- **Comparison:** `==`, `!=`, `<`, `<=`, `>`, `>=`.
- **Logical:** `and`, `or`, `not`.

### Conditionals (`False`, `end`)
A condition expression followed by an indented block starts an `if` branch. `False <cond>` acts as `else if`, bare `False` acts as `else`, and `end` optionally closes the block.

```sk
score >= 90
    say 'Grade: A'
False score >= 75
    say 'Grade: B'
False
    say 'Grade: C'
end
```

### Loops (`repeat`)
Supports fixed-count loops and stepped conditional loops (`repeat a:<var> (<cond>) store ...`):

```sk
// Fixed count loop
repeat 3
    say 'Step'
end

// Stepped conditional loop (auto-initializes i to 0 if undeclared)
repeat a:i (i <= 5) store + 1 into i
    say i
end
```

### Functions (`make`, `back`, `end`)
Define top-level functions with `make`, return values with `back` (or `return`), and close with `end`.

```sk
make factorial(n)
    n <= 1
        back 1
    end
    back n * factorial(n - 1)
end

say '5! = ' factorial(5)
```

---

## Built-in Functions

| Function | Args | Description |
| :--- | :--- | :--- |
| `add(a, b)` | 2 | Adds `a` and `b` (or concatenates strings) |
| `sub(a, b)` | 2 | Subtracts `b` from `a` |
| `mul(a, b)` | 2 | Multiplies `a` and `b` |
| `div(a, b)` | 2 | Divides `a` by `b` |
| `mod(a, b)` | 2 | Remainder of `a / b` |
| `pow(a, b)` | 2 | Raises `a` to the power of `b` |
| `sqrt(x)` | 1 | Square root of `x` |
| `abs(x)` | 1 | Absolute value of `x` |
| `round(x)` | 1 | Rounds `x` to the nearest integer |
| `min(a, b)` | 2 | Smaller of `a` and `b` |
| `max(a, b)` | 2 | Larger of `a` and `b` |
| `len(s)` | 1 | Character length of `s` |
| `upper(s)` | 1 | Uppercase string |
| `lower(s)` | 1 | Lowercase string |
| `str(x)` | 1 | Converts `x` to string |
| `num(x)` | 1 | Converts `x` to number |

---

<div align="center">
  <sub>© 2026 <a href="https://github.com/sanchar303">Sanchar Koirala</a> | All rights reserved</sub>
</div>
