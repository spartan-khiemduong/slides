---
theme: seriph
title: Closures & Key Paths
info: |
  Closures, trailing closure syntax, capturing, @escaping, [weak self] and key paths,
  read from the MotivationFit iOS app.
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
lineNumbers: false
# hash routes: deep links work on GitHub Pages without a 404 fallback
routerMode: hash
---

# Closures & Key Paths

Code you hand to someone else to run later

<div class="pt-8 opacity-70">
Khiem Duong · Swift syntax, part 2 of 3
</div>

<!--
Hi everyone. My part is closures: the curly braces you see on almost every line of
SwiftUI. Plus one "confusing syntax": key paths, the backslash-dot thing.
Goal for today is reading speed, not theory. Every example is real code from our repo.
-->

---

# Where this talk sits

<div class="grid grid-cols-3 gap-6 pt-6">
<div class="p-4 rounded border opacity-60">

### 1 · Enums
**Khoa**

Raw & associated values, `switch`
`if case let`, `some` vs `any`

</div>
<div class="p-4 rounded border-2 border-teal-500">

### 2 · Closures
**Khiem**

Syntax forms, trailing closures, capturing, `@escaping`, `[weak self]`
**Key paths** `\.name`

</div>
<div class="p-4 rounded border opacity-60">

### 3 · Syntactic sugar
**Kiet**

`Int?`, `??`, `?.`, `if let x`
Property wrappers, result builders

</div>
</div>

<div class="pt-10">

**Today's path:** What a closure is → Shortening it → Trailing closures → Capturing → `@escaping` → `[weak self]` → **Key paths**

</div>

<!--
Three short talks, all about reading Swift faster. Khoa did enums, I do closures,
Kiet finishes with syntactic sugar and the SwiftUI magic: property wrappers and
result builders. When I hit `if let` or `@State` I'll just point at Kiet.
-->

---
layout: fact
---

# Braces everywhere
in 317 Swift files of `ios/` (app, widget, MotivationFitKit)

