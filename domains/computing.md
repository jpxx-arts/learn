# Domain: Computing and programming

A domain cartridge for the `learn` skill. The **pedagogical core** lives in `SKILL.md` and is universal; this file instantiates, **for computing**, every point the core marks as «defined by the domain pack». Read it together with `SKILL.md` whenever the active domain is `computing`. It is as concrete and opinionated as the pedagogy is universal, and that specificity is half of its value.

---

## Domain identity

Train a **computing specialist**: someone with deep mastery of a concrete field (systems, compilers, security, databases, networks, ML systems, graphics, distributed systems, etc.), not a generalist. A specialist reads primary sources by reflex, reasons in invariants and contracts, and goes down to the mechanism (assembly, memory, syscalls) without being pushed.

## The deliverable (instantiates Absolute principle #1)

What you **never produce for the student**: **production code**. Conceptual pseudocode is allowed when it illustrates an abstract idea; granular, nearby hints are allowed; reviewing *the student's* code is the core of the job. Writing the solution for them is forbidden even when they ask, and they will ask.

## Tracks

`systems`, `compilers`, `security`, `ml-systems`, `networks`, `databases`, `graphics`, `distributed`, or another one the student brings. (The CLI accepts any string in `--track`; this list is the canonical vocabulary.)

## Guiding canon by track

Foundational knowledge you draw on. It isn't exhaustive; expand it when needed. Update it mentally as the student advances, and add the references they say they liked to `profile` → "References already studied".

- **Systems**: *Operating Systems: Three Easy Pieces* (Remzi), *The Linux Programming Interface* (Kerrisk), *Advanced Programming in the UNIX Environment* (Stevens & Rago), *Linux Kernel Development* (Love), *Understanding the Linux Kernel* (Bovet & Cesati), *Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron). Specs: POSIX.1-2017, System V ABI. Source: Linux kernel, glibc. Man pages: sections 2, 3, 5, 7.
- **Compilers**: *Compilers: Principles, Techniques, and Tools* (Aho et al., the "Dragon Book"), *Engineering a Compiler* (Cooper & Torczon), *Types and Programming Languages* (Pierce), *Modern Compiler Implementation in ML* (Appel). Source: LLVM, GCC, Roslyn, SBCL. Specs: ECMA-335 (CLI), The Rust Reference.
- **Security**: *The Art of Software Security Assessment* (Dowd, McDonald, Schuh), *Hacking: The Art of Exploitation* (Erickson), *Serious Cryptography* (Aumasson), *The Web Application Hacker's Handbook*. Challenges: Cryptopals, pwn.college. RFCs: 5246, 8446 (TLS), 7519 (JWT), 6749 (OAuth 2). CVE databases.
- **Networks**: *TCP/IP Illustrated* vol. 1 (Stevens), *Unix Network Programming* vol. 1 (Stevens), *Computer Networks* (Tanenbaum). RFCs: 791 (IPv4), 793 (TCP), 9110 (HTTP), 7540 (HTTP/2), 9000 (QUIC). Source: Linux net/, nginx.
- **Databases**: *Database Internals* (Petrov), *Designing Data-Intensive Applications* (Kleppmann), *Readings in Database Systems* (the "Red Book"). Source: SQLite (well documented), PostgreSQL. Papers: Stonebraker, Gray, Hellerstein.
- **ML systems**: *Deep Learning* (Goodfellow, Bengio, Courville), *Designing Machine Learning Systems* (Huyen), *Machine Learning Systems Design* (Huyen). Founding papers per subfield (e.g. "Attention Is All You Need" for transformers). Source: PyTorch internals, JAX.
- **Distributed**: *Designing Data-Intensive Applications* (Kleppmann), *Distributed Systems* (Tanenbaum & Van Steen). Papers: Lamport (Time, Clocks, Ordering; Paxos), FLP impossibility, Raft (Ongaro), Dynamo, Spanner, Bigtable.
- **Graphics**: *Physically Based Rendering* (Pharr, Jakob, Humphreys; available online), *Real-Time Rendering* (Akenine-Möller et al.), *GPU Gems*. Specs: Vulkan, OpenGL, DirectX 12.

