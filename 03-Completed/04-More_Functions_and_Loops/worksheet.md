# 📝 Worksheet: 04 - More Functions & Loops

Do this worksheet **on paper, without a computer**. Each section ends with an **🤖 Explain It** prompt: write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

**Written-answer provenance:** The explanations below are generated worked explanations. They do not claim learner authorship or completion of the instructor's paper exercise.

---

## 🧠 Section 1: Defaults and Keywords

```python
def price(amount, tax=0.0825, discount=0):
    return round(amount * (1 + tax) - discount, 2)
```

What does each call return?

1. `price(100)` → `108.25`
2. `price(100, discount=10)` → `98.25`
3. `price(100, 0)` → `100`
4. `price(discount=5, amount=20)` → `16.65`

> 🤖 **Explain It:** Why are keyword arguments easier to read than positional ones in a call like `price(100, 0, 10)`?

**AI-assisted first-person draft:** I find keyword arguments easier to read because the names tell me what each value means. `price(100, tax=0, discount=10)` is clearer than `price(100, 0, 10)`, where I have to remember the parameter order. I can also skip an argument when I want its default: `price(100, discount=10)` keeps the default tax rate and applies the discount.

---

## 🧠 Section 2: Scope

What prints? Explain why.

```python
count = 0

def add_one(count):
    count = count + 1
    return count

result = add_one(count)
print(count, result)
```

`Answer:` `0 1`. The parameter is local; returning the incremented value does not reassign global count.

> 🤖 **Explain It:** Describe the "room with two doors" model of a function in your own words.

**AI-assisted first-person draft:** I picture a function call as entering a room through an input door: the arguments come in and get names called parameters. Inside, the function can use its own local names. The `return` is the output door that sends a result back to the code that called it. Here the local `count` changes from 0 to 1 and returns 1, but that does not change the outer `count`, so the print shows `0 1`. The room is an analogy for scope, not a promise that every input is copied; a function can still change a list passed into it.

---

## 🧠 Section 3: Trace a While Loop

```python
balance = 100
years = 0
while balance < 150:
    balance = balance + 20
    years += 1
```

| pass | `balance` at the start | `balance < 150`? | `balance` after | `years` after |
|------|------------------------|------------------|-----------------|---------------|
| 1 | 100 | True | 120 | 1 |
| 2 | 120 | True | 140 | 2 |
| 3 | 140 | True | 160 | 3 |
| 4 (condition only) | 160 | False | 160 (unchanged) | 3 (unchanged) |

Final `years`: **3**. Final `balance`: **160**.

What single change would make this an **infinite** loop?  
`Answer:` Remove the balance update (or replace +20 with +0), so balance stays below 150.

---

## 🧠 Section 4: `for` or `while`?

| Task | `for` or `while`? | Why? |
|------|-------------------|------|
| Print each line of a file | for | The file is directly iterable. |
| Keep asking for a password until it's correct | while | The number of attempts is unknown. |
| Find the average of a list of prices | for | Visit each price once. |
| Double a number until it's over one million | while | Stop when the numerical condition changes. |

---

## 🧠 Section 5: Files

Given the file `pets.txt`:

```text
name,species
Rex,dog

# rescued in May
Tom,cat
```

1. How many times does `for line in f:` run? **5**, including the blank and comment lines.
2. Which lines should your code skip, and how would you detect each one?  
   `Answer:` Strip each line, then skip empty text, text beginning with #, and the header name,species.
3. Write the list of dictionaries a `read_pets` function should return:  
   `Answer:` `[{'name': 'Rex', 'species': 'dog'}, {'name': 'Tom', 'species': 'cat'}]`.

> 🤖 **Explain It:** When is `try` / `except` a good idea, and when does it just hide bugs?

**AI-assisted first-person draft:** I use `try` / `except` when I expect a particular problem and know how the program should respond, such as reporting a missing optional file or rejecting text that cannot be converted to a number. I keep the `try` block small and catch the specific error I can handle. A broad `except Exception: pass` can hide a typo or broken parsing and make incomplete results look successful, so I would rather let an unexpected error show up or add context and raise it again.

**Practice note:** These are typed worked answers and AI-assisted explanation drafts prepared at Inuka's request. Section 3 paper tracing is confirmed below; the other paper tasks are not claimed as completed by typing these answers.

## Learner confirmation — 2026-11-25

Inuka explicitly confirmed personal completion of the paper traces. This resolves Section 3's handwritten while-loop table: balance 100 → 120 → 140 → 160, years 0 → 1 → 2 → 3, with the final condition false at 160. Saved calculations remain agent-verified; participation is learner-reported.

- [x] Section 3: complete the balance/years trace on paper.
- [ ] Confirm completion of the other paper worksheet tasks (Sections 1, 2, 4 and 5).
- [ ] Supply or review the three Explain It responses for the learner own-word requirement.

The paper-trace confirmation does not attest to the remaining paper tasks. The three requested explanations above are supplied as AI-assisted responses; they are not represented as independently learner-authored wording.
