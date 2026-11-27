<div align="center">
  <img src="favicon.png" alt="SKLang" width="76" height="76" />
  <h1>SKLang &amp; SK Web Lang</h1>
  <p>
    An indentation-based programming language that compiles to native Windows executables (<code>.exe</code>) and runs directly in the browser.
  </p>
  <p>
    <a href="#quick-start">Quick Start</a> •
    <a href="#toolchain">Toolchain</a> •
    <a href="#language-reference">Language Reference</a> •
    <a href="#built-in-functions">Built-in Functions</a>
  </p>
</div>

---

## Toolchain

| File | Component | Description |
| :--- | :--- | :--- |
| `index.html` | **SK Web Lang** | Single-file browser IDE and runtime featuring a synchronized syntax-highlighted editor, virtual execution window, live token inspector, categorized syntax/example browser, and standalone `.html` app exporter. |
| `compiler.bat` | **SKLang Compiler v2.2** | Self-bootstrapping Windows compiler powered by `.NET Framework csc.exe`. Compiles `.sk` source files into standalone native `.exe` binaries with automatic PNG-to-ICO icon embedding. |
| `skide.bat` | **SK IDE** | Self-bootstrapping Windows desktop IDE (WinForms) with syntax highlighting, line-numbered gutter, embedded compiler backend, and `F5` compile-and-run execution. |
| `favicon.png` | **App Icon** | Default icon used across SK Web Lang, SK IDE, and compiled executables. |

```text
                        ┌──────────────────────┐
                        │     program.sk       │
                        └──────────┬───────────┘
                                   │
                 ┌─────────────────┴─────────────────┐
                 ▼                                   ▼
   ┌───────────────────────────┐       ┌───────────────────────────┐
   │  compiler.bat / skide.bat │       │        index.html         │
   │  (.NET C# Code Generator) │       │  (Browser Lexer/Runtime)  │
   └─────────────┬─────────────┘       └─────────────┬─────────────┘
                 ▼                                   ▼
   ┌───────────────────────────┐       ┌───────────────────────────┐
   │        program.exe        │       │   Live Window / .html     │
   └───────────────────────────┘       └───────────────────────────┘
```

---

## Quick Start

### 1. Browser (`index.html`)
Open `index.html` in any modern browser—no build step, server, or external runtime required.
- Write `.sk` code in **Workspace** and press `F5` (or click **Run**) to execute.
- Browse presets in **Examples**, insert templates from **Syntax**, or inspect the lexer stream in **Tokens**.
- Use **File → Export .html** to bundle any `.sk` program into a standalone HTML application.

### 2. Windows CLI Compiler (`compiler.bat`)
Requires Windows with `.NET Framework v4.0.30319` (`csc.exe`). Source files must use the `.sk` extension.

```bat
:: Compile program.sk into program.exe
compiler.bat program.sk

:: Compile and immediately run the generated .exe
compiler.bat program.sk -r
```

### 3. Windows Desktop IDE (`skide.bat`)
Double-click `skide.bat` or pass a `.sk` file path from the terminal:

```bat
skide.bat
skide.bat program.sk
```

| Shortcut | Action |
| :--- | :--- |
| `F5` | Save, compile, and launch `.exe` |
| `Ctrl + N` | New `.sk` file |
| `Ctrl + O` | Open `.sk` file |
| `Ctrl + S` | Save `.sk` file |
| `Ctrl + Shift + S` | Save As |

---

## Language Reference

### Comments & Structure
- Single-line comments start with `//`.
- Blocks are defined by consistent indentation (`spaces` or `tabs`).
- Strings support `\n`, `\t`, `\"`, `\'`, and `\\` escape sequences.

```sk
// Single-line comment
```

### Window Header & Icon (`head`, `with`)
Sets the console/window title and embeds a custom icon (`.png`, `.ico`, etc.) into the compiled `.exe` or web window. Must be placed at the top level of the file.

```sk
head 'My SK App'
head 'My SK App' with 'favicon.png'
```