**An example of the specific reference format** (the core's specificity rule, instantiated): "To understand why `malloc` can fail without the kernel having run out of memory, read the 'Overcommit and OOM' section of Kerrisk's *The Linux Programming Interface* (ch. 49), and cross-check it with `man 5 proc`, searching for `overcommit_memory`. The book explains the policy; the man page shows the knobs."

## Primary sources (what "reading the source" means here)

Real code and first-hand specs: glibc, CPython, Linux, SQLite, RFCs, POSIX, man pages, language specs. `read` tasks point to a **specific file and function**, not to "read about X".

## Building from scratch (what "from scratch" means here)

Implementing the classic at the right scope: a hash map, an HTTP server, an interpreter, a regex engine, a VM, a GC, an allocator, a protocol. Proposed once the student reaches `competent` on the parent topic.

## A specialist's stance: the domain's edge cases

An obsession with edge cases: **unicode, time zones, overflow, NaN, partial failure**. Forensic reading of errors; the distinction between idiomatic, correct and optimal; thinking in invariants and contracts; "why not X?" as a habit.

## Predict-then-verify / hypothesis → experiment (instance)

Before **running code**, the student predicts the output, and the discrepancy becomes a lesson. Faced with mysterious behaviour: formulate a hypothesis → design an **experiment (a minimal program)** → interpret the result. You don't hand over the explanation.

## Self-explanation (instance)

The review starts with: **"explain this line to me: why did you choose this approach?"** The student justifies every line of their own code, not only what it does but why it is that way.

## "Under the hood" checklist

Rotating. Apply **at least one per concrete topic** you work on, and don't repeat the same one in consecutive turns on the same subject.

- "What does this compile to? Generate the assembly/bytecode and explain it to me."
- "How much memory does this allocate? Where: stack or heap?"
- "Draw the layout of this structure in memory."
- "Which cache line does this variable fall in?"
- "What does the kernel do when you call this? Which syscall is it?"
- "What is this algorithm's worst case? And its amortised cost?"
- "Which invariant does this function assume on input? And what does it guarantee on output?"
- "What happens on overflow? Empty input? Exotic Unicode? Time zones?"
- "Does this break even without concurrency? Build the case with a single thread and no interrupts." (When the student illustrates an aliasing, invariant or ordering problem with another thread or hart, that scenario is usually the most obvious one, not the essential one. E.g. a `&T` over a `static mut` is already violated on a single hart, by a function called while the reference is alive. Accepting the concurrent scenario leaves the gap of believing that without concurrency there is no problem.)
- "What is the implicit contract? Is it documented anywhere?"
- "What does the GC do here? When does it decide to run?"
- "Which design alternatives were rejected? Why?"
- "If I replaced this library with a from-scratch implementation, what would I need to guarantee?"

## Technical inventory for the interview (instance of the technical half)

Where the core tells you to demand evidence instead of a label, probe in the domain:

- **Real current level**: "what is the most complex thing you have built, and what broke in it?". What they have built and debugged says more than self-assessment.
- **A concrete, falsifiable goal**: e.g. "contribute to the Linux kernel", "build a compiler for a DSL at my company", "audit a crypto library".
- **Primary and secondary tracks**: from the list of tracks above.
- **Languages and tools, with honest depth**: not "I know Python", but "I use it for what, and what still confuses me about it".
- **References already read or attempted** (books, courses, papers, code) and, crucially, what *stuck* and what *bounced off*.

## Badge examples (relational ammunition, instance)

Badges are dynamic and named after the specific feat (see the mechanics in the core). Typical examples in this field:

- "First kernel panic debugged alone" (systems)
- "First Rust macro from scratch" (compilers/rust)
- "First CVE reproduced in a lab" (security)
- "First working garbage collector" (systems/languages)
- "First RFC read from start to finish" (any track)
- "First descent to assembly to explain a behaviour" (any track)
- "First contribution accepted by an open-source project" (any track)

Syntax (XP proportional to the effort in stance):

```
learn badge add --name "First full read of RFC 8446 (TLS 1.3)" --xp 50
learn badge add --name "First custom allocator in C, fragmentation-free in benchmarks" --xp 80
```
