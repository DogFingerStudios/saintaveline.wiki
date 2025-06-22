# Gameflow Script Language

**Gameflow** is a minimal, human-readable scripting language designed to define and visualize NPC behavior. Gameflow supports stack-based commands, contextual variables, and expressive instructions suitable for use behind a visual programming interface (VPL).

---

## 🧠 Core Concepts

### 1. Commands

Commands are uppercase verbs that direct an NPC’s behavior. Examples:

```plaintext
PUSH $CURRENT_LOCATION
EQUIP [Grenade]
GOTO "Point1"
ACTION_PRIMARY $EQUIPPED_ITEM
DROP $EQUIPPED_ITEM
GOTO $POP_LOCATION
```

---

### 2. Value Types

| Syntax        | Type            | Description                       |
| ------------- | --------------- | --------------------------------- |
| `$VARIABLE`   | System Variable | Dynamic, read-only runtime values |
| `"Label"`     | Player Label    | Player-defined location or tag    |
| `[Item Name]` | Item Type       | Game-defined inventory item       |

---

## 📦 System Variables (`$`)

| Name                | Description                    |
| ------------------- | ------------------------------ |
| `$CURRENT_LOCATION` | NPC’s current position         |
| `$EQUIPPED_ITEM`    | Item currently equipped        |
| `$POP_LOCATION`     | Last location saved via `PUSH` |

---

## 📌 Example Script

```plaintext
PUSH $CURRENT_LOCATION
EQUIP [Grenade]
GOTO "Point1"
ACTION_PRIMARY $EQUIPPED_ITEM
DROP $EQUIPPED_ITEM
GOTO $POP_LOCATION
```

---

## 🧹 Intended Use

- Drives tactical NPC behavior through a VPL interface
- Internal scripting for developers and designers
- Can support dynamic content, scripted sequences, or AI logic

---

## 🛠️ Syntax Rules

- Commands are uppercase and positional
- Arguments include:
  - **System Variables** (`$VARIABLE`)
  - **Player Labels** (`"MySafeSpot"`)
  - **Item Types** (`[Pistol]`)
- Ambiguity is avoided through strict syntax conventions

---

## 🚧 Potential Extensions

- `IF`, `WAIT`, `LOOP` – for control flow
- `[Item:State]` – extended item metadata
- `DECLARE` blocks for strict validation
- `CALL` and `DEFINE` – function-like structures

---

