# 🚀 84-Day LLD Mastery Roadmap (Java)
### For: Fresher with ~6 months industry experience → targeting SDE-1 at top product companies

> **Goal:** By Day 84, you can take *any* LLD / machine coding question, approach it calmly with a clear structure, write clean working Java code, and defend every design choice.

---

## 📌 How To Use This File

1. **Every day**, open a **new chat** with Claude.
2. Paste the **Master Context Prompt** (below) first. It tells Claude who you are and how to teach you.
3. Then paste **that day's prompt**.
4. Do the **deliverable** for the day. Push code to GitHub (`lld-in-java` repo).
5. Tick the checkbox `[x]` in this file when done.
6. Post **one LinkedIn post** about what you learned (2–5 minutes, keep it simple).

**Daily time budget (~3.5 hrs):**
| Block | Time | What |
|---|---|---|
| LLD (this plan) | 2 hrs | Learn + code |
| DSA | 1 hr | 1–2 LeetCode problems (big companies test this too — don't skip it) |
| LinkedIn / notes | 15–30 min | Post + update your personal notes |

> 💡 If you miss a day, **don't skip ahead**. Just continue from where you stopped. Consistency beats speed.

---

## 🧠 MASTER CONTEXT PROMPT (paste at the start of EVERY chat)

```
I am a software engineer (fresher, ~6 months industry experience) preparing for
Low-Level Design (LLD) and Machine Coding interviews at top product companies
(Amazon, Microsoft, Google, Uber, Flipkart, Swiggy, Razorpay, PhonePe, CRED, Meesho, etc.)
for SDE-1 roles. I know OOP in Java and Python. I am using JAVA (17+) for LLD.

I am following an 84-day plan. Please teach me like this:
1. Start with the intuition using a simple real-world analogy.
2. Show a BAD design first, explain exactly why it's bad, then refactor it to a GOOD design.
3. All code must be clean, compilable Java 17+, with a main() method that demonstrates it.
4. Tell me what interviewers EXPECT on this topic and the common mistakes candidates make.
5. Give me the common follow-up questions interviewers ask, and what a strong answer contains.
6. At the end, give me a small exercise and WAIT for my answer. Then review my answer strictly,
   like a senior engineer at a top company would, and give me a score out of 10 with reasons.

Keep explanations simple and clear (English is my second language). Do not skip steps.
Do not give me the final solution to exercises until I attempt them.
```

---

## 🎯 What Interviewers Actually Expect

There isn't just one "LLD round." Companies test LLD in different formats, so you'll practice all of them:

| Round type | Common at | What happens | What they judge |
|---|---|---|---|
| **Object-Oriented Design (OOD)** | Amazon, Google, Microsoft, Meta | Whiteboard/doc, lots of discussion, partial code | Requirements, classes, relationships, OOP use, trade-off discussion |
| **Machine Coding** | Flipkart, Swiggy, Meesho, CRED, Zomato, Blinkit, PhonePe, Groww | ~90–120 min, write **working code** in your IDE, reviewed after | Code runs, modularity, extensibility, clean structure, validations |
| **Concurrency** | Uber, some fintech | Design something thread-safe | Race conditions, locks, deadlocks, performance |
| **API / Schema Design** | Many companies, often inside LLD rounds | Design REST APIs or DB tables | Clear contracts, error handling, normalization, indexes |
| **AI-assisted LLD** | Some companies (e.g., reported at Microsoft) | You may use an LLM during the round | Your judgment: can you spot bad AI design and fix it? |

A typical machine coding format (reported at Flipkart): **~30 min briefing → ~90 min coding → ~30 min evaluation/demo.**

### The Scoring Rubric (memorize this — you will self-review against it daily)

| # | Criteria | What "strong" looks like |
|---|---|---|
| 1 | **Requirement clarification** | Asks smart questions, writes down scope, states assumptions |
| 2 | **Entity identification** | Right classes, no "God class," clear responsibilities |
| 3 | **Relationships** | Correct use of composition vs inheritance, has-a vs is-a |
| 4 | **SOLID** | Classes have one job; new features = new classes, not editing old ones |
| 5 | **Design patterns** | Used only where variation exists, and **justified** out loud |
| 6 | **Working code** | Compiles, runs, demo in `main()`, covers core features first |
| 7 | **Extensibility** | "Add a new X" requires minimal change |
| 8 | **Edge cases & validation** | Invalid input, not found, full capacity, duplicate actions |
| 9 | **Concurrency** (when relevant) | Identifies shared state, uses the right lock/structure |
| 10 | **Communication** | Explains trade-offs, thinks aloud, handles follow-ups calmly |

---

## 🧭 THE 7-STEP APPROACH (use for EVERY problem, forever)

| Step | Time (in a 60-min round) | What you do |
|---|---|---|
| **1. Clarify** | 5 min | Ask questions. Who are the users? Core features? What's out of scope? Single or multi-threaded? |
| **2. List use cases** | 3 min | Write 4–6 core actions (e.g., "park vehicle," "unpark," "pay"). |
| **3. Find entities** | 5 min | Nouns → classes. Verbs → methods. Fixed sets → enums. |
| **4. Relationships + class diagram** | 7 min | Who owns whom? Draw boxes + arrows. |
| **5. Find variation → apply patterns** | 3 min | "What could change?" → that's where an interface/pattern goes. |
| **6. Code** | 30 min | Order: enums → models → interfaces → strategies → services → `main()` demo. Use in-memory `HashMap` repositories. |
| **7. Walkthrough + extensions** | 7 min | Run demo, edge cases, concurrency, "how would you add X?" |

**Golden rules for machine coding:**
- ✅ **Working code beats beautiful code that doesn't run.** Get core features working first, then improve.
- ✅ **No over-engineering.** A pattern without a reason is a minus point.
- ✅ **Add validations** (null checks, invalid IDs, capacity limits) — interviewers notice.
- ✅ **Package structure:** `model/`, `enums/`, `service/`, `repository/`, `strategy/`, `exception/`.
- ✅ **Custom exceptions** (e.g., `SlotNotAvailableException`) instead of generic `RuntimeException`.
- ❌ Don't put all logic in `main()`. ❌ Don't make every field public. ❌ Don't hardcode values that could change.

---

## 🗺️ Roadmap Overview

| Phase | Days | Focus |
|---|---|---|
| **1. Foundations** | 1–14 | OOP deep dive, Java essentials, UML, SOLID, clean code, the 7-step approach |
| **2. Design Patterns** | 15–28 | 18 most-asked patterns, with "when to use" |
| **3. Concurrency** | 29–35 | Threads, locks, thread-safe designs |
| **4. Easy → Medium Problems** | 36–49 | Classic LLD problems + first timed mock |
| **5. Medium → Hard Problems** | 50–63 | Real-company-style problems (booking, payments, ride-sharing) |
| **6. Company-Style + API/DB** | 64–70 | Mixed problems + API & schema design |
| **7. Interview Simulation** | 71–84 | Full mocks, curveballs, revision, cheat sheets |

> Every **7th day** is a **Revision + Quiz day**. Don't skip these — they're where learning sticks.

---

# 📘 PHASE 1 — FOUNDATIONS (Days 1–14)

## Week 1: OOP That Interviewers Care About

### [ ] Day 1 — Classes, Objects, Encapsulation (the interview way)
**Goal:** Understand why encapsulation matters in design, not just the definition.
```
Day 1. Topic: Encapsulation and object design in Java.
Teach me: why private fields + behavior-rich methods are better than "getter/setter bags"
(anemic models). Use a BankAccount example: show a bad version where balance can be set
directly from outside, then a good version where withdraw()/deposit() protect invariants
(no negative balance). Also explain immutability (final fields, no setters) and when value
objects like Money should be immutable. Then give me an exercise: design a Rectangle and
a Temperature class with proper encapsulation.
```
**Deliverable:** `BankAccount`, `Money` (immutable) classes in your repo.

### [ ] Day 2 — Inheritance vs Composition
**Goal:** Know why "favor composition over inheritance" — the #1 OOP judgment call in interviews.
```
Day 2. Topic: Inheritance vs Composition.
Explain "is-a" vs "has-a". Show the classic problem: a Bird class with fly(), and Penguin
extends Bird breaks it. Then show how composition + interfaces fixes it. Show a second
example with a Car that HAS an Engine (and the engine can be swapped: Petrol/Electric).
Tell me 3 rules I can use in interviews to decide between inheritance and composition.
Exercise: design Employee types (FullTime, Contractor, Intern) with different pay
calculations — should I use inheritance or composition? Let me answer first.
```
**Deliverable:** Bird/Penguin refactor + Car/Engine example.

### [ ] Day 3 — Polymorphism, Interfaces vs Abstract Classes
```
Day 3. Topic: Polymorphism, interfaces vs abstract classes in Java 17.
Explain runtime vs compile-time polymorphism with examples. Then explain exactly when to
use an interface vs an abstract class (with default methods in Java 8+ blurring the line).
Use a Payment example: PaymentMethod interface with UPI, Card, Wallet implementations,
and a PaymentService that doesn't care which one it gets. Explain "program to an
interface, not an implementation" and why interviewers love it.
Exercise: design a Shape hierarchy where area() and perimeter() work polymorphically,
and adding a new shape requires zero changes to existing code.
```
**Deliverable:** Payment polymorphism example.

### [ ] Day 4 — Java Essentials for LLD
**Goal:** The Java tools you'll use in every machine coding round.
```
Day 4. Topic: Java essentials I need for LLD and machine coding.
Cover with short examples: (1) enums with fields and methods (e.g., VehicleType with
size), (2) generics (a generic Repository<T, ID>), (3) choosing collections: HashMap vs
TreeMap vs LinkedHashMap, ArrayList vs LinkedList, PriorityQueue, Set — when to use which
in LLD, (4) custom exceptions — checked vs unchecked and which to use in LLD,
(5) records in Java 17 for simple data, (6) Optional to avoid nulls,
(7) equals() and hashCode() — why they matter when objects are keys in a HashMap.
Exercise: write a generic InMemoryRepository<T, ID> with save, findById, findAll, delete.
```
**Deliverable:** `InMemoryRepository<T, ID>` — you'll reuse this in every problem!

### [ ] Day 5 — UML Class Diagrams
```
Day 5. Topic: UML class diagrams for LLD interviews.
Teach me the notation I actually need: class box (fields/methods, +/-/#), and the
relationships: association, aggregation, composition, inheritance, realization
(implements), dependency, plus multiplicity (1, 0..*, 1..*). For each, give a real-world
example and the Java code it maps to. Explain how to draw a quick diagram on a
whiteboard or in text during an interview. Recommend a free tool (draw.io, Excalidraw,
PlantUML, or Mermaid) and show the same diagram in Mermaid syntax.
Exercise: draw a class diagram for a University (University, Department, Professor,
Student, Course). I will describe the relationships — you check them.
```
**Deliverable:** University class diagram (Mermaid or draw.io).

### [ ] Day 6 — SOLID Part 1: SRP + OCP
```
Day 6. Topic: Single Responsibility Principle and Open/Closed Principle.
For SRP: show an Invoice class that calculates totals, prints, and saves to DB — then
split it correctly. Explain "one reason to change." For OCP: show a DiscountCalculator
with a big if-else for customer types, then refactor using an interface so new discount
types need no edits. Tell me how interviewers detect SRP/OCP violations in my code.
Exercise: I will give you my refactor of a NotificationService that sends email and SMS
with if-else. Review it.
```
**Deliverable:** Invoice + DiscountCalculator refactors.

### [ ] Day 7 — 🔁 Revision + Quiz (Week 1)
```
Day 7. Revision day. Quiz me on Week 1: encapsulation, immutability, inheritance vs
composition, polymorphism, interface vs abstract class, Java enums/generics/collections/
exceptions, equals/hashCode, UML relationships, SRP, OCP.
Ask me 12 questions one at a time (mix of concept, "spot the bug in this code," and
"which would you choose and why"). Wait for my answer each time, score it, then move on.
At the end, give my weak areas and a 20-minute fix plan.
```

## Week 2: SOLID, Clean Code, and Your First LLD

### [ ] Day 8 — SOLID Part 2: LSP
```
Day 8. Topic: Liskov Substitution Principle.
Explain with the Rectangle/Square problem, then a more practical one: a ReadOnlyFile that
extends File but throws on write(). Teach me how to detect LSP violations (overrides that
throw exceptions, strengthen preconditions, or do nothing). Show how to fix with better
abstractions. Exercise: is "Ostrich extends Bird with fly() throwing an exception" an LSP
violation? Redesign it.
```

### [ ] Day 9 — SOLID Part 3: ISP + DIP
```
Day 9. Topic: Interface Segregation and Dependency Inversion.
ISP: show a fat Worker interface (work, eat, sleep) that a Robot can't fully implement;
split it. DIP: show an OrderService that directly creates MySQLDatabase inside it; fix it
using constructor injection of an interface. Explain DIP vs dependency injection vs
Spring's IoC in simple words, and why DIP makes code testable.
Exercise: refactor a ReportGenerator that directly uses PdfExporter and EmailSender.
```

### [ ] Day 10 — SOLID Refactoring Kata
```
Day 10. SOLID practice. Give me a ~100-line messy Java class (for example, an
OrderProcessor that validates, calculates price with discounts, applies tax, saves,
sends email, and logs — all in one class with if-else). Do NOT refactor it yourself.
I will refactor it. Then review my refactor principle by principle (S, O, L, I, D)
and score it out of 10.
```
**Deliverable:** Your refactored OrderProcessor on GitHub.

### [ ] Day 11 — Clean Code + Project Structure for Machine Coding
```
Day 11. Topic: Clean code and project structure for machine coding rounds.
Teach me: naming conventions, small methods, avoiding magic numbers, guard clauses,
when to comment, and the standard package layout (model, enums, repository, service,
strategy, exception, Main). Show the layering: Main/Driver → Service → Repository →
Model, and why business logic belongs in services, not in main() or models. Show how
to read commands from input (some machine coding rounds give input commands like
"park KA-01-1234 CAR") using a simple command parser.
Give me a ready-to-use project template I can start every machine coding round with.
```
**Deliverable:** Save the template as `template/` in your repo.

### [ ] Day 12 — The 7-Step Approach: Guided Walkthrough (Tic-Tac-Toe)
```
Day 12. Topic: Applying the 7-step LLD approach. Problem: Tic-Tac-Toe (N x N board,
2+ players, pluggable winning rules).
Walk me through all 7 steps slowly, like a teacher: clarifying questions (and good
answers), use cases, entities, relationships, class diagram (Mermaid), where variation
exists (winning strategy, player types: human/bot), full working Java code, and edge
cases (invalid move, occupied cell, draw). Then ask me 3 follow-up questions an
interviewer would ask (e.g., "add undo," "make board NxN," "add a bot player").
```
**Deliverable:** Tic-Tac-Toe in your repo with README + class diagram.

### [ ] Day 13 — First Solo Attempt: Snake and Ladder
```
Day 13. Act as my LLD interviewer. Problem: Design Snake and Ladder.
Rules: Do NOT give me the solution. First, let me ask clarifying questions and answer
them like a real interviewer would. Then I will share my entities, class diagram, and
code step by step. After each step, give short feedback. At the end, score me on the
10-point rubric (requirements, entities, relationships, SOLID, patterns, working code,
extensibility, edge cases, concurrency, communication) and show me a model solution.
```

### [ ] Day 14 — 🔁 Revision + Quiz (Weeks 1–2)
```
Day 14. Revision day for Phase 1 (OOP, Java essentials, UML, SOLID, clean code, the
7-step approach). (1) Ask me 10 mixed questions one at a time and score each.
(2) Show me 3 short code snippets that each violate a SOLID principle; I must spot which
one and fix it. (3) Give me a one-page summary of Phase 1 I can save as my notes.
```

---

# 🧩 PHASE 2 — DESIGN PATTERNS (Days 15–28)

> For every pattern, you must be able to answer: **What problem does it solve? When should I NOT use it? Which LLD problems use it?** Meesho candidates report being asked follow-up questions on *all* patterns used in their code.

## Week 3: Creational + Structural

### [ ] Day 15 — Singleton (and why interviewers dislike overusing it)
```
Day 15. Pattern: Singleton.
Show: eager, lazy (broken in multithreading), synchronized, double-checked locking with
volatile (explain WHY volatile is needed), Bill Pugh holder idiom, and enum singleton.
Explain how reflection and serialization can break singletons. Then explain why Singleton
is often called an anti-pattern (global state, hard to test) and the better alternative
(dependency injection). Where is it acceptable in LLD problems? (Logger, config, a
ParkingLot instance.) Exercise: write a thread-safe Logger singleton.
```

### [ ] Day 16 — Factory Method + Abstract Factory
```
Day 16. Patterns: Simple Factory, Factory Method, Abstract Factory.
Explain the difference clearly with examples: VehicleFactory (simple), NotificationFactory
(EMAIL, SMS, PUSH), and an Abstract Factory for UI themes (DarkButton/DarkCheckbox vs
Light...). Show how factories support the Open/Closed Principle. Which LLD problems use
factories? Exercise: create a PaymentProcessorFactory that returns UPI/Card/NetBanking
processors — and make adding a new one easy (hint: Map registry instead of switch).
```

### [ ] Day 17 — Builder + Prototype
```
Day 17. Patterns: Builder and Prototype.
Builder: show the "telescoping constructor" problem with a Pizza or HttpRequest class,
then the Builder solution with validation in build(). Mention Lombok @Builder but code it
manually. Prototype: cloning, shallow vs deep copy pitfalls. When is each used in LLD?
Exercise: build an immutable User object with 3 required and 5 optional fields using Builder.
```

### [ ] Day 18 — Adapter + Facade
```
Day 18. Patterns: Adapter and Facade.
Adapter: integrate a third-party payment gateway (e.g., a legacy XML-based API) into our
PaymentProcessor interface. Facade: a simple placeOrder() that hides inventory, payment,
shipping, and notification subsystems. Explain the difference between them since
candidates confuse the two. Exercise: write an adapter so an old LegacyPrinter with
printDocument(String) works with a new Printer interface with print(Document).
```

### [ ] Day 19 — Decorator
```
Day 19. Pattern: Decorator.
Explain with a Coffee example (Espresso + Milk + Caramel, each adding cost/description),
then a real one: adding logging/compression/encryption to a data stream. Compare with
inheritance explosion (MilkCaramelEspresso classes). Show how Java's I/O streams use it.
Exercise: build a pizza pricing system with toppings using Decorator.
```

### [ ] Day 20 — Proxy + Composite
```
Day 20. Patterns: Proxy and Composite.
Proxy: lazy-loading image, access-control proxy, caching proxy. Composite: file system
(File and Folder both have getSize()), and org chart. Show the code and which LLD
questions use each (Composite → file system, menu systems; Proxy → caching, rate limiting).
Exercise: design a file system where getSize() on a folder returns the total size
recursively, and add a search(name) method.
```

### [ ] Day 21 — 🔁 Revision + Pattern Practice (Coffee Machine)
```
Day 21. Revision for creational + structural patterns.
(1) Quiz me with 8 "which pattern fits this scenario?" questions, one at a time.
(2) Then act as interviewer: "Design a Coffee Vending Machine" (multiple beverages,
add-ons, ingredient inventory, payment). Let me ask clarifying questions, then review my
design and code. Score on the rubric.
```

## Week 4: Behavioral Patterns (the most used in LLD)

### [ ] Day 22 — Strategy ⭐ (most used pattern in LLD)
```
Day 22. Pattern: Strategy — the most used pattern in LLD interviews.
Show 4 real uses: parking fee calculation (hourly/flat/weekend), payment methods,
sorting/ranking strategies, and driver-matching strategies (nearest/highest-rated).
Show Strategy with lambdas in Java. Explain Strategy vs State difference (common
interview question). Exercise: design a ShippingCostCalculator with strategies for
standard, express, and same-day delivery, selectable at runtime.
```

### [ ] Day 23 — Observer
```
Day 23. Pattern: Observer.
Examples: stock price alerts, YouTube channel subscribers, order status notifications.
Show push vs pull models, and how to avoid memory leaks (unsubscribe). Connect it to
event-driven systems and pub-sub (Kafka) so I can bridge LLD to HLD in interviews.
Exercise: design a Cricket Scoreboard where multiple displays (mobile, TV, web) update
when the score changes.
```

### [ ] Day 24 — State ⭐
```
Day 24. Pattern: State.
Main example: Vending Machine (Idle → HasMoney → Dispensing → OutOfStock). Second example:
Order lifecycle (Created → Paid → Shipped → Delivered / Cancelled) with invalid
transitions throwing exceptions. Show the if-else nightmare first, then the State pattern
version. Explain when an enum-based state machine is enough vs full State pattern.
Exercise: design a traffic light controller using State.
```

### [ ] Day 25 — Command (Undo/Redo)
```
Day 25. Pattern: Command.
Examples: text editor with undo/redo (two stacks), smart home remote, task queue.
Explain how Command decouples "who requests" from "who executes" and enables
undo, logging, and queuing. Also briefly teach Memento (saving state snapshots)
since it's often used with undo. Exercise: implement a simple text editor with
type, delete, undo, redo.
```

### [ ] Day 26 — Chain of Responsibility
```
Day 26. Pattern: Chain of Responsibility.
Examples: logging levels (DEBUG → INFO → ERROR), ATM cash dispenser (2000 → 500 → 100
notes), request validation pipeline (auth → rate limit → validation), support ticket
escalation. Exercise: implement an ATM dispenser that gives the minimum number of notes
and fails gracefully if an amount can't be dispensed.
```

### [ ] Day 27 — Template Method + Iterator + Mediator (quick)
```
Day 27. Patterns: Template Method, Iterator, Mediator (lighter coverage).
Template Method: data parsers (CSV/JSON) with the same steps. Iterator: custom collection
iteration. Mediator: chat room or air traffic control. For each: 1 example + which
LLD problems use it. Then give me a ONE-PAGE cheat sheet of all patterns so far:
pattern → problem it solves → signal words in a question → classic LLD usage.
```
**Deliverable:** Save the cheat sheet in your repo as `PATTERNS_CHEATSHEET.md`.

### [ ] Day 28 — 🔁 Revision: Pattern Identification Drill
```
Day 28. Revision. Pattern identification drill.
Give me 15 short real-world requirements one at a time (e.g., "users can pay by UPI,
card, or wallet and new methods will be added"). For each, I name the pattern(s) and
justify. Score me. Then ask me 5 "when would you NOT use this pattern?" questions.
Finally list the top 5 over-engineering mistakes candidates make with patterns.
```

---

# ⚙️ PHASE 3 — CONCURRENCY (Days 29–35)

> Concurrency separates average candidates from strong ones. Any booking, inventory, or payment problem will have a "what if two users do this at the same time?" follow-up.

### [ ] Day 29 — Threads + ExecutorService
```
Day 29. Topic: Java concurrency basics for LLD.
Teach: Thread vs Runnable vs Callable, ExecutorService and thread pools (fixed, cached,
scheduled), Future, shutting down properly. Use simple examples. Explain why we use
thread pools instead of creating threads manually.
Exercise: download 10 "files" (simulate with sleep) in parallel using a fixed pool of 3
threads and print total time.
```

### [ ] Day 30 — Race Conditions, synchronized, volatile
```
Day 30. Topic: Race conditions, synchronized, volatile, happens-before.
Show a broken counter with 2 threads, then fix with synchronized. Explain synchronized
methods vs blocks, intrinsic locks, volatile (visibility, not atomicity), and check-then-act
bugs. Use a ticket-booking example where two threads book the last seat.
Exercise: fix a broken BankAccount transfer between two accounts — and tell me what
deadlock risk appears and how to avoid it (lock ordering).
```

### [ ] Day 31 — Locks: ReentrantLock, ReadWriteLock, tryLock
```
Day 31. Topic: Explicit locks.
Teach ReentrantLock (with try/finally), tryLock with timeout (to avoid deadlocks),
ReadWriteLock (many readers, one writer — e.g., a cache or config), fairness, and
fine-grained locking (lock per seat/per slot instead of locking the whole system).
Explain deadlock, its 4 conditions, and prevention techniques.
Exercise: design seat booking where locking is per-seat, not global.
```

### [ ] Day 32 — Atomic Classes, Concurrent Collections, CompletableFuture
```
Day 32. Topic: AtomicInteger/AtomicLong, compare-and-set (CAS), ConcurrentHashMap
(and its atomic methods: computeIfAbsent, merge), CopyOnWriteArrayList, and basic
CompletableFuture (supplyAsync, thenApply, thenCombine, allOf).
Explain when to pick each instead of synchronized.
Exercise: build a thread-safe word-frequency counter using ConcurrentHashMap.merge.
```

### [ ] Day 33 — Producer-Consumer + BlockingQueue
```
Day 33. Topic: Producer-Consumer pattern.
First implement with wait()/notify() (so I understand it), then with BlockingQueue.
Connect it to real systems: order processing queue, logging, task workers.
Exercise: build a simple in-memory job queue where 2 producers add jobs and 3 workers
process them, with graceful shutdown.
```

### [ ] Day 34 — Thread-Safe Designs: LRU Cache + Rate Limiter
```
Day 34. Act as an Uber-style concurrency interviewer.
Problem 1: Design a thread-safe LRU Cache (HashMap + doubly linked list) — let me code it,
then discuss lock granularity. Problem 2: Design a thread-safe Rate Limiter (token bucket)
for multiple users. Ask me follow-ups about race conditions and performance. Score me.
```

### [ ] Day 35 — 🔁 Revision + Concurrency Quiz
```
Day 35. Revision for concurrency. Show me 6 short Java snippets with concurrency bugs
(race condition, deadlock, visibility, check-then-act, lost update, unsafe singleton).
I must find and fix each. Then ask me 5 "how would you make this LLD thread-safe?"
questions (parking lot, booking, inventory, wallet, cache). Score and summarize.
```

---

# 🏗️ PHASE 4 — EASY → MEDIUM PROBLEMS (Days 36–49)

> **From now on, every problem follows this 2-prompt routine:**
> - **Prompt A (Interview):** Claude acts as interviewer → you clarify → you design → you code.
> - **Prompt B (Review):** You paste your code → Claude reviews strictly + shows model solution.
>
> Spend **at least 60–90 minutes coding yourself** before using Prompt B. The struggle is where learning happens.

### 🔁 STANDARD PROMPT A (Interview) — replace `[PROBLEM]`
```
Act as a senior LLD interviewer at a top product company. Problem: [PROBLEM].
Give me the problem statement the way a real interviewer would (slightly vague on purpose).
Rules: Do NOT give me any solution or hints unless I ask. Answer my clarifying questions
realistically. After I share my use cases, entities, and class diagram, give brief feedback
(2–3 lines) and let me continue to code. Track my time: tell me I have 90 minutes.
```

### 🔁 STANDARD PROMPT B (Review) — paste after you finish
```
Here is my complete solution for [PROBLEM]: [PASTE CODE + CLASS DIAGRAM].
Review it like a strict senior engineer at Flipkart/Amazon would:
1. Score me on each of the 10 rubric points (requirements, entities, relationships, SOLID,
   patterns, working code, extensibility, edge cases, concurrency, communication) out of 10.
2. List the top 5 problems in my code with the exact fix.
3. Show a clean model solution (class diagram + key classes).
4. Ask me the 3 hardest follow-up questions an interviewer would ask about this problem,
   one at a time, and evaluate my answers.
```

## Week 6: Classic Problems

### [ ] Day 36 — Parking Lot ⭐ (the most asked LLD question)
Use **Prompt A** with: `Parking Lot (multiple floors, vehicle types: bike/car/truck, slot types, entry/exit gates, tickets, fee calculation)`
**Patterns to look for:** Strategy (pricing, slot allocation), Factory (vehicles), Singleton (lot)

### [ ] Day 37 — Parking Lot Review + Extensions
Use **Prompt B**, then:
```
Now give me 4 extensions for the Parking Lot one by one: (1) EV charging slots,
(2) two vehicles arriving at the same gate for the last slot (concurrency),
(3) monthly pass holders with different pricing, (4) display board showing free slots
per floor in real time. For each, I explain what changes in my design. Tell me if my
design handles it with minimal changes (that proves extensibility).
```

### [ ] Day 38 — Vending Machine
Use **Prompt A** with: `Vending Machine (products, coins/notes, change return, out-of-stock, cancel)`
**Patterns:** State ⭐, Strategy (payment)

### [ ] Day 39 — Library Management System
Use **Prompt A** with: `Library Management System (books, copies, members, borrow/return, fines, reservations, search)`
**Patterns:** Strategy (fine calculation, search), Observer (reservation available)

### [ ] Day 40 — LRU / LFU Cache with Pluggable Eviction
Use **Prompt A** with: `In-memory Cache with pluggable eviction policies (LRU, LFU), capacity, get/put, and thread safety`
**Patterns:** Strategy (eviction policy), Generics

### [ ] Day 41 — Logging Framework
Use **Prompt A** with: `Logging Framework (log levels, multiple destinations: console/file/db, formatting, configurable level)`
**Patterns:** Chain of Responsibility, Singleton, Strategy/Observer (appenders)

### [ ] Day 42 — 🔁 Revision Day
```
Day 42. Revision for Days 36–41. For each problem (Parking Lot, Vending Machine, Library,
Cache, Logger), ask me to explain in 2 minutes: core entities, the key pattern and why,
and the hardest edge case. Score my explanations for clarity. Then give me the 5 most
common mistakes you saw in my solutions this week (based on what I tell you).
```

## Week 7: Medium Problems + First Timed Mock

### [ ] Day 43 — Elevator System
Use **Prompt A** with: `Elevator System (multiple elevators, floors, internal/external requests, scheduling)`
**Patterns:** Strategy (scheduling: nearest car, SCAN/LOOK), State (moving up/down/idle), Observer

### [ ] Day 44 — Splitwise ⭐ (very common in Indian product companies)
Use **Prompt A** with: `Splitwise (users, groups, expenses split EQUAL/EXACT/PERCENT, balances, simplify debts)`
**Patterns:** Strategy (split types), Factory. **Watch:** rounding errors with money (use `BigDecimal` or paise as `long`).

### [ ] Day 45 — Rate Limiter
Use **Prompt A** with: `Rate Limiter library (per-user limits, algorithms: token bucket, sliding window log, fixed window; thread-safe)`
**Patterns:** Strategy (algorithm), Factory. **Concurrency matters here.**

### [ ] Day 46 — Notification Service
Use **Prompt A** with: `Notification Service (email/SMS/push, templates, user preferences, retries on failure, priority)`
**Patterns:** Strategy/Factory (channels), Observer, Template Method, Decorator (retry)

### [ ] Day 47 — Shopping Cart + Coupons (Amazon/Flipkart style)
Use **Prompt A** with: `E-commerce Cart & Checkout (cart, inventory, coupons with rules — percentage/flat/BOGO/min-cart-value, stacking rules)`
**Patterns:** Strategy (discounts), Chain of Responsibility (coupon validation), Decorator

### [ ] Day 48 — Pub-Sub / Message Queue
Use **Prompt A** with: `In-memory Pub-Sub system (topics, publishers, subscribers, consumer offsets, parallel consumption)`
**Patterns:** Observer. **Concurrency:** thread-safe topic storage, each subscriber in its own thread.

### [ ] Day 49 — ⏱️ FIRST TIMED MOCK (Machine Coding, 90 min)
```
Day 49. Run a full machine coding mock exactly like Flipkart's format:
(1) Give me a NEW problem I haven't done (choose one realistic for SDE-1, e.g., a
meeting room booking system or a snake game). Give it as a detailed written statement
with input/output command examples, like real machine coding rounds.
(2) I code for 90 minutes on my own (I'll tell you when I'm done).
(3) Then act as the evaluator: ask me to demo, ask me to explain my structure, ask 3
extension questions, and give me a HIRE / LEAN HIRE / NO HIRE verdict with reasons.
```

---

# 🔥 PHASE 5 — MEDIUM → HARD PROBLEMS (Days 50–63)

## Week 8: Real-Company Problems

### [ ] Day 50 — BookMyShow ⭐ (concurrency is the key)
Use **Prompt A** with: `Movie Ticket Booking like BookMyShow (cities, theatres, screens, shows, seats, booking, payment, seat lock with timeout)`
**Key:** Two users selecting the same seat → seat locking with expiry. Reported as a real Flipkart design round question.

### [ ] Day 51 — BookMyShow Review + Deep Dive on Seat Locking
Use **Prompt B**, then:
```
Deep dive on seat locking for BookMyShow. Compare 3 approaches: (1) synchronized/global
lock, (2) per-seat ReentrantLock with tryLock, (3) a SeatLockProvider interface with an
in-memory implementation that has expiry (and how it would later become Redis in HLD).
What happens if payment fails or times out? How do we release the lock?
Ask me to choose and justify. This is also the core of my portfolio project.
```

### [ ] Day 52 — Food Delivery (Swiggy/Zomato)
Use **Prompt A** with: `Food Delivery System (restaurants, menus, cart, orders, order state lifecycle, delivery partner assignment, ratings)`
**Patterns:** State (order), Strategy (partner assignment), Observer (status updates)

### [ ] Day 53 — Ride Sharing (Uber/Ola)
Use **Prompt A** with: `Ride Sharing System (riders, drivers, ride request, driver matching, ride states, fare calculation with surge pricing)`
**Patterns:** Strategy (matching, pricing), State (ride), Observer. **Concurrency:** one driver must not be assigned two rides.

### [ ] Day 54 — Hotel Booking
Use **Prompt A** with: `Hotel Reservation System (hotels, room types, availability by date range, booking, cancellation policy, payment)`
**Key:** date-range overlap logic + preventing double booking.

### [ ] Day 55 — Wallet / Payment System (PhonePe/Paytm/Razorpay style)
Use **Prompt A** with: `Digital Wallet (users, add money, transfer P2P, transaction history, refunds, idempotency so retries don't double-charge)`
**Key:** Idempotency keys, atomic transfers, lock ordering to avoid deadlock, BigDecimal for money.

### [ ] Day 56 — ⏱️ TIMED MOCK #2 (OOD style, 60 min)
```
Day 56. Run an Amazon-style Object-Oriented Design mock (60 minutes, lots of discussion).
Pick a problem I haven't done (e.g., Amazon Locker, or an online auction system).
Be interactive: push back on my choices, ask "why not X?", change a requirement
midway (like real interviewers do). At the end: verdict (HIRE/LEAN HIRE/NO HIRE) +
what a "strong hire" answer would have done differently.
```

## Week 9: Hard Problems

### [ ] Day 57 — Chess
Use **Prompt A** with: `Chess game (board, pieces with different move rules, turns, check/checkmate detection, move validation)`
**Patterns:** Strategy/polymorphism (piece moves), Command (move history/undo), Factory

### [ ] Day 58 — Stock Exchange / Order Matching Engine
Use **Prompt A** with: `Stock Exchange order matching (buy/sell limit orders, order book per stock, price-time priority matching, partial fills, cancel)`
**Key:** PriorityQueue with comparators, thread safety per stock symbol.

### [ ] Day 59 — In-Memory Key-Value Store
Use **Prompt A** with: `In-memory Key-Value Store (get/put/delete, TTL expiry, transactions: begin/commit/rollback, nested transactions)`
**Key:** Stack of transaction layers; lazy vs active expiry.

### [ ] Day 60 — Task Scheduler (like cron)
Use **Prompt A** with: `Task Scheduler (one-time tasks, recurring tasks at fixed intervals, priorities, worker pool, cancel task)`
**Key:** PriorityQueue/DelayQueue + ScheduledExecutorService; Command pattern for tasks.

### [ ] Day 61 — Kafka-like Message Queue (advanced Pub-Sub)
Use **Prompt A** with: `Message Broker like Kafka-lite (topics, partitions, consumer groups, offsets, at-least-once delivery, retries, dead-letter queue)`

### [ ] Day 62 — File System
Use **Prompt A** with: `In-memory File System (mkdir, ls, create file, read/write, delete, move, path parsing, search)`
**Patterns:** Composite ⭐

### [ ] Day 63 — ⏱️ TIMED MOCK #3 (Machine Coding, 90 min)
Same format as Day 49, but ask for a **hard** problem and say:
```
Make this harder than Day 49. Include a concurrency requirement and at least one
requirement that changes halfway through (you tell me after 45 minutes).
```

---

# 🏢 PHASE 6 — COMPANY-STYLE + API & DB DESIGN (Days 64–70)

### [ ] Day 64 — Text Editor / Google Docs-lite
Use **Prompt A** with: `Text Editor (insert, delete, cursor movement, undo/redo, copy-paste, find-replace)`
**Patterns:** Command, Memento

### [ ] Day 65 — Meeting Room Scheduler / Calendar
Use **Prompt A** with: `Meeting Scheduler (rooms with capacity, book by time slot, conflict detection, invite participants, notifications)`

### [ ] Day 66 — Cricbuzz / Live Scoreboard
Use **Prompt A** with: `Live Cricket Scoreboard (matches, innings, overs, balls, players, live score updates to many subscribers, stats)`
**Patterns:** Observer, State

### [ ] Day 67 — ATM
Use **Prompt A** with: `ATM System (card auth with PIN, balance, withdraw, deposit, cash dispenser with denominations, transaction states)`
**Patterns:** State, Chain of Responsibility

### [ ] Day 68 — API Design Day
```
Day 68. Topic: REST API design for LLD rounds (many interviews ask for APIs after classes).
Teach me: resource naming, HTTP methods and status codes, request/response JSON, pagination,
filtering, idempotency keys for POST payments, versioning, and error response format.
Then make me design the APIs for BookMyShow (search shows, view seats, lock seats, book,
cancel). Review my API design strictly.
```

### [ ] Day 69 — Database Schema Design Day
```
Day 69. Topic: Database schema design for LLD rounds.
Teach me: normalization (1NF–3NF) in simple words, when to denormalize, primary/foreign
keys, indexes (which columns and why), and many-to-many tables. Then make me design the
schema for a Food Delivery app (users, restaurants, menu items, orders, order items,
delivery partners, ratings). Review it and ask me which indexes I'd add for the top 3
queries.
```

### [ ] Day 70 — 🔁 Revision: Problem → Pattern Map
```
Day 70. Revision. Create a master table of every LLD problem I've done (Days 12–67):
problem → core entities → key patterns → hardest edge case → concurrency concern →
one-line "what makes a strong answer". Then quiz me: you name a problem, I explain
my design in 3 minutes. Do 5 rounds and score each.
```
**Deliverable:** Save the master table as `PROBLEM_MAP.md` in your repo. This is your pre-interview revision sheet.

---

# 🎤 PHASE 7 — INTERVIEW SIMULATION (Days 71–84)

### [ ] Day 71 — Mock: Random Problem (Machine Coding)
```
Day 71. Pick a random LLD problem I have NOT practiced (from real Indian product company
interviews: e.g., Flipkart, Swiggy, Meesho, PhonePe, CRED). Run a 90-min machine coding
mock with a detailed problem statement and sample input/output. Evaluate strictly with a
hire verdict.
```

### [ ] Day 72 — Mock: Amazon-style OOD
```
Day 72. Run an Amazon-style OOD interview (60 min) on a problem I haven't practiced.
Also weave in 1 Amazon Leadership Principle question about a design decision from my
6 months of work experience (e.g., "Tell me about a time you simplified a design").
Evaluate both parts.
```

### [ ] Day 73 — Curveball Training
```
Day 73. Curveball practice. Take 3 problems I've already solved (Parking Lot, Splitwise,
BookMyShow). For each, throw 3 surprise requirement changes at me one at a time (like
"now support multiple currencies," "now it must work across 2 servers," "add an admin
audit log"). I explain how my design changes. Score my adaptability and calmness.
```

### [ ] Day 74 — Explaining Trade-offs Out Loud
```
Day 74. Communication training. Ask me 10 trade-off questions one at a time, like:
"Inheritance or composition here?", "Why Strategy over if-else for 2 cases?",
"synchronized vs ReentrantLock?", "Enum or class hierarchy for vehicle types?",
"In-memory map vs DB for this design?". I answer in 1–2 minutes each.
Score clarity, correctness, and whether I mentioned BOTH sides of the trade-off.
```

### [ ] Day 75 — AI-Assisted LLD Round Practice
```
Day 75. Some companies now allow an LLM during LLD rounds. Simulate that:
Give me a problem, then give me a FLAWED AI-generated design for it (with hidden
problems: a God class, wrong pattern, missing thread safety, poor naming, no
validation). I must find and fix every flaw and explain why. Score how many I caught.
```

### [ ] Day 76 — Mock: Concurrency-Heavy Round (Uber style)
```
Day 76. Run an Uber-style concurrency LLD round (60 min). Problem example: a thread-safe
parking lot with multiple entry gates, or a concurrent inventory reservation system for
a flash sale. Push me on race conditions, deadlocks, and lock granularity. Verdict at end.
```

### [ ] Day 77 — 🔁 Revision + Weak-Area Report
```
Day 77. Based on my mocks so far (I will paste my scores/feedback summary), create a
weak-area report and a focused 5-day fix plan for Days 78–82. Be specific: which topics,
which problems to redo, and which prompts to use.
```

### [ ] Days 78–80 — Fix Weak Areas (follow the plan from Day 77)
- [ ] Day 78
- [ ] Day 79
- [ ] Day 80

### [ ] Day 81 — Resume + Project Talking Points
```
Day 81. Help me present my LLD skills. (1) Review my resume's project and experience
bullets (I'll paste them) and rewrite them with impact + design keywords. (2) Prepare
me to explain my BookMyShow-style project in 2 minutes and in 10 minutes (architecture,
seat locking, patterns used, what I'd improve). (3) Prepare me to explain one design
decision from my 6 months of real work using the STAR format.
```

### [ ] Day 82 — Final Mock #1 (Full Loop: Machine Coding)
Use the Day 71 prompt, and say: *"This is my final machine coding mock. Be as strict as a real Flipkart bar-raiser."*

### [ ] Day 83 — Final Mock #2 (Full Loop: OOD + Follow-ups)
Use the Day 72 prompt, and say: *"This is my final OOD mock. Include API design and schema follow-ups."*

### [ ] Day 84 — 🎓 Graduation: Final Review + What's Next
```
Day 84. Final day. (1) Give me a final 1-page "night before the interview" checklist
for LLD and machine coding rounds. (2) Quiz me with 10 rapid-fire questions across
everything. (3) Based on my journey, tell me what to do next: how to keep LLD sharp,
how to start High-Level Design (HLD) and connect it to my LLD knowledge, and how to
turn my project into a Spring Boot app with Redis and Kafka.
```

---

# 🛠️ PROJECT TRACK (run alongside, from Day 50)

**Project: Movie/Event Ticket Booking Platform (BookMyShow-style) in Java**

| Stage | When | What |
|---|---|---|
| 1 | Days 50–56 | Core LLD in plain Java (from Days 50–51) — clean classes + seat locking |
| 2 | After Day 84, Weeks 1–3 | Convert to Spring Boot REST API + PostgreSQL (use Day 68–69 designs) |
| 3 | Weeks 4–6 | Redis for seat locks + caching, Kafka for notifications |
| 4 | Weeks 7–8 | Docker, deploy (Render/Railway/AWS free tier), load test (k6/JMeter), README with diagrams |

Project prompt to use when you reach Stage 2:
```
I completed LLD for a BookMyShow-style system in plain Java (pasting my code below).
Help me convert it into a production-style Spring Boot 3 app step by step: project
structure, entities (JPA), repositories, services, controllers, DTOs, validation, global
exception handling, and tests. Go one step at a time and wait for me to finish each.
```

---

# 📚 Trusted Resources

| Resource | Use for |
|---|---|
| **Head First Design Patterns** (book) | Best beginner-friendly pattern explanations |
| **refactoring.guru** (website) | Pattern diagrams and examples, free |
| **Clean Code** by Robert C. Martin (book) | Naming, functions, clean structure |
| **Java Concurrency in Practice** (book) | The concurrency bible — read chapters 1–5 |
| **GitHub: awesome-low-level-design** (by Ashish Pratap Singh) | Many LLD problems with Java solutions — compare *after* you solve |
| **LeetCode Discuss → Interview Experiences** | Search "[company] machine coding" to see real recent questions |

> ⚠️ Always **attempt first**, then compare with resources. Reading solutions without trying feels productive but doesn't build interview skill.

---

# ✅ Night-Before-Interview Checklist (short version)

- [ ] I will **clarify requirements first** — never jump into code.
- [ ] I will **write use cases** and **list entities** before coding.
- [ ] I will **draw a class diagram** (even a rough one).
- [ ] I will ask myself **"what can change?"** and put an interface there.
- [ ] I will **get core features working first**, then add extras.
- [ ] I will **add validations** and **custom exceptions**.
- [ ] I will think about **concurrency** for any shared resource (seats, slots, inventory, balance).
- [ ] I will **explain trade-offs out loud** — interviewers grade my thinking, not just code.
- [ ] I will stay calm when requirements change — it's a test of extensibility, not a trap.

---

*You've got this. 84 days of steady work will put you ahead of most candidates. Start Day 1 today.* 💪
