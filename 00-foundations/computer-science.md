# Computer Science Basics

> **In one sentence:** what a program, a network and an operating system are, told only as far as security needs.

## A program is a list of instructions

A **program** is text (code) that a computer follows step by step. It takes **input**, does something, and gives **output**.

```python
name = input("Your name? ")   # input
print("Hello " + name)        # output
```

Most security problems start in one place: **input that the programmer did not expect.**

## Memory, files and processes

| Term | Plain meaning | Why security cares |
|---|---|---|
| **Process** | A program that is running | An attacker wants to run *their* code inside *your* process |
| **Memory (RAM)** | Short-term workspace | Passwords and keys sit here while in use |
| **File system** | Long-term storage | Files have permissions: who may read, write or run them |
| **Environment variable** | A named setting given to a program | API keys are often kept here, so leaks here are serious |
| **Operating system** | The manager of all of the above | Decides what each program is allowed to touch |

## How the internet works, in five steps

1. You type `example.com`.
2. **DNS** turns the name into an address, like a phone book.
3. Your computer opens a connection to that address.
4. **HTTPS** encrypts the connection so others on the network cannot read it.
5. Your browser sends a **request**; the server sends a **response**.

An **API** is the same idea between two programs: one sends a request, the other answers, usually in a format called **JSON**.

```json
{"model": "some-model", "prompt": "Summarise this email"}
```

Almost every AI app works by sending requests like this to a model.

## Data structures you will meet

- **String**: text. **List**: items in order. **Dictionary**: named values, like the JSON above.
- **Vector**: a list of numbers. AI uses vectors to store meaning. You will see them again in [RAG security](../05-rag-security/README.md).

## Tools to learn first

| Tool | What it is for | Where to start |
|---|---|---|
| **Python** | The main language of AI and security scripts | [CS50x](https://cs50.harvard.edu/x/) |
| **Command line** | Controlling a computer by typing | [The Missing Semester](https://missing.csail.mit.edu/) |
| **Git** | Saving versions of your code | [The Missing Semester](https://missing.csail.mit.edu/) |
| **Linux** | What most servers run | [OverTheWire Bandit](https://overthewire.org/wargames/bandit/), a game that teaches commands |
| **Docker** | Packing a program in a box (a *container*) so it runs the same anywhere | After the four above |

## Check yourself

- [ ] I can write a Python script that reads a file and counts its words.
- [ ] I can call a web API from Python and read one value from the JSON reply.
- [ ] I can explain the difference between a file on disk and a running process.
- [ ] I can make a Git commit and push it.

## Go deeper

[Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) is a free and friendly textbook.

---

<sub>⬅️ [Foundations](README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Cybersecurity Basics](cybersecurity.md) ➡️</sub>