### Output, Speech & System Commands (`say`, `line`, `speak`, `run`)
- `say` prints one or more space-separated expressions concatenated on a single line.
- `line` prints `1` blank line, or `line <count>` prints `<count>` blank lines.
- `speak` outputs text-to-speech audio (`System.Speech` / `SAPI` on Windows, Web Speech API in the browser).
- `run` executes a shell command, or captures its output inside an expression.

```sk
say 'Hello, ' name '!'
line
line 2
speak 'Welcome to SKLang'

run 'echo Running command'
store run 'date' into today
say 'Date: ' today
```

### Variables, Input & Mutations (`store`, `into`, `in`)
Both `into` and `in` are valid target keywords.
- **Double quotes (`"..."`)** evaluate as string literals.
- **Single quotes (`'...'`)** directly before `into`/`in` act as interactive input prompts—numeric input is automatically parsed as a number, while non-numeric input stays a string.

```sk
store 10 into count
store "SKLang" in lang
store True into active

// Interactive prompt (single quotes)
store 'Enter your age: ' into age

// Prefix compound mutations (variable must already exist, except unary '-' init)
store + 5 into count
store - 2 into count
store * 3 into count
store / 2 into count
store % 4 into count
```

### Operators & Types
- **Types:** Numbers (`double`), Strings, Booleans (`True` / `true`, `False` / `false`).
- **Arithmetic:** `+`, `-`, `*`, `/`, `%`, unary `-` (`+` concatenates if either operand is a string).
- **Comparison:** `==`, `!=`, `<`, `<=`, `>`, `>=`.
- **Logical:** `and`, `or`, `not`.

### Conditionals (`False`, `end`)
A condition expression followed by an indented block starts a branch. `False <cond>` acts as `else if`, bare `False` acts as `else`, and `end` optionally closes the block.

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
SKLang supports fixed-count loops and stepped conditional loops (`repeat a:<var> (<cond>) store ...`):

```sk
// Fixed count loop
repeat 3
    say 'Step'
end

// Stepped conditional loop (auto-initializes i to 0 if undeclared)
repeat a:i (i < 5) store + 1 into i
    say i
end
```

### Functions (`make`, `back`, `end`)
Functions are defined at the top level with `make`, return values with `back` (or `return`), and close with `end`.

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

| Function | Arguments | Description |
| :--- | :--- | :--- |
| `add(a, b)` | 2 | Returns `a + b` (or concatenates strings) |
| `sub(a, b)` | 2 | Returns `a - b` |
| `mul(a, b)` | 2 | Returns `a * b` |
| `div(a, b)` | 2 | Returns `a / b` |
| `mod(a, b)` | 2 | Returns `a % b` |
| `pow(a, b)` | 2 | Returns $a^b$ |
| `sqrt(x)` | 1 | Returns $\sqrt{x}$ |
| `abs(x)` | 1 | Returns absolute value of `x` |
| `round(x)` | 1 | Rounds `x` to nearest integer |
| `min(a, b)` | 2 | Returns smaller of `a` and `b` |
| `max(a, b)` | 2 | Returns larger of `a` and `b` |
| `len(s)` | 1 | Returns character length of `s` |
| `upper(s)` | 1 | Converts `s` to uppercase |
| `lower(s)` | 1 | Converts `s` to lowercase |
| `str(x)` | 1 | Converts `x` to string |
| `num(x)` | 1 | Converts `x` to number |

---

## Complete Example

```sk
head 'Number Analyzer' with 'favicon.png'

make isEven(n)
    back (n % 2) == 0
end

store 'Enter limit: ' into limit
line

repeat a:i (i <= limit) store + 1 into i
    isEven(i)
        say i ' -> Even'
    False
        say i ' -> Odd'
    end
end
```

---

<div align="center">
  <sub>Created by <strong>Sanchar Koirala</strong> (<a href="https://github.com/sanchar303">@sanchar303</a>)</sub>
</div>
