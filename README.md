# Sentence Counter: GoMyCode Algorithm Checkpoint

An algorithm that reads a sentence **one character at a time** until it reaches the point (`.`). It then shows:

1. the **length** of the sentence (the number of characters)
2. the number of **words**
3. the number of **vowels**

It was built for the GoMyCode Full-Stack Software Engineering program.

---

## The Brief

- Read the sentence character by character. Each character is treated on its own.
- The last character is the point.
- Words are separated by a single space.
- Use **three variables as counters**.

---

## How It Works

| Counter | Goes up by 1 when... |
|---|---|
| `length` | any character is read, **the point included** |
| `words` | a space is read. Every space marks the end of a word. |
| `vowels` | the character is `a e i o u` or `A E I O U` |

**The loop:** `REPEAT ... UNTIL (c = '.')` reads a character, updates the counters, and stops right after the point. `REPEAT` fits because there's always at least 1 character to read.

**The last word:** the last word ends with the point, not a space, so the spaces alone miss it. After the loop, `words` gets 1 more. That only happens if the sentence had at least 1 character before the point (`length > 1`), so a sentence that's just `.` has **0 words**.

---

## Dry Run: `Hello world.`

| Read `c` | length | words | vowels | Why |
|---|---|---|---|---|
| `H` | 1 | 0 | 0 | |
| `e` | 2 | 0 | 1 | vowel |
| `l` | 3 | 0 | 1 | |
| `l` | 4 | 0 | 1 | |
| `o` | 5 | 0 | 2 | vowel |
| ` ` | 6 | 1 | 2 | space = end of a word |
| `w` | 7 | 1 | 2 | |
| `o` | 8 | 1 | 3 | vowel |
| `r` | 9 | 1 | 3 | |
| `l` | 10 | 1 | 3 | |
| `d` | 11 | 1 | 3 | |
| `.` | 12 | 1 | 3 | the point stops the loop |
| *after the loop* | 12 | **2** | 3 | the last word is added |

**Output:** length 12 · words 2 · vowels 3 ✅

---

## Test Cases

| Sentence | Length | Words | Vowels |
|---|---|---|---|
| `I love coding in Nairobi.` | 25 | 5 | 10 |
| `Hello world.` | 12 | 2 | 3 |
| `AEIOU aeiou.` | 12 | 2 | 10 |
| `Go.` | 3 | 1 | 1 |
| `.` | 1 | 0 | 0 |

I checked all 5 against a JavaScript version of the same algorithm.

---

## Notes

- **The length counts the point**, because it's a character in the sentence. To leave it out, subtract 1 at the end.
- **`y` isn't counted as a vowel.** Only `a e i o u` are.

---

## Files

```
gomycode-algorithm-checkpoint/
├── sentence-counter.algo   ← the algorithm
└── README.md
```

Open `sentence-counter.algo` in VS Code with the **algo-gmc** extension to get syntax colours.

---

**Enoch Oguna** · GoMyCode Full-Stack Software Engineering · Nairobi, 2026
