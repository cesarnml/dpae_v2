# Design Patterns in the Agentic Era v2 Notes

Source: https://design-for-the-agent-era.vercel.app
(26 weeks, Monday to Saturday, 25-30 hours a week. It's a rubber schedule: pull weeks forward or let them run long.)

Legend: 📖 reading, essays and talks · 🔧 a lab on one of my apps · ✋ coded by hand, no agents · 🗄️ a look back at an older project · 📦 what the week should leave behind.

Two rules never move: Saturday's field note and ledger update happen every week, and every design note is written before an agent writes code.

The exercises and small projects live in this repo, next to this file. Round one is [dpae_v1](https://github.com/cesarnml/dpae_v1).

## Progress

### Before week 1
- [ ] [How the course works](https://design-for-the-agent-era.vercel.app)
- [ ] [The weekly rhythm and pacing rules](https://design-for-the-agent-era.vercel.app/schedule)

#### The Toolkit — [/toolkit](https://design-for-the-agent-era.vercel.app/toolkit)
- [ ] [1. The abstraction ledger](https://design-for-the-agent-era.vercel.app/toolkit#ledger)
- [ ] [2. Pay now vs. defer](https://design-for-the-agent-era.vercel.app/toolkit#pay-now)
- [ ] [3. The volatility check](https://design-for-the-agent-era.vercel.app/toolkit#volatility)
- [ ] [4. Premature and overdue: the two smell lists](https://design-for-the-agent-era.vercel.app/toolkit#smells)
- [ ] [5. The agent-proposal review checklist](https://design-for-the-agent-era.vercel.app/toolkit#agent-checklist)
- [ ] [6. Running labs through Son of Anton's gates](https://design-for-the-agent-era.vercel.app/toolkit#gates)
- [ ] [7. Design note template](https://design-for-the-agent-era.vercel.app/toolkit#design-note)
- [ ] [8. ADR template (decision journal)](https://design-for-the-agent-era.vercel.app/toolkit#adr)
- [ ] [9. Field note template](https://design-for-the-agent-era.vercel.app/toolkit#field-note)
- [ ] [10. The rejected-proposals log](https://design-for-the-agent-era.vercel.app/toolkit#rejections)

**Notes**


### Phase 1: Complexity, taste and evolutionary design (Weeks 1–3)

#### The chapter — [/complexity](https://design-for-the-agent-era.vercel.app/complexity)
- [ ] [1. What complexity is](https://design-for-the-agent-era.vercel.app/complexity#what)
- [ ] [2. Strategic vs. tactical programming, and why agents are tactical](https://design-for-the-agent-era.vercel.app/complexity#strategic)
- [ ] [3. Deep modules and information hiding](https://design-for-the-agent-era.vercel.app/complexity#deep-modules)
- [ ] [4. Errors, comments, and designing twice](https://design-for-the-agent-era.vercel.app/complexity#errors)
- [ ] [5. Simple vs. easy; essential vs. accidental](https://design-for-the-agent-era.vercel.app/complexity#simple)
- [ ] [6. YAGNI done right](https://design-for-the-agent-era.vercel.app/complexity#yagni)
- [ ] [7. How real systems grow](https://design-for-the-agent-era.vercel.app/complexity#evolution)
- [ ] [8. Debt, 3X, and when to restructure](https://design-for-the-agent-era.vercel.app/complexity#debt)
- [ ] [9. Method: git archaeology](https://design-for-the-agent-era.vercel.app/complexity#archaeology)
- [ ] [Checkpoint](https://design-for-the-agent-era.vercel.app/complexity#checkpoint)

#### Week 1: What complexity is · the toolkit · Ling week
Leave with a working definition of complexity, a ledger and a checklist, and a product teardown.

- [ ] **Mon** 📖 Read Ousterhout ch. 1–3 (nature of complexity; strategic vs. tactical). Site: [§1–2](https://design-for-the-agent-era.vercel.app/complexity#what).
- [ ] **Mon** 🔧 Media Claw: set up the course folder in the repo (`docs/course/`: ledger, rejections log, glossary, field notes). Start the **change-amplification count**: list your last 20 feature commits.
- [ ] **Tue** 📖 Read Ousterhout ch. 4–5 (deep modules; information hiding).
- [ ] **Tue** 🔧 Thai app: start the Ling trial (check the paywall terms first, see [Tracks §2.1](https://design-for-the-agent-era.vercel.app/tracks#ling)); begin the teardown template alongside your study.
- [ ] **Wed** 📖 Essays: Parnas 1972 *On the Criteria…* · Fowler *Yagni* · Metz *The Wrong Abstraction*. Site: [Toolkit](https://design-for-the-agent-era.vercel.app/toolkit), all of it. Write your copies of the checklist and ledger.
- [ ] **Thu** 📖 Read Ousterhout ch. 6–7.
- [ ] **Thu** 🔧 Media Claw: finish the count: files touched per feature, and which files appear most. Those are your amplification hot spots.
- [ ] **Fri** 📖 Read Ousterhout ch. 8–9.
- [ ] **Fri** 🔧 Thai app: teardown, continued: lesson structure, exercise types, script and tone teaching, review mechanics, paywall.
- [ ] **Sat** Field note: "deep vs. shallow" in one MediaClaw module. Ledger v0 (first 5 entries). Glossary: complexity, change amplification, cognitive load, unknown unknowns, deep module.
- [ ] 📦 change-amplification report
- [ ] 📦 ledger v0
- [ ] 📦 checklist v0
- [ ] 📦 Ling teardown notes

**Notes**


#### Week 2: Simplicity, and the case against cleverness
Read two opposing schools on purpose (Ousterhout vs. Clean Code) and form your own view.

- [ ] **Mon** 📖 Read Ousterhout ch. 10–12 (define errors out of existence; design it twice; comments).
- [ ] **Mon** 🔧 Media Claw: deep vs. shallow survey of `api.ts`, `repository.ts`, `transmission.ts`, `pipeline.ts`: interface size vs. what each hides.
- [ ] **Tue** 📖 Read Ousterhout ch. 13–16.
- [ ] **Tue** 🔧 Thai app: finish the Ling teardown; list the three things that annoyed you most.
- [ ] **Wed** 📖 Essays and talks: Moseley & Marks *Out of the Tar Pit* (§1–7) · Hickey *Simple Made Easy* · Abramov *Goodbye, Clean Code* · *The Grug Brained Developer*.
- [ ] **Thu** 📖 Read Ousterhout ch. 17–end. Then the `aposd-vs-clean-code` debate (Ousterhout and Martin, on GitHub).
- [ ] **Thu** 🔧 Media Claw: audit 10 comments in `src/`: which explain what the code can't, and which narrate history?
- [ ] **Fri** 🔧 Thai app: write the **product brief**: audience, the core loop, non-goals, fair-pricing hypothesis, what you'll do better than Ling.
- [ ] **Sat** Field note: one place MediaClaw "defines an error out of existence" (or should). Your one-page position: where you side with Ousterhout vs. Martin, and why.
- [ ] 📦 complexity memo (MediaClaw module survey)
- [ ] 📦 product brief
- [ ] 📦 Ousterhout-vs-Martin position

**Notes**


#### Week 3: How real systems grow
Evolutionary design: the theory of what happened to MediaClaw and Codogotchi, and the ledger baseline.

- [ ] **Mon** 📖 Read Foote & Yoder *Big Ball of Mud*. Site: [§6–8](https://design-for-the-agent-era.vercel.app/complexity#evolution).
- [ ] **Mon** 🔧 Media Claw: **git archaeology, part 1.** Find the commits where music, podcasts, Discovery and licensing first arrived (`git log --diff-filter=A -- src/music` etc.).
- [ ] **Tue** 📖 Read Fowler *Is Design Dead?*.
- [ ] **Tue** 🔧 Thai app: **Explore-stage spikes.** One SwiftUI lesson screen, throwaway. Start the **TTS bake-off** list: 30 phrases including tone minimal pairs ([Tracks §2.3](https://design-for-the-agent-era.vercel.app/tracks#tts)).
- [ ] **Wed** 📖 Cunningham *Debt Metaphor* (video) · Beck's 3X (Explore / Expand / Extract) · Gall's Law · Lehman's laws.
- [ ] **Wed** 🗄️ Archive case: Codogotchi option surface: count the reachable states of modes × session pets × cap × TTL × grandfather × last-active, then skim retros 15–17.
- [ ] **Thu** 🔧 Media Claw: **archaeology, part 2.** For each arrival, write the design note you'd have written *that day*, with only what you knew then. Was a boundary warranted yet?
- [ ] **Fri** 🔧 Thai app: run the TTS bake-off (Apple on-device, Azure, Google Chirp 3 HD, ElevenLabs free tier). Score naturalness and **tone accuracy**. Check current free-tier and commercial terms on each pricing page.
- [ ] **Sat** **Ledger baseline** for MediaClaw (aim for 20+ entries, every tag represented). Phase 1 retro: what changed in how you read code?
- [ ] 📦 archaeology report
- [ ] 📦 MediaClaw ledger baseline
- [ ] 📦 TTS bake-off results
- [ ] 📦 Codogotchi state-space count

**Notes**


### Phase 2: Objects, tests and patterns (Weeks 4–8)

#### The chapter — [/objects](https://design-for-the-agent-era.vercel.app/objects)
- [ ] [1. POODR's frame: design is about change](https://design-for-the-agent-era.vercel.app/objects#poodr)
- [ ] [2. Single responsibility](https://design-for-the-agent-era.vercel.app/objects#srp)
- [ ] [3. Managing dependencies](https://design-for-the-agent-era.vercel.app/objects#dependencies)
- [ ] [4. Interfaces are messages](https://design-for-the-agent-era.vercel.app/objects#interfaces)
- [ ] [5. Duck typing and roles](https://design-for-the-agent-era.vercel.app/objects#duck-typing)
- [ ] [6. Inheritance vs. composition](https://design-for-the-agent-era.vercel.app/objects#composition)
- [ ] [7. Functional core, imperative shell](https://design-for-the-agent-era.vercel.app/objects#functional-core)
- [ ] [8. Smells and refactorings](https://design-for-the-agent-era.vercel.app/objects#smells)
- [ ] [9. Tests as design feedback](https://design-for-the-agent-era.vercel.app/objects#testing)
- [ ] [10. Patterns as vocabulary](https://design-for-the-agent-era.vercel.app/objects#patterns)
- [ ] [11. Lab: the ✋ tone-rule engine (week 6)](https://design-for-the-agent-era.vercel.app/objects#tone-engine)
- [ ] [Checkpoint](https://design-for-the-agent-era.vercel.app/objects#checkpoint)

#### Week 4: Responsibility and smells
POODR's frame (design is about managing change), plus the smell vocabulary for code review.

- [ ] **Mon** 📖 Read **POODR ch. 1**. Site: [§1](https://design-for-the-agent-era.vercel.app/objects#poodr).
- [ ] **Mon** 🔧 Media Claw: responsibility map of `createApiFetch`. Cluster its ~105 routes by the noun they serve.
- [ ] **Tue** 📖 Read **POODR ch. 2** (single responsibility).
- [ ] **Tue** 🔧 Thai app: domain model on paper: Lexeme, Syllable, Tone, Script, Card, Review, Lesson. CRC cards (Class, Responsibilities, Collaborators) before any types.
- [ ] **Wed** 📖 Read *Refactoring* 2e ch. 1–2; watch Metz *All the Little Things*. Connect it to *99 Bottles*: Shameless Green and the flocking rules.
- [ ] **Thu** 📖 Read *Refactoring* ch. 3 (bad smells).
- [ ] **Thu** 🔧 Media Claw: smell hunt: find one real instance each of Long Function, Large Class, Shotgun Surgery, Divergent Change, Feature Envy, Data Clumps, Primitive Obsession, Speculative Generality.
- [ ] **Fri** 🔧 Thai app: turn the CRC cards into Swift types in a *pure domain package* (no SwiftUI import). Keep it small.
- [ ] **Sat** Field note: one smell, its canonical refactoring, and whether you'd apply it. Smell glossary v1.
- [ ] 📦 `createApiFetch` responsibility map
- [ ] 📦 smell glossary
- [ ] 📦 Thai domain package skeleton

**Notes**


#### Week 5: Dependencies and interfaces
Which way should dependencies point, and what should a message look like?

- [ ] **Mon** 📖 Read **POODR ch. 3** (managing dependencies).
- [ ] **Mon** 🔧 Media Claw: for 5 routes, list which of the ~40 fields of `ApiFetchDeps` each actually uses. Sketch the dependency graph.
- [ ] **Tue** 📖 Read **POODR ch. 4** (flexible interfaces).
- [ ] **Tue** 🔧 Thai app: sequence diagrams for "a review session" and "learn a new word". Messages first, objects second.
- [ ] **Wed** 📖 Metz talk *Polly Want a Message*. Site: [§3–4](https://design-for-the-agent-era.vercel.app/objects#dependencies), dependency inversion.
- [ ] **Wed** 🗄️ Archive case: Son of Anton's `PlatformAdapters` object passed through a context: dependency injection without a framework.
- [ ] **Thu** 🔧 Media Claw: write a dependency memo: where do stable things depend on volatile things? (Vendor clients inside route logic, etc.)
- [ ] **Fri** 🔧 Thai app: define the domain package's public interface: what does the UI layer ask for? Keep it message-shaped.
- [ ] **Sat** Field note: "Demeter violation" or "dependency direction" in MediaClaw. Ledger update.
- [ ] 📦 dependency memo
- [ ] 📦 Thai domain public interface

**Notes**


#### Week 6: Roles, duck typing, and the first patterns
Roles over classes; recognise Strategy, Adapter, Template Method, Observer, Command. Build the tone engine by hand.

- [ ] **Mon** 📖 Read **POODR ch. 5** (duck typing).
- [ ] **Mon** 🔧 Media Claw: review the four torrent sources as a role: is the shared interface right, or shaped like the first source?
- [ ] **Tue** 📖 Read **POODR ch. 7** (sharing role behaviour).
- [ ] **Tue** 🔧 Thai app: **✋ tone-rule engine**, part 1: consonant class × tone mark × live/dead syllable × vowel length → tone, as a pure function. Make illegal states unrepresentable.
- [ ] **Wed** 📖 *Dive Into Design Patterns*: Strategy, Adapter, Template Method, Observer, Command, read for **recognition**. Site: [Patterns](https://design-for-the-agent-era.vercel.app/patterns) cards. Yegge *Execution in the Kingdom of Nouns*.
- [ ] **Thu** 🔧 Media Claw: find each of the five patterns in MediaClaw, or note its absence. For each found: is the force present? Ledger tags.
- [ ] **Fri** 🔧 Thai app: **✋ tone engine**, part 2: property-based tests over all class × mark × syllable combinations; verify against a Thai tone chart.
- [ ] **Sat** Field note: Strategy-as-a-function vs. Strategy-as-an-object, in TS and Swift. Pattern-recognition sheet v1.
- [ ] 📦 tone engine with property tests
- [ ] 📦 pattern sheet v1

**Notes**


#### Week 7: Inheritance, composition, and the functional core
When to inherit, when to compose, and the architecture of Codogotchi's best refactor.

- [ ] **Mon** 📖 Read **POODR ch. 6** (inheritance).
- [ ] **Mon** 🔧 Media Claw: classify MediaClaw's ~100 classes (Store / Client / Service / Cache / Error). Name each role, or note "none, and that's fine".
- [ ] **Tue** 📖 Read **POODR ch. 8** (composition).
- [ ] **Tue** 🔧 Thai app: the lesson flow as a state machine, two ways: a discriminated-union enum with exhaustive switch vs. the State pattern. Keep one, on evidence.
- [ ] **Wed** 📖 Metz talk *Nothing is Something*; *Dive Into DP*: Composite, Decorator, State, Proxy, Facade, Factory Method, Builder (recognition). Bernhardt's *Boundaries*.
- [ ] **Wed** 🗄️ Archive case: Codogotchi phase 18 plan + retro (derive / diff / apply). Site: [§7](https://design-for-the-agent-era.vercel.app/objects#functional-core).
- [ ] **Thu** 🔧 Media Claw: where is MediaClaw's functional core? Find the pure decision logic (matching, stall verdicts) vs. the shell (HTTP, SQLite, Transmission).
- [ ] **Fri** 🔧 Thai app: implement the lesson state machine in the domain package; the view only renders state and sends events.
- [ ] **Sat** Field note: "reconciliation loop": Codogotchi's pool, React's reconciler, Kubernetes controllers. Pattern sheet v2.
- [ ] 📦 MediaClaw class-role inventory
- [ ] 📦 lesson state machine
- [ ] 📦 pattern sheet v2

**Notes**


#### Week 8: Tests as design feedback
What to test, what not to, and how test pain reveals design problems.

- [ ] **Mon** 📖 Read **POODR ch. 9** (cost-effective tests).
- [ ] **Mon** 🔧 Media Claw: review `docs/engineering/tdd-workflow.md` against POODR's rules. Where do they agree, and where does the doc go further?
- [ ] **Tue** 📖 Read Fowler *Mocks Aren't Stubs*.
- [ ] **Tue** 🔧 Thai app: test strategy ADR: pure core (tone engine, scheduler, state machine) heavily tested; the UI lightly; no mocks inside the domain.
- [ ] **Wed** 📖 Metz *The Magic Tricks of Testing* · Ian Cooper *TDD, Where Did It All Go Wrong* · *The Practical Test Pyramid* · *Just Say No to More End-to-End Tests*.
- [ ] **Wed** 🗄️ Archive case: Son of Anton's 19k lines of tests: sample 15.
- [ ] **Thu** 🔧 Media Claw: sample 10 MediaClaw tests. For each: does it test a contract or an implementation detail? Would a refactor break it?
- [ ] **Fri** 🔧 Thai app: wire FSRS (pick a library or implement from spec; record why). Scheduler tests over a simulated month of reviews.
- [ ] **Sat** **Phase 2 retro.** Checklist v2 (add the Phase 2 questions). Ledger update.
- [ ] 📦 test-sample audit ×2
- [ ] 📦 Thai test-strategy ADR
- [ ] 📦 scheduler with tests

**Notes**


### Phase 3: Architecture, domains, boundaries (Weeks 9–12)

#### The chapter — [/architecture](https://design-for-the-agent-era.vercel.app/architecture)
- [ ] [1. Ports and adapters](https://design-for-the-agent-era.vercel.app/architecture#hexagonal)
- [ ] [2. The application-architecture patterns](https://design-for-the-agent-era.vercel.app/architecture#layers)
- [ ] [3. Domains and subdomains](https://design-for-the-agent-era.vercel.app/architecture#ddd)
- [ ] [4. Bounded contexts and context maps](https://design-for-the-agent-era.vercel.app/architecture#contexts)
- [ ] [5. Case study: TMDB → TheTVDB](https://design-for-the-agent-era.vercel.app/architecture#acl)
- [ ] [6. Branch by abstraction](https://design-for-the-agent-era.vercel.app/architecture#branch-by-abstraction)
- [ ] [7. Volatility, Hyrum and Conway](https://design-for-the-agent-era.vercel.app/architecture#volatility)
- [ ] [8. Architecture characteristics](https://design-for-the-agent-era.vercel.app/architecture#characteristics)
- [ ] [9. Architecture styles](https://design-for-the-agent-era.vercel.app/architecture#styles)
- [ ] [10. Fitness functions](https://design-for-the-agent-era.vercel.app/architecture#fitness)
- [ ] [11. Lab: carving `api.ts` (weeks 12 and 22)](https://design-for-the-agent-era.vercel.app/architecture#lab)
- [ ] [Checkpoint](https://design-for-the-agent-era.vercel.app/architecture#checkpoint)

#### Week 9: Ports, adapters, and the domain model
Hexagonal architecture end to end, and a skeleton for the Thai app that enforces it.

- [ ] **Mon** 📖 Read *Architecture Patterns with Python* ch. 1–2 (domain model; repository). Site: [§1–2](https://design-for-the-agent-era.vercel.app/architecture#hexagonal).
- [ ] **Mon** 🔧 Media Claw: map the current layering: where does domain logic live, and where do HTTP and SQLite leak into it?
- [ ] **Tue** 📖 Read ch. 3–4 (coupling and abstractions; service layer).
- [ ] **Tue** 🔧 Thai app: architecture skeleton ADR: SwiftUI views → app services → pure domain → persistence.
- [ ] **Wed** 📖 Cockburn *Hexagonal Architecture* (original article) · Uncle Bob's *The Clean Architecture* post · read ch. 5 (TDD in high and low gear).
- [ ] **Thu** 📖 Read ch. 6–7 (unit of work; aggregates).
- [ ] **Thu** 🔧 Media Claw: is `repository.ts` a Repository in the book's sense? What's its aggregate?
- [ ] **Fri** 🔧 Thai app: add a **purity test**: the domain package may not import SwiftUI or the persistence framework (modelled on Codogotchi's `PoolDerivePurityGateTests`).
- [ ] **Sat** Field note: "repository" vs. "DAO" vs. "store" in your code. Ledger update.
- [ ] 📦 MediaClaw layering map
- [ ] 📦 Thai skeleton + purity test + ADR

**Notes**


#### Week 10: Domains and bounded contexts
Draw MediaClaw's context map, the map that should have existed when music arrived.

- [ ] **Mon** 📖 Read Khononov ch. 1–2 (business domains; discovering knowledge).
- [ ] **Mon** 🔧 Media Claw: classify subdomains: core (matching, stall rule, identity), supporting, generic.
- [ ] **Tue** 📖 Read Khononov ch. 3 (bounded contexts).
- [ ] **Tue** 🔧 Thai app: context map: curriculum/content, practice/SRS, audio, progress, billing. Which does v1 not need?
- [ ] **Wed** 📖 King *Parse, Don't Validate* · Minsky "Make illegal states unrepresentable" · optionally Wlaschin, *Domain Modeling Made Functional* ch. 4–6.
- [ ] **Thu** 📖 Read Khononov ch. 4 (integrating contexts).
- [ ] **Thu** 🔧 Media Claw: draw the context map: TV, movies, music, podcasts, downloads, library (Plex), metadata, feeds, setup/license, Discovery. Mark the relationships.
- [ ] **Fri** 🔧 Thai app: apply parse-don't-validate to content loading: raw JSON → validated domain types at the edge, once.
- [ ] **Sat** Field note: one word in MediaClaw that means two things in two contexts ("show"? "match"? "download"?).
- [ ] 📦 two context maps
- [ ] 📦 subdomain classification

**Notes**


#### Week 11: The TMDB case study: volatility and anti-corruption
Turn MediaClaw's most expensive lesson into a reusable instinct.

- [ ] **Mon** 📖 Site: [§5–7](https://design-for-the-agent-era.vercel.app/architecture#acl) (the case study). Read Evans *DDD* ch. 14 (anti-corruption layer) or Khononov's ACL sections.
- [ ] **Mon** 🔧 Media Claw: re-read `src/metadata/provider.ts` and the 2026-10-10/11 commits; write the case up in your own words.
- [ ] **Tue** 📖 Fowler *BranchByAbstraction*.
- [ ] **Tue** 🔧 Thai app: volatility check on the TTS vendor, dictionary and frequency data (watch share-alike licenses), and StoreKit. Decide: **own your content ids**.
- [ ] **Wed** 📖 Re-read Parnas 1972 with the case in mind · Hyrum's Law · Conway's Law · optionally Löwy *Righting Software* ch. 2–3 (volatility-based decomposition).
- [ ] **Thu** 🔧 Media Claw: volatility check on every external dependency (Plex, Transmission, TheTVDB, TMDB, EZTV, YTS, Knaben, ThePirateBay, MusicBrainz, trackers). Rank them. Write the **Plex-shaped assumptions** doc: GUIDs, watch state, ratings, "Plex-as-truth" semantics.
- [ ] **Fri** 🔧 Thai app: content-id scheme + where vendor ids (if any) live as links.
- [ ] **Sat** Field note: the March design note, written with only what you knew in March. Where would a cheap seam have gone?
- [ ] 📦 volatility ranking
- [ ] 📦 Plex-assumptions doc
- [ ] 📦 Thai id scheme

**Notes**


#### Week 12: Architecture styles, ADRs, fitness functions
Design the modular monolith for MediaClaw, and write down the decisions you've already made.

- [ ] **Mon** 📖 Read *Fundamentals of Software Architecture* 2e: architecture characteristics and modularity chapters.
- [ ] **Mon** 🔧 Media Claw: list MediaClaw's top 5 architecture characteristics, including cost and licensing.
- [ ] **Tue** 📖 Read FSA: architecture styles (layered, modular monolith, event-driven, microservices).
- [ ] **Tue** 🔧 Thai app: content-pipeline design note (authoring → segmentation → build-time TTS → content-addressed manifest).
- [ ] **Wed** 📖 Nygard *Documenting Architecture Decisions* · Fowler *MonolithFirst* and *Microservice Premium* · Khononov ch. 11 (evolving design decisions).
- [ ] **Thu** 📖 Read FSA: ADRs and fitness functions.
- [ ] **Thu** 🔧 Media Claw: **design doc: carve `api.ts` into a modular monolith** by context, migrated by branch by abstraction, with an import-boundary fitness function.
- [ ] **Fri** 🔧 Thai app: retroactive ADRs for every Thai decision so far.
- [ ] **Sat** 🔧 Media Claw: **retroactive ADRs** (≥ 5): SQLite, Unix-socket transport, Plex-as-truth, the stall rule, single process, TheTVDB primary. Phase 3 retro; checklist v3.
- [ ] 📦 `api.ts` modular-monolith design doc
- [ ] 📦 ≥ 5 MediaClaw ADRs
- [ ] 📦 content-pipeline design note

**Notes**


### Phase 4: Data-intensive design, all of DDIA 2e (Weeks 13–19)

#### The chapter — [/data](https://design-for-the-agent-era.vercel.app/data)
- [ ] [1. Trade-offs in data systems [ch. 1]](https://design-for-the-agent-era.vercel.app/data#tradeoffs)
- [ ] [2. Nonfunctional requirements [ch. 2]](https://design-for-the-agent-era.vercel.app/data#nfr)
- [ ] [3. Data models and query languages [ch. 3]](https://design-for-the-agent-era.vercel.app/data#models)
- [ ] [4. Storage and retrieval [ch. 4] ✋](https://design-for-the-agent-era.vercel.app/data#storage)
- [ ] [5. Encoding and evolution [ch. 5]](https://design-for-the-agent-era.vercel.app/data#evolution)
- [ ] [6. Replication [ch. 6] ✋](https://design-for-the-agent-era.vercel.app/data#replication)
- [ ] [7. Sharding [ch. 7]](https://design-for-the-agent-era.vercel.app/data#sharding)
- [ ] [8. Transactions [ch. 8]](https://design-for-the-agent-era.vercel.app/data#transactions)
- [ ] [9. The trouble with distributed systems [ch. 9]](https://design-for-the-agent-era.vercel.app/data#trouble)
- [ ] [10. Consistency and consensus [ch. 10]](https://design-for-the-agent-era.vercel.app/data#consensus)
- [ ] [11. Batch processing [ch. 11]](https://design-for-the-agent-era.vercel.app/data#batch)
- [ ] [12. Stream processing [ch. 12]](https://design-for-the-agent-era.vercel.app/data#streams)
- [ ] [13. Putting it together [ch. 13]](https://design-for-the-agent-era.vercel.app/data#philosophy)
- [ ] [14. Doing the right thing [ch. 14]](https://design-for-the-agent-era.vercel.app/data#ethics)
- [ ] [15. Patterns at scale](https://design-for-the-agent-era.vercel.app/data#at-scale)
- [ ] [Checkpoint](https://design-for-the-agent-era.vercel.app/data#checkpoint)

#### Week 13: Trade-offs and nonfunctional requirements
Turn "fast and reliable" into numbers.

- [ ] **Mon** 📖 Read DDIA ch. 1 (trade-offs in data systems architecture). Site: [§1](https://design-for-the-agent-era.vercel.app/data#tradeoffs).
- [ ] **Mon** 🔧 Media Claw: classify MediaClaw's data: systems of record vs. derived data (caches, indexes, Plex mirror).
- [ ] **Tue** 📖 Read DDIA ch. 2 (nonfunctional requirements).
- [ ] **Tue** 🔧 Thai app: NFR sheet: offline-first, audio start latency, app size budget, battery.
- [ ] **Wed** 📖 Re-read ch. 2's percentile and tail-latency sections. **Experiment:** compute p50/p95/p99 from MediaClaw's `http-log` perf entries.
- [ ] **Thu** 🔧 Media Claw: define 3 SLOs from existing telemetry (`http-log`, `event-loop-lag`, cycle timings). Note what's missing.
- [ ] **Fri** 🔧 Thai app: estimate data volumes: cards, reviews per day, audio bytes, growth over a year of use.
- [ ] **Sat** Field note: tail latency amplification in a MediaClaw page that fans out to several API calls.
- [ ] 📦 SLO sheet
- [ ] 📦 NFR sheet
- [ ] 📦 percentile report

**Notes**


#### Week 14: Data models
Relational vs. document vs. graph vs. event log, and why the review log should be append-only.

- [ ] **Mon** 📖 Read DDIA ch. 3, first half.
- [ ] **Mon** 🔧 Media Claw: schema review of the 56 tables: normalisation, provenance (`LINK_SOURCE` ranking), where vendor shapes leaked in.
- [ ] **Tue** 📖 Read DDIA ch. 3, second half.
- [ ] **Tue** 🔧 Thai app: **data-model ADR.** Review log as an append-only event log; card state derived from it (so FSRS can re-schedule from history).
- [ ] **Wed** 📖 Kreps *The Log: What every software engineer should know…* Site: [§3](https://design-for-the-agent-era.vercel.app/data#models).
- [ ] **Thu** 🔧 Media Claw: model one MediaClaw concept (a tracked show and its episodes) three ways (relational, document, event log) and write the trade-off memo.
- [ ] **Fri** 🔧 Thai app: implement the review log + derived card state in the domain package; property test: replaying the log reproduces the state.
- [ ] **Sat** Field note: "provenance" in `LINK_SOURCE`: what DDIA would call it, and why ranking sources is elegant.
- [ ] 📦 three-model memo
- [ ] 📦 Thai data-model ADR + replay test

**Notes**


#### Week 15: Storage and retrieval
What a database does with your write, and what synchronous SQLite does to a single-threaded daemon.

- [ ] **Mon** 📖 Read DDIA ch. 4, first half (log-structured storage, LSM-trees).
- [ ] **Mon** 🔧 Media Claw: read `event-loop-lag.ts` and the incident behind it; list every synchronous SQLite and file-system call on hot paths.
- [ ] **Tue** 📖 Read DDIA ch. 4, second half (B-trees, indexes, column storage).
- [ ] **Tue** 🔧 Thai app: persistence choice on evidence: SQLite (GRDB) vs. SwiftData, benchmarked on 10k cards + 100k reviews.
- [ ] **Wed** **✋ Build a toy log-structured KV store** (append-only file + in-memory hash index + compaction), in TS or Python. Kill it mid-write and recover.
- [ ] **Thu** 🔧 Media Claw: WAL mode, indexes and `db:bench`. Find one query that an index would fix and one that's blocking the event loop.
- [ ] **Fri** 🔧 Thai app: persistence ADR; implement the store behind the domain's port.
- [ ] **Sat** Field note: "awaiting vs. blocked", the insight in `event-loop-lag.ts`, in DDIA's terms.
- [ ] 📦 toy KV store
- [ ] 📦 MediaClaw blocking-call audit
- [ ] 📦 Thai persistence ADR

**Notes**


#### Week 16: Encoding and evolution
Data outlives code. How to change shapes while old versions are still running.

- [ ] **Mon** 📖 Read DDIA ch. 5, first half (formats).
- [ ] **Mon** 🔧 Media Claw: migration history review: `migrate*.ts`, `db:replay`, the self-extinguishing repairs.
- [ ] **Tue** 📖 Read DDIA ch. 5, second half (dataflow modes, compatibility).
- [ ] **Tue** 🔧 Thai app: content-manifest versioning: old app + new content, new app + old cache. Write the compatibility policy.
- [ ] **Wed** 📖 Fowler *TolerantReader*.
- [ ] **Wed** 🗄️ Archive case: Codogotchi `schema_version` lockstep (retros 12 and 20): what did the "accept ≤, refuse >" policy cost, and what did it save?
- [ ] **Thu** 🔧 Media Claw: design note: what MediaClaw's API contract to the web app promises across versions (stale browser tabs are old clients).
- [ ] **Fri** 🔧 Thai app: implement manifest version checks + a migration path for the local store.
- [ ] **Sat** Field note: forward vs. backward compatibility, with one example of each from your repos.
- [ ] 📦 compatibility policy (Thai)
- [ ] 📦 MediaClaw API-versioning note

**Notes**


#### Week 17: Replication and sharding
Copies disagree. Learn the named guarantees, then decide whether the Thai app needs a server at all.

- [ ] **Mon** 📖 Read DDIA ch. 6 (replication).
- [ ] **Mon** 🔧 Media Claw: Plex is a replica you don't control: map MediaClaw's Plex mirror onto DDIA's replication-lag anomalies.
- [ ] **Tue** 📖 Read DDIA ch. 7 (sharding).
- [ ] **Tue** 🔧 Thai app: **sync decision.** None vs. iCloud/CloudKit vs. Convex (which you know from Codogotchi). Default: no server until a real need is shown.
- [ ] **Wed** **✋ Leader/follower log demo**: two processes, one shared log, show a stale read, then fix it with read-your-writes (log offsets). Vogels *Eventually Consistent*.
- [ ] **Thu** 🔧 Media Claw: where does MediaClaw serve possibly stale data to the dashboard, and does the UI say so?
- [ ] **Fri** 🔧 Thai app: sync ADR. If "later", record what event log + ids you'll already have that make it cheap.
- [ ] **Sat** Field note: "Plex-as-truth" as a replication design.
- [ ] 📦 replication demo
- [ ] 📦 sync ADR
- [ ] 📦 Plex-staleness map

**Notes**


#### Week 18: Transactions and the trouble with distributed systems
Races you already fixed, and the ones you haven't found yet.

- [ ] **Mon** 📖 Read DDIA ch. 8 (transactions).
- [ ] **Mon** 🔧 Media Claw: **race audit**, starting from `grab-submission-lock.ts`. Find other read-modify-write and check-then-act sequences.
- [ ] **Tue** 📖 Read DDIA ch. 9 (the trouble with distributed systems).
- [ ] **Tue** 🔧 Thai app: StoreKit 2 entitlements: idempotent purchase handling, restore, refunds; where's the source of truth?
- [ ] **Wed** 📖 Helland *Life Beyond Distributed Transactions* · the fallacies of distributed computing. Site: [§8–9](https://design-for-the-agent-era.vercel.app/data#transactions).
- [ ] **Thu** 🔧 Media Claw: design note: the mutex works because there's one process. What would two processes need: a `UNIQUE` constraint + `ON CONFLICT`, a lease, a fencing token?
- [ ] **Fri** 🔧 Thai app: implement entitlements with tests for duplicate and out-of-order transaction updates.
- [ ] **Sat** Field note: write skew, with a plausible instance in MediaClaw or Codogotchi.
- [ ] 📦 race-condition audit
- [ ] 📦 two-process design note
- [ ] 📦 entitlements

**Notes**


#### Week 19: Consensus, batch, streams, and doing the right thing
The second half of DDIA: MediaClaw is a stream processor.

- [ ] **Mon** 📖 Read DDIA ch. 10 (consistency and consensus) as a skim: linearizability, why consensus is hard.
- [ ] **Mon** 🔧 Media Claw: single-process daemon: which consensus problems does it sidestep, and which ones would return with two instances?
- [ ] **Tue** 📖 Read DDIA ch. 11 (batch processing).
- [ ] **Tue** 🔧 Thai app: the content build as a deterministic, cached batch job (hash of text + voice + model version).
- [ ] **Wed** 📖 Read DDIA ch. 12–13 (stream processing; a philosophy of streaming systems). Helland *Immutability Changes Everything*.
- [ ] **Thu** 🔧 Media Claw: model feeds → candidates → matches → grabs → completions as a stream. Where are the idempotent consumers? Is `funnel.ts` an outbox?
- [ ] **Fri** 📖 Read DDIA ch. 14 (doing the right thing).
- [ ] **Fri** 🔧 Thai app: privacy stance ADR: local-first, minimal telemetry, no dark patterns in the paywall.
- [ ] **Sat** **Phase 4 retro.** DDIA field-note compendium. Checklist v4.
- [ ] 📦 MediaClaw stream model
- [ ] 📦 content build design
- [ ] 📦 privacy ADR
- [ ] 📦 DDIA compendium

**Notes**


### Phase 5: Reliability, operations, safe change (Weeks 20–23)

#### The chapter — [/reliability](https://design-for-the-agent-era.vercel.app/reliability)
- [ ] [1. How systems fail](https://design-for-the-agent-era.vercel.app/reliability#failure)
- [ ] [2. Stability patterns](https://design-for-the-agent-era.vercel.app/reliability#stability)
- [ ] [3. Timeouts, retries, backoff and jitter](https://design-for-the-agent-era.vercel.app/reliability#retries)
- [ ] [4. Queues, overload and Little's Law](https://design-for-the-agent-era.vercel.app/reliability#queues)
- [ ] [5. Observability: build the sensor first](https://design-for-the-agent-era.vercel.app/reliability#observability)
- [ ] [6. Parallel run and shadow compare](https://design-for-the-agent-era.vercel.app/reliability#parallel-run)
- [ ] [7. Feature toggles](https://design-for-the-agent-era.vercel.app/reliability#toggles)
- [ ] [8. *Tidy First?* and large-scale change](https://design-for-the-agent-era.vercel.app/reliability#tidy)
- [ ] [9. Code review as a design tool](https://design-for-the-agent-era.vercel.app/reliability#review)
- [ ] [10. Threat modelling](https://design-for-the-agent-era.vercel.app/reliability#security)
- [ ] [Checkpoint](https://design-for-the-agent-era.vercel.app/reliability#checkpoint)

#### Week 20: Stability patterns
How systems fail, and the small set of patterns that stop failures spreading.

- [ ] **Mon** 📖 Read *Release It!* 2e ch. 1–4 (stability antipatterns).
- [ ] **Mon** 🔧 Media Claw: outbound-call audit: every call to Plex, TheTVDB, TMDB, Transmission, trackers. Timeout? Retry? Backoff? Cap?
- [ ] **Tue** 📖 Read *Release It!* ch. 5 (stability patterns).
- [ ] **Tue** 🔧 Thai app: audio download resilience: offline queue, partial downloads, retry policy.
- [ ] **Wed** 📖 AWS Builders' Library: *Timeouts, Retries, and Backoff with Jitter* · *Making Retries Safe with Idempotent APIs* · *Avoiding Insurmountable Queue Backlogs*.
- [ ] **Thu** 🔧 Media Claw: fix the top 3 gaps from the audit (design note → agent → review).
- [ ] **Fri** 🔧 Thai app: implement the download queue with jittered backoff and a cap.
- [ ] **Sat** Field note: "retry storms" (Son of Anton's fix, MediaClaw's TheTVDB retry fix) in *Release It!*'s terms.
- [ ] 📦 outbound-call audit + fixes
- [ ] 📦 resilient audio downloads

**Notes**


#### Week 21: Queues, SLOs, observability
Build the sensor before the mechanism.

- [ ] **Mon** 📖 Read Google SRE book ch. 4 (SLOs) and ch. 6 (monitoring distributed systems).
- [ ] **Mon** 🔧 Media Claw: design the **feed-liveness sensor**: last good fetch, item rate, alert on silence.
- [ ] **Tue** 📖 Read SRE ch. 22 (cascading failures).
- [ ] **Tue** 🔧 Thai app: decide the 3–5 metrics that matter (lesson completion, retention, review debt) with a privacy-respecting implementation.
- [ ] **Wed** 📖 Little's Law and queueing (Marc Brooker's blog) · Bronson et al. *Metastable Failures in Distributed Systems*. Re-read `request-priority.ts` and `stall-aware-queue.ts` as queueing theory.
- [ ] **Thu** 🔧 Media Claw: ship the feed-liveness sensor.
- [ ] **Fri** 🔧 Thai app: implement the metrics.
- [ ] **Sat** Field note: head-of-line blocking and admission control, in your two queue files.
- [ ] 📦 feed-liveness sensor shipped
- [ ] 📦 Thai metrics

**Notes**


#### Week 22: Changing live systems safely
Execute the first `api.ts` extraction; get the Thai app into testers' hands.

- [ ] **Mon** 📖 GitHub *Move Fast and Fix Things* (Scientist).
- [ ] **Mon** 🔧 Media Claw: execute context extraction #1 from the week-12 design doc, behind branch by abstraction.
- [ ] **Tue** 📖 Hodgson *Feature Toggles*.
- [ ] **Tue** 🔧 Thai app: TestFlight pipeline + release checklist.
- [ ] **Wed** 📖 Beck *Tidy First?* (short book).
- [ ] **Wed** 🗄️ Archive case: Codogotchi phase 18 shadow-compare and cutover; retro 21 cleanup.
- [ ] **Thu** 📖 *Software Engineering at Google* ch. 22 (large-scale changes).
- [ ] **Thu** 🔧 Media Claw: finish extraction #1; parallel-run where behaviour must be preserved; delete the old path.
- [ ] **Fri** 📖 *SWE at Google* ch. 9 (code review) and ch. 11 (testing overview).
- [ ] **Fri** 🔧 Thai app: first TestFlight build to testers.
- [ ] **Sat** Field note: files touched by a feature in the extracted context, before vs. after.
- [ ] 📦 first context extracted
- [ ] 📦 TestFlight beta live

**Notes**


#### Week 23: Security and trust boundaries
Threat-model both products.

- [ ] **Mon** 📖 Shostack's four-question framework · STRIDE.
- [ ] **Mon** 🔧 Media Claw: re-run `notes/security-review-2026-11-20.md` through STRIDE: what did it catch, what's missing?
- [ ] **Tue** 📖 OWASP Top 10 skim.
- [ ] **Tue** 🔧 Thai app: privacy labels, receipt validation, abuse cases.
- [ ] **Wed** 📖 *Release It!* ch. on security (Part II). Trust boundaries in a diagram of each product.
- [ ] **Thu** 🔧 Media Claw: fix the top finding.
- [ ] **Fri** 🔧 Thai app: beta feedback triage: product fixes vs. design changes.
- [ ] **Sat** **Phase 5 retro.** Checklist v5 (final).
- [ ] 📦 two threat models
- [ ] 📦 top finding fixed

**Notes**


### Phase 6: Capstone and consolidation (Weeks 24–26)

#### The chapter — [/tracks](https://design-for-the-agent-era.vercel.app/tracks)
- [ ] [1. MediaClaw (brownfield)](https://design-for-the-agent-era.vercel.app/tracks#mediaclaw)
- [ ] [2. The Thai app (greenfield)](https://design-for-the-agent-era.vercel.app/tracks#thai)
- [ ] [3. The archive: Codogotchi and Son of Anton](https://design-for-the-agent-era.vercel.app/tracks#archive)
- [ ] [4. Capstone (weeks 24–26)](https://design-for-the-agent-era.vercel.app/tracks#capstone)
- [ ] [5. Side projects as design katas](https://design-for-the-agent-era.vercel.app/tracks#katas)

#### Week 24: Two designs, defended
Write the designs first, then build.

- [ ] **Mon** 🔧 Media Claw: **next-domain design doc**, written before the feature: Jellyfin/Emby support *or* the remote feed registry. Use the ledger, pay-now/defer and the volatility check explicitly.
- [ ] **Tue** 🔧 Thai app: **v1 design review doc**: the system as built, defended against every phase's readings, including what you chose *not* to build.
- [ ] **Wed** 📖 Re-read your rejected-proposals log end to end. Extract your 10 most frequent reasons; they're your personal checklist.
- [ ] **Thu** 🔧 Media Claw: finish the design doc; ADRs for its decisions.
- [ ] **Fri** 🔧 Thai app: finish the review; App Store submission prep.
- [ ] **Sat** Swap: read each doc as a skeptical reviewer would. Fix the weakest section of each.
- [ ] 📦 two design docs

**Notes**


#### Week 25: Ship

- [ ] **Mon** 🔧 Media Claw: implement the week-24 milestone (agent), you review.
- [ ] **Tue** 🔧 Thai app: pricing ADR (one-time vs. lifetime vs. low annual), with evidence from the beta and the Ling teardown.
- [ ] **Wed** Buffer for either track.
- [ ] **Thu** 🔧 Media Claw: land the milestone; count files touched.
- [ ] **Fri** 🔧 Thai app: submit to the App Store (or ship a public TestFlight).
- [ ] **Sat** Field notes for the week.
- [ ] 📦 MediaClaw milestone landed
- [ ] 📦 Thai app shipped

**Notes**


#### Week 26: Consolidation

- [ ] **Mon** 🔧 Media Claw: **re-run the abstraction ledger** and diff it against the week-3 baseline. Explain every change of tag.
- [ ] **Tue** 🔧 Thai app: product retro: Ling teardown vs. what you built.
- [ ] **Wed** Re-run the week-1 change-amplification count on the commits since week 22. Compare.
- [ ] **Thu** Write the essay: *"What I'd tell a bootcamp developer about design in the agent era"* (~1,500 words).
- [ ] **Fri** Publish it. Plan the next six months (suggested: *Software Architecture: The Hard Parts*, *Building Evolutionary Architectures*, *Working Effectively with Legacy Code*).
- [ ] **Sat** Done.
- [ ] 📦 ledger diff
- [ ] 📦 essay
- [ ] 📦 next-six-months plan

**Notes**


### Alongside

#### Pattern recognition — [/patterns](https://design-for-the-agent-era.vercel.app/patterns)
- [ ] [1. How to use these cards](https://design-for-the-agent-era.vercel.app/patterns#how)
- [ ] [2. Creational](https://design-for-the-agent-era.vercel.app/patterns#creational)
- [ ] [3. Structural](https://design-for-the-agent-era.vercel.app/patterns#structural)
- [ ] [4. Behavioral](https://design-for-the-agent-era.vercel.app/patterns#behavioral)
- [ ] [5. Architecture & integration patterns](https://design-for-the-agent-era.vercel.app/patterns#architecture)
- [ ] [6. Data & distributed patterns](https://design-for-the-agent-era.vercel.app/patterns#data-patterns)
- [ ] [7. Commonly confused pairs](https://design-for-the-agent-era.vercel.app/patterns#confusables)
- [ ] [8. The recognition drill (weeks 6–7, then monthly)](https://design-for-the-agent-era.vercel.app/patterns#drill)

#### Reference — [/reference](https://design-for-the-agent-era.vercel.app/reference)
- [ ] [1. Glossary](https://design-for-the-agent-era.vercel.app/reference#glossary)
- [ ] [2. The named laws](https://design-for-the-agent-era.vercel.app/reference#laws)
- [ ] [3. Books](https://design-for-the-agent-era.vercel.app/reference#books)
- [ ] [4. The essays shelf](https://design-for-the-agent-era.vercel.app/reference#essays)
- [ ] [5. Talks](https://design-for-the-agent-era.vercel.app/reference#talks)
- [ ] [6. Where the checklists live](https://design-for-the-agent-era.vercel.app/reference#tools)

**Notes**