<div class="grid grid-cols-3 gap-4 pt-8 text-left text-sm">
<div><b class="text-2xl">252</b><br>lines using <code>$0</code></div>
<div><b class="text-2xl">83</b><br><code>@escaping</code></div>
<div><b class="text-2xl">45</b><br><code>[weak self]</code></div>
<div><b class="text-2xl">24</b><br><code>} label: {</code></div>
<div><b class="text-2xl">58</b><br><code>Task {</code></div>
<div><b class="text-2xl">216</b><br>key paths <code>\.x</code></div>
</div>

<!--
If you can't read closures, you can't read this codebase. 252 lines with $0,
45 weak selfs, over 200 key paths. By the end every one of these will be readable.
-->

---
layout: section
---

# 1 · What is a closure?
A function without a name

---

# A function you can hold in a variable

<div class="grid grid-cols-2 gap-6 pt-4">
<div>

**A normal function**

```swift
func greet(_ name: String) -> String {
    "Hi \(name)"
}
greet("Khoa")          // "Hi Khoa"
```

</div>
<div>

**The same thing as a closure**

```swift
let greet = { (name: String) -> String in
    "Hi \(name)"
}
greet("Khoa")          // "Hi Khoa"
```

</div>
</div>

<v-clicks>

- A closure is **a block of code that is a value**: store it, pass it, call it later
- `in` separates **inputs** (left) from the **body** (right)
- Its type is written `(String) -> String`: "takes a String, gives a String"
- Kotlin: lambda `{ name -> "Hi $name" }` · JS: arrow function `(name) => "Hi " + name`

</v-clicks>

<!--
That's the whole idea. A closure is a function you can put in a variable.
The keyword `in` is the only new piece of syntax: inputs before it, body after.
If you've written lambdas in Kotlin or arrow functions in JS, you already know this.
-->

---

# Reading function types

Every one of these is a real parameter in our code

<div class="text-sm">

| Type | Read it as | Where |
|---|---|---|
| `() -> Void` | no input, nothing back | `CheckmarkRow(action:)` |
| `(ID) -> Void` | takes an `ID`, nothing back | `AppTabBarView(select:)` |
| `(UUID) throws -> SessionDetail?` | may throw, may return nil | `CourseNavigationTests` |
| `(CourseOutput) async -> Void` | must be `await`ed | `CourseFeature(onOutput:)` |
| `@MainActor () -> Void` | must run on the main thread | `SessionPlayer(onPremiumRequired:)` |
| `@Sendable () -> Date` | safe to send across threads | `ListeningReporter(now:)` |

</div>

<v-click>

**Rule:** read left of `->` as "input", right of `->` as "output"; words in front (`@MainActor`, `@Sendable`) are **rules** about where it may run.

</v-click>

<!--
Function types look scary until you read them left to right. Parentheses are the
inputs, after the arrow is the output, Void means nothing. Attributes in front are
promises to the compiler: where it runs, whether it's safe across threads.
-->

---

# Real example: a row that doesn't know what it does

`Core/AppDesign/Components/CheckmarkRow.swift`

```swift {all|4|6-10|12-13|all}
public struct CheckmarkRow: View {
    let title: String
    let selected: Bool
    let action: () -> Void

    public init(title: String, selected: Bool, action: @escaping () -> Void) {
        self.title = title
        self.selected = selected
        self.action = action
    }

    public var body: some View {
        Button(action: action) { /* title + checkmark */ }
    }
}
```

<v-click>

- The row **draws**; the caller decides **what a tap does** → the same row picks a language, a sound, anything
- Ignore `@escaping` for now: section 5 explains it

</v-click>

<!--
This is the most common use of closures in our app: a reusable view takes a
closure so the screen using it decides the behaviour. Think of handing a
receptionist a note: "when a package comes, put it on my desk". The row is
the receptionist; the closure is the note.
-->

---
layout: section
---

# 2 · Syntax forms
Six ways to write the same closure

---

# From long to short

Sorting coach names, Z → A

```swift {1|4|5|6|7|8|9|all}
let names = ["An", "Binh", "Chi"]

// each line below means exactly the same thing
names.sorted(by: { (a: String, b: String) -> Bool in return a > b })   // 1. everything written out
names.sorted(by: { a, b in return a > b })                             // 2. types inferred
names.sorted(by: { a, b in a > b })                                    // 3. one line: implicit return
names.sorted(by: { $0 > $1 })                                          // 4. shorthand names
names.sorted { $0 > $1 }                                               // 5. trailing closure
names.sorted(by: >)                                                    // 6. pass the operator itself
```

<v-clicks>

- Swift lets you **drop whatever the compiler can figure out**
- Our code lives at forms **3–5**; form 1 is for when you're confused (write it out!)

</v-clicks>

<!--
Walk down the ladder. 2: Swift knows sorted wants (String, String) -> Bool, so drop
the types. 3: a single expression returns itself. 4: $0 and $1 are automatic names
for the first and second input. 5: the closure is the last argument, so it moves
outside the parentheses. 6: > is already a function of the right type.
Tip: when a short form confuses you, rewrite it as form 1 in your head.
-->

---

# `$0`, `$1`, `$2` in our code

`AppMain/Views/MainView.swift`: wiring the screens to the app model

```swift {all|1|2-3|4|5-6|all}
play:         { model.player.play($0) },
loadSession:  { try await model.repositories.sessions.session(id: $0, context: $1) },
setSound:     { model.player.setBackgroundSound(id: $0, volume: $1) },
start:        { timer.start($0, config: $1, sound: $2) },
close:        { timer.close() },
openPaywall:  { model.openJoinPaywall() },
```

<v-clicks>

- `$0` = 1st input, `$1` = 2nd, `$2` = 3rd: like Kotlin's `it`, but numbered
- No `$` at all → the closure ignores its inputs (or has none)
- **Team habit:** `$0` for one-liners; give names (`{ id, volume in … }`) when it grows

</v-clicks>

<!--
These are the hooks MainView hands to the navigation. Each one is a tiny adapter:
"when a screen says play, call the player". Read $0 as "the first thing I was given".
-->

---

# Ignoring inputs: `_ in`

```swift
// TimerPlayer: a default that does nothing until AppMain sets a real one
public var onProgress: @MainActor (TimerProgressEvent) -> Void = { _ in }

// Settings: a default "open course" that ignores the UUID
debugOpenCourse: @escaping @MainActor (UUID) -> Void = { _ in }

// AVSessionAudioEngine: KVO gives (player, change); we only need the player
player.observe(\.timeControlStatus, options: [.new]) { [weak self] player, _ in … }
```

<v-clicks>

- `_` means **"I get this input but I don't use it"**
- `{ _ in }` is the **do-nothing closure**: 56 of them in our code, mostly as defaults
- `{}` is the do-nothing closure with **no** inputs: `PlayerTopBarView(onClose: {}, onMinimize: {})`

</v-clicks>

<!--
You'll see { _ in } everywhere in previews and defaults. It's a placeholder:
"accept the value, do nothing". The compiler forces you to acknowledge each input,
so _ is how you say "I know, I don't care".
-->

---
layout: section
---

# 3 · Trailing closures
Why SwiftUI is full of `} label: {`

---

# One trailing closure

When the **last** argument is a closure, it can go **after** the `)`

<div class="grid grid-cols-2 gap-6 pt-2">
<div>

**Without**

```swift
.onOpenURL(perform: { url in
    model.open(url)
})

Task(operation: {
    await action()
})
```

</div>
<div>

**With (what we write)**

```swift
.onOpenURL { model.open($0) }



Task {
    await action()
}
```

</div>
</div>

<v-clicks>

- The argument label (`perform:`, `operation:`) **disappears**
- If the closure is the **only** argument, the `()` disappears too
- So `Task { … }`, `.sheet(isPresented: $x) { … }`, `ForEach(items) { item in … }` are all **function calls**

</v-clicks>

<!--
This is the single most important syntax rule for reading SwiftUI. Whenever you see
a name followed by braces, it's a function call whose last argument is a closure.
Task { } is not a keyword; it's Task(operation: { }).
-->

---

# Several trailing closures (Swift 5.3)

`Core/AppDesign/Components/AppTabBarView.swift` (trimmed)

```swift {all|1|2-5|all}
Button { select(item.id) } label: {
    VStack(spacing: 2) {
        Image(item.icon.rawValue, bundle: .module)
        Text(item.title)
    }
}
```

<v-click>

Same call, long form:

```swift
Button(action: { select(item.id) }, label: {
    VStack(spacing: 2) { … }
})
```

</v-click>

<v-clicks>

- **First** trailing closure: no label · **every next one**: `label:` before its `{`
- `Button`'s first closure = what a tap **does**, `label:` = what it **looks like**

</v-clicks>

<!--
Once you know the rule, `} label: {` stops being weird: it's just the second
closure argument. The first one has no label, every following one keeps its label.
-->

---

# Spot them in Settings

`Features/Settings/Views/SettingsView.swift` (trimmed)

```swift {all|1-4|5-6|7-8|10|11-12|13-14|all}
Section {
    CheckmarkRow(title: copy(.settingsLanguageSystem), selected: …) {
        language.select(.system)
    }
} header: {
    Text(copy(.settingsLanguage))
} footer: {
    Text(copy(.settingsLanguageFooter))
}
.alert(copy(.settingsDeleteTitle), isPresented: $confirmsDeletion) {
    Button(copy(.commonCancel), role: .cancel) {}
    Button(copy(.settingsDeleteConfirm), role: .destructive) { leave { … } }
} message: {
    Text(copy(.settingsDeleteMessage))
}
```

<!--
Count the closures: Section has three (content, header, footer). CheckmarkRow's
action is trailing. The alert has two: buttons, then message. Inside the buttons,
`{}` is the do-nothing closure and leave takes yet another one.
-->

---

# How to read a brace: "who runs this, and when?"

<div class="text-sm">

| You see | Who runs the closure | When |
|---|---|---|
| `Button { … }` | SwiftUI | on tap |
| `} label: { … }` | SwiftUI | to draw the button |
| `.sheet(isPresented:) { … }` | SwiftUI | when the sheet opens |
| `.onOpenURL { … }` | iOS | when a link opens the app |
| `ForEach(items) { item in … }` | SwiftUI | once per item |
| `Task { … }` | Swift runtime | right away, off to the side |
| `items.map { … }` | `map` | immediately, once per element |

</div>

<v-click>

<div class="pt-2 text-lg">

Code inside `{ }` **does not run where it is written**. Always ask who calls it and when.

</div>

</v-click>

<!--
This is the mental model that matters most. Beginners read top to bottom and think
the code in the button runs when the view appears. It doesn't. The closure is
handed to SwiftUI, and SwiftUI calls it later, maybe never.
-->

---
layout: section
---

# 4 · Capturing
Closures remember what they can see

---

# A closure keeps what it uses

```swift {all|2|3-6|9-11|all}
func makeCounter() -> () -> Int {
    var count = 0
    return {
        count += 1
        return count
    }
}

let next = makeCounter()
next()   // 1
next()   // 2   ← count survived after makeCounter returned
```

<v-clicks>

- The closure **captures** `count`: it carries a reference to it in its backpack
- Captured things **stay alive as long as the closure is alive**
- That's powerful… and it's exactly how memory leaks happen (section 6)

</v-clicks>

<!--
makeCounter has returned, its local variable should be gone, but the closure still
holds it. Closures capture variables by reference. Keep this backpack picture in
mind: whatever is in the backpack can't be freed while the closure exists.
-->

---

# Capturing in our code: closures as settings

`Core/AppCore/Progress/ListeningReporter.swift`

```swift {all|2-4|8-9|all}
public init(repository: any ProgressReportRepository, store: any ProgressReportStore,
            now: @escaping @Sendable () -> Date = { Date() },
            timeZone: @escaping @Sendable () -> TimeZone = { .current },
            newID: @escaping @Sendable () -> UUID = { UUID() }) { … }

// a progress report is stamped by calling the closures
ProgressReport(id: newID(), …,
               clientTime: now().formatted(.iso8601),
               timeZone: timeZone().identifier)
```

<v-clicks>

- In the app: the defaults ask the real clock
- In tests: pass `now: { fixedDate }`, and the closure **captures** the test's date
- "Pass a closure instead of calling the system" = **easy-to-test code**

</v-clicks>

<!--
Why not call Date() directly? Because then the test can't control time.
Taking a closure with a sensible default is a tiny dependency injection.
The test's closure captures a fixed date, and every report gets that date.
-->

---
layout: section
---

# 5 · `@escaping`
Will the closure outlive the call?

---

# Non-escaping vs escaping

<div class="grid grid-cols-2 gap-8 pt-2">
<div>

**Non-escaping** (the default)

```swift
batch.map(\.id)
items.filter { $0.type != .unknown }
```

Runs **before the function returns**, then it's gone.

</div>
<div>

**`@escaping`**

```swift
init(…, action: @escaping () -> Void) {
    self.action = action   // stored
}
```

**Stored** or run **later**: outlives the call.

</div>
</div>

```mermaid
flowchart LR
  A["init(action:) called"] --> B["self.action = action"] --> C["init returns"] --> D["user taps, minutes later"] --> E["action() runs"]
```

<v-click>

- The compiler **forces** you to write `@escaping` when a closure is kept: it's a warning label, "this closure lives on, check what it captures"

</v-click>

<!--
Non-escaping is safe and cheap: map runs the closure right now and forgets it.
Escaping means the closure is saved somewhere and called after the function has
already returned. That's why the compiler makes you label it: captured things
will live on too.
-->

---

# `@escaping` in our code

```swift
// AudioEngine protocol: the engine keeps the handler and calls it on every event
func setEventHandler(_ handler: @escaping @MainActor (AudioEngineEvent) -> Void)

// SessionPlayer: kept until playback hits a premium-only session
init(…, onPremiumRequired: @escaping @MainActor () -> Void)

// SettingsView: the action runs later, inside a Task
private func leave(_ action: @escaping @MainActor () async -> Void) {
    guard !isLeaving else { return }
    isLeaving = true
    Task {
        await action()
        isLeaving = false
    }
}
```

<v-clicks>

- Three ways to escape: **stored** in a property, **called later** by someone else, **moved into a `Task`**
- A closure **property** (`var onProgress: (…) -> Void`) is always escaping: no label needed

</v-clicks>

<!--
Every @escaping in our code is one of these three. Notice leave: the closure is
called inside a Task, which runs after leave returns, so it escapes.
-->

---
layout: section
---

# 6 · `[weak self]`
Breaking retain cycles

---

# The retain cycle

`SessionPlayer` owns an audio engine. The engine stores a handler that calls back into the player.

```mermaid
flowchart LR
  P["SessionPlayer"] -- "owns (strong)" --> E["AudioEngine"]
  E -- "stores (strong)" --> H["handler closure"]
  H -- "captures self (strong)" --> P
```

<v-clicks>

- Classes are freed when **nobody holds them** (ARC: Automatic Reference Counting)
- Here everyone holds someone → the circle never reaches zero → **never freed**
- Result: the old player keeps listening, playing, using memory: a **leak**

</v-clicks>

<!--
Swift frees a class instance when its reference count reaches zero. A closure that
captures self adds one. If self (directly or indirectly) holds the closure, we have
a circle: three objects holding each other's hands, none can leave.
-->

---

# The fix: a capture list

`Core/AppCore/Playback/SessionPlayer.swift`

```swift {all|1|2-3|all}
engine.setEventHandler { [weak self] event in self?.handle(event) }
sequencer?.onSessionAudio = { [weak self] in self?.openAudioGate() }
sequencer?.onFinished     = { [weak self] in self?.runFinished() }
```

<v-clicks>

- `[ … ]` before the inputs = **capture list**: how to capture
- `weak` = hold `self` **without keeping it alive** → the circle is broken
- `self` becomes **optional**: it may already be gone
- `self?.handle(event)` = "if the player still exists, call it; otherwise do nothing" (optional chaining: Kiet)

</v-clicks>

```mermaid
flowchart LR
  P["SessionPlayer"] -- "strong" --> E["AudioEngine"] -- "strong" --> H["handler"]
  H -. "weak" .-> P
```

<!--
The capture list changes how self is captured. Weak means "I'd like to talk to
you, but don't keep you alive for me". When the player goes away, the handler's
self becomes nil and calls become no-ops. Kiet explains the ?. part.
-->

---

# `[weak self]` in a stored `Task`

`SessionPlayer.swift`: preparing a practice run

```swift {all|1|2-3|4|5-6|all}
preparing = Task { [weak self] in
    let held = await store.current()
    // …the player may have closed while we waited
    guard let self, run == self.practiceRun, !Task.isCancelled else { return }
    self.runSettings = settings
    self.begin(.audioOnly, bells: nil)
}
```

<v-clicks>

- The task is **stored** (`preparing`) and **waits** on the network → it can outlive the screen
- `guard let self` = "still here? continue with a normal `self`; gone? stop"
- After the `guard`, no more `?`: write `self.` normally

</v-clicks>

<!--
Common pattern in our playback code. Capture weakly, do the slow await, then
unwrap self once with guard let. If the user closed the player meanwhile, we just
return. Note the check against practiceRun too: a newer run wins.
-->

---

# When do I write `[weak self]`?

<div class="text-sm">

| Situation | Weak? | Why |
|---|---|---|
| `map`, `filter`, `sorted`… (non-escaping) | **No** | runs now, then it's gone |
| SwiftUI view (`struct`) closures | **No** | structs aren't reference counted, no cycle |
| `self` stores the closure, directly or via something it owns | **Yes** | that's the cycle |
| `Task` stored in a property / waiting a long time | **Yes** | don't keep a closed screen alive |
| Short `Task { }` in a `@MainActor` model, not stored | Usually not | it ends soon and releases `self` |

</div>

<v-click>

- `[unowned self]` also breaks cycles but **crashes** if `self` is gone: our code uses it **0 times**; `weak` is the safe default

</v-click>

<!--
You don't sprinkle weak self everywhere. Ask one question: does self, directly or
indirectly, keep this closure? If yes, weak self. In SwiftUI views self is a struct,
so there's nothing to leak; that's why you never see weak self in our views.
-->

---
layout: section
---

# 7 · Key paths
Confusing syntax: `\.name`

---

# A key path points at a property

```swift {all|1|3|4|5|all}
struct Coach { let name: String; let bio: String }

let path = \Coach.name          // KeyPath<Coach, String>: "the name of a Coach"
let coach = Coach(name: "An", bio: "…")
coach[keyPath: path]            // "An"
```

<v-clicks>

- `\Type.property` = a **reference to a property**, not its value: an address, not the house
- When Swift knows the type, write just `\.name`
- `KeyPath<Root, Value>` = "from a `Root`, gets a `Value`"

</v-clicks>

<!--
The backslash is the confusing part. Read it as "the path to". \Coach.name is
"the path to a coach's name". It doesn't hold any name until you apply it to a
coach with the keyPath subscript.
-->

---

# Key paths as functions (Swift 5.2)

```swift
coaches.map(\.name)          // same as  coaches.map { $0.name }
```

From our code:

```swift
// CourseHeaderView: "Coach A, Coach B"
course.coaches.map(\.name).joined(separator: ", ")

// ListeningReporter: drop the reports that were sent
store.remove(Set(batch.map(\.id)), for: account)

// Course decoding: keep only the sessions that decoded
sessions = try container.decode([Lossy<SessionCard>].self, forKey: .sessions).compactMap(\.value)
```

<v-click>

- Anywhere a closure `(Root) -> Value` is expected, `\.value` works: **pick one property from each element**

</v-click>

<!--
This is where you'll meet key paths most. map(\.name) is just shorter than
map { $0.name }. compactMap(\.value) keeps the non-nil values: that's the Lossy
wrapper from my first deck, skipping broken items.
-->

---

# Key paths in SwiftUI and beyond

```swift
ForEach(0..<5, id: \.self) { _ in … }                          // StarsView: the number is its own id
ForEach(Array(course.parts.enumerated()), id: \.element.id) { index, part in … }
@Environment(\.sxTheme) private var theme                      // read one value from the environment
player.observe(\.timeControlStatus, options: [.new]) { … }      // AVPlayer: watch one property
```

<v-clicks>

- `id: \.self` → "each element **is** its own identity" (numbers, strings, enums)
- `\.element.id` → key paths **chain**: the tuple's `element`, then its `id`
- `@Environment(\.sxTheme)` → "which value from the environment" (Kiet: property wrappers)

</v-clicks>

<!--
Same idea every time: tell an API which property to use, without reading it yourself.
ForEach needs to know what identifies each row; Environment needs to know which value
you want; KVO needs to know which property to watch.
-->

---

# A key path as a parameter

`Features/Player/ViewModels/PlayerModel.swift`

```swift {all|1-2|4|5-6|7|all}
var previousStep: PlayerOutput? { step(to: \.previous) }
var nextStep: PlayerOutput?     { step(to: \.next) }

private func step(to neighbour: KeyPath<CourseContext, CourseNeighbour?>) -> PlayerOutput? {
    guard let context = player.session?.courseContext,
          let target = context[keyPath: neighbour] else { return nil }
    return .step(sessionId: target.sessionId, ref: context.ref(for: target))
}
```

<v-click>

- One function, two directions: the caller says **which** property, `step` does the rest
- No duplicated "previous" and "next" logic

</v-click>

<!--
This is the less common but neat use: a key path as an argument. The player's
previous and next buttons share the same code; only the property differs.
-->

---

# Now read it yourself

`AppMain/Views/MainView.swift` (trimmed)

```swift {all|3|4|5|6|7-8|all}
init(model: AppModel) {
    _navigation = State(initialValue: MainNavigation(
        play: { model.player.play($0) },
        loadSession: { try await model.repositories.sessions.session(id: $0, context: $1) },
        openPaywall: { model.openJoinPaywall() },
        timer: model.timer.map { timer in
            TimerHooks(isRunning: { timer.isActive && !timer.isFinished },
                       start: { timer.start($0, config: $1, sound: $2) }, close: { timer.close() })
        }))
}
```

<v-clicks>

- Every `name: { … }` argument = a closure **stored** by `MainNavigation` (escaping) and run **later**
- `{ try await … }` → this closure's type is `async throws`
- `model.timer.map { timer in … }` → a **non-escaping** closure with a named input (Kiet: `Optional.map`)
- No `[weak self]`: `MainView` is a `struct`, and `model` lives as long as the app

</v-clicks>

<!--
Quiz time. Ask the room before each click: how many closures? Who runs them?
Escaping or not? Then reveal. If people can read this init, they can read most of
our wiring code.
-->

---

# Cheat sheet

<div class="text-sm">

| You see | It means |
|---|---|
| `{ a, b in … }` | closure with inputs `a`, `b` |
| `{ $0 > $1 }` | inputs unnamed: 1st, 2nd |
| `{ _ in }` / `{}` | do nothing (with / without inputs) |
| `foo { … }` | trailing closure: last argument of `foo` |
| `} label: { … }` | 2nd+ trailing closure, keeps its label |
| `(A) async throws -> B` | function type: in `A`, out `B` |
| `@escaping` | stored or run after the call returns |
| `[weak self]` + `self?.` / `guard let self` | don't keep `self` alive |
| `\.name` · `map(\.name)` | key path: a property's address · `map { $0.name }` |

</div>

<!--
Screenshot this slide. It covers almost every closure line in our app.
-->

---

# Recap

<v-clicks>

1. **A closure is a function as a value**: `{ inputs in body }`, typed `(In) -> Out`
2. **Shorten freely**: inferred types, implicit return, `$0`; expand in your head when lost
3. **Trailing closures**: braces after a call are its last argument(s); `} label: {` is the 2nd one
4. **Code in braces runs later**: ask who calls it and when
5. **`@escaping`** marks closures that outlive the call; they keep their captures alive
6. **`[weak self]`** breaks cycles when `self` keeps the closure
7. **Key paths** `\.name` point at a property; `map(\.name)` = `map { $0.name }`

</v-clicks>

<!--
If you remember one thing: braces don't run where they're written. Find out who
calls them and when, and SwiftUI becomes readable.
-->

---
layout: center
class: text-center
---

# Next up

**Kiet** — Syntactic sugar<br>
`Int?`, `??`, `?.`, `if let x`, property wrappers (`@State`, `$value`), result builders

<div class="pt-10 text-2xl">Questions?</div>

<!--
Hand over to Kiet: he explains the ?. and guard let self we just used, and how the
body block with all these closures gets built.
-->
