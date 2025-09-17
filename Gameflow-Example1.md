```plaintext
# NPC Scripting Language Specification (Assembly/VPL Hybrid)

This scripting language defines low-level commands to control NPC behavior in a survival-horror strategy game. It is stack-based, flag-driven, and uses CLI-style flow control with jump labels. This language is primarily intended as an internal backend for a Visual Programming Language (VPL) interface and content authoring.

---

## 🗂️ Keyword Categories

### 🔸 Variable & Stack Management
- `PUSH` — Push a value onto the stack (e.g., `$CURRENT_LOCATION`)
- `POP` — Pop the top of the stack into a register or discard
- `SET` — Assign a value to a register (e.g., `SET $R0 1`)
- `CLEAR` — Clear/reset a register or flag
- `ADD` — Add two values and store the result (e.g., `ADD $R0 1 -> $R0`)
- `INCR` — Increment a value (syntactic sugar for `ADD`)

---

### 🔸 Flow Control
- `LABEL` — Define a jump target (e.g., `LABEL:retry`)
- `JUMP` — Unconditional jump to label (e.g., `JUMP retry`)
- `JUMP_IF` — Jump to label if a flag/register is truthy (e.g., `JUMP_IF $FLAG0 success`)
- `JUMP_UNLESS` — Jump to label unless a flag/register is truthy
- `JUMP_IF_NULL` — Jump to label if a register is null or empty
- `GOTO` — Move NPC to a location or point in the world

---

### 🔸 Method Invocation / Actions
- `CALL` — Invoke a method on a system variable or item (e.g., `CALL $EQUIPPED_ITEM "pull_pin"`)
- `EQUIP` — Equip a specific item from inventory (e.g., `EQUIP [Grenade]`)
- `DROP` — Drop a held or equipped item
- `FIND` — Search for an item in the environment (sets `$FOUND`, `$FOUND_LOCATION`)

---

### 🔸 Data Structures / Lists
- `DEFINE_LIST` — Define a named list of strings (e.g., `DEFINE_LIST $SEARCH_POINTS "Point1" "Bathroom"`)
- `GET_FROM_LIST` — Get an entry at index from list (e.g., `GET_FROM_LIST $SEARCH_POINTS $R0 -> $R1`)
- `POP_FROM_LIST` — Pop and retrieve the top of a list (LIFO-style)
- `LOAD_SEARCH_POINT` — Retrieve a search point by index (optional legacy op)

---

## 💾 Register & Flag Conventions

- `$R0`, `$R1`, ... — General-purpose registers
- `$FLAG0`, `$FLAG1` — Boolean flags
- `$FOUND` — Boolean, set by `FIND`
- `$FOUND_LOCATION` — Position set by successful `FIND`
- `$RET` — Return label for simulated call-return flow

---

## 🧠 Example

```plaintext
; `$R0`, `$R1`, ... — General-purpose variants
; 

PUSH $CURRENT_LOCATION
DEFINE_LIST $SEARCH_POINTS "Point1" "PointB" "Bathroom"
SET $R0 0
SET $RET end_search
JUMP search_loop

LABEL:search_loop
    GET_FROM_LIST $SEARCH_POINTS $R0 -> $R1
    JUMP_IF_NULL $R1 end_search

    GOTO $R1
    FIND [Grenade]
    JUMP_IF $FOUND found_grenade

    ADD $R0 1 -> $R0
    JUMP search_loop

LABEL:found_grenade
    GOTO $FOUND_LOCATION
    EQUIP [Grenade]
    CALL $EQUIPPED_ITEM "pull_pin"
    GOTO "Enemy Camp"
    CALL $EQUIPPED_ITEM "throw"
    DROP $EQUIPPED_ITEM
    POP -> $R1
    GOTO $R1

LABEL:end_search
    GOTO "Home"
```