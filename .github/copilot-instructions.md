# Copilot Instructions for Sui Project

This repository contains the **Sui (粋)** programming language environment and a sample TODO application. Sui is a line-based language optimized for LLM code generation.

## alternative-instructions

@.github/instructions/system.prompt.md

## 🧠 Sui Language Specification

Sui is a custom language. You MUST follow these rules when generating `.sui` files.

### 1. Syntax Rules

- **One instruction per line**. No multi-line statements.
- **No nested expressions**. Decompose complex logic into sequential operations.
  - ❌ `= v0 (10 + 20) * 2`
  - ✅ `+ v0 10 20` then `* v1 v0 2`
- **Minimal syntax**. Only `{}` used for function blocks. No parentheses `()` or semicolons `;` (except for comments).

### 2. Variables & Scope

- `v0`, `v1`, `v2`... : **Local variables** (function scope, reset on return).
- `g0`, `g1`, `g2`... : **Global variables** (program scope).
- `a0`, `a1`, `a2`... : **Function arguments** (read-only).
- `g100`: `argc` (argument count).
- `g101`, `g102`...: `argv` (command line arguments).

### 3. Instruction Set

| Op  | Syntax          | Description                                |
| :-- | :-------------- | :----------------------------------------- | ------ | ---------- |
| `=` | `= VAR VAL`     | Assignment                                 |
| `+` | `+ R A B`       | Add: `R = A + B`                           |
| `-` | `- R A B`       | Subtract: `R = A - B`                      |
| `*` | `* R A B`       | Multiply: `R = A * B`                      |
| `/` | `/ R A B`       | Divide: `R = A / B`                        |
| `%` | `% R A B`       | Modulo: `R = A % B`                        |
| `<` | `< R A B`       | Less than: `R = 1` if `A < B` else `0`     |
| `>` | `> R A B`       | Greater than                               |
| `~` | `~ R A B`       | Equal: `R = 1` if `A == B` else `0`        |
| `!` | `! R A`         | Logical NOT                                |
| `&` | `& R A B`       | Logical AND                                |
| `   | `               | `                                          | R A B` | Logical OR |
| `?` | `? COND LBL`    | Jump to `LBL` if `COND` is true (non-zero) |
| `@` | `@ LBL`         | Unconditional jump to `LBL`                |
| `:` | `: LBL`         | Define label `LBL` (integer)               |
| `#` | `# ID ARGC {`   | Define function `ID` with `ARGC` args      |
| `}` | `}`             | End function definition                    |
| `$` | `$ R ID ARGS`   | Call function `ID`, result in `R`          |
| `^` | `^ VAL`         | Return `VAL`                               |
| `[` | `[ VAR SIZE`    | Create array of `SIZE` in `VAR`            |
| `]` | `] R ARR IDX`   | Read: `R = ARR[IDX]`                       |
| `{` | `{ ARR IDX VAL` | Write: `ARR[IDX] = VAL`                    |
| `.` | `. VAL`         | Print `VAL`                                |
| `,` | `, VAR`         | Input to `VAR`                             |
| `P` | `P R "fn" ARGS` | Python FFI: `R = fn(ARGS)`                 |

## 🏗️ Architecture & Patterns

- **Control Flow**: Use labels (`: 0`) and jumps (`?`, `@`) instead of `if/else/while`.
  ```sui
  ; If v0 < 10 then print "small" else print "big"
  < v1 v0 10
  ? v1 1        ; Jump to label 1 if true
  . "big"
  @ 2           ; Jump to end
  : 1
  . "small"
  : 2
  ```
- **Arrays**: Arrays are references. Use `[` to create, `]` to read, `{` to write.
- **Entry Point**: Code outside functions executes immediately (like a script).

## 🛠️ Development Workflow

- **Run Code**: `sui app/todo_app.sui`
- **Run Demo**: `python3 scripts/demo_todo.py`
- **Transpile**: `sui2py app/todo_app.sui -o scripts/todo_app.py`
- **Validate**: `sui --validate app/todo_app.sui`

## 📂 File Structure

- `app/`: Main Sui application code (`.sui`).
- `scripts/`: Python scripts and transpiled code.
- `examples/`: Reference Sui implementations.
- `docs/`: Documentation and language specs.
