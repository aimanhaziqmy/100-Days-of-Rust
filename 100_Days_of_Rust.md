# 100 Days of Rust: From Beginner to Systems Programmer

Welcome to the 100 Days of Rust challenge! This guide will take you from the very basics of Rust to advanced topics like web development, systems programming, and writing a basic operating system.

---

## Phase 1: The Basics (Days 1 - 20)
*Goal: Understand syntax, basic tooling, and Rust's unique memory model.*

* **Day 1:** Installation (`rustup`), Hello World, and Cargo basics (`cargo new`, `cargo build`, `cargo run`).
* **Day 2:** Variables and Mutability, Constants, Shadowing.
* **Day 3:** Data Types (Scalars: Integers, Floats, Booleans, Chars. Compounds: Tuples, Arrays).
* **Day 4:** Functions, Parameters, Return Values, Statements vs. Expressions.
* **Day 5:** Comments, Control Flow (if, else if, else, loop, while, for).
* **Day 6:** **Project Day!** Build a simple CLI Guessing Game.
* **Day 7:** **Ownership!** The Stack and the Heap, Rules of Ownership, Variable Scope, The `String` type.
* **Day 8:** References and Borrowing (Mutable and Immutable References).
* **Day 9:** The Slice Type (String slices, Array slices).
* **Day 10:** Defining and Instantiating Structs (Tuple Structs, Unit-like Structs).
* **Day 11:** Method Syntax (`impl` blocks, associated functions).
* **Day 12:** Enums and Pattern Matching (`match` control flow operator).
* **Day 13:** Concise Control Flow with `if let`.
* **Day 14:** **Project Day!** Build a CLI to-do list manager using Structs and Enums.
* **Day 15:** Packages, Crates, and Modules (Organizing code).
* **Day 16:** Paths for referring to an item in the module tree (absolute and relative).
* **Day 17:** Bringing paths into scope with the `use` keyword.
* **Day 18:** Separating modules into different files.
* **Day 19-20:** **Review and Mini-Project!** Build a simple command-line calculator.

---

## Phase 2: Intermediate Concepts (Days 21 - 40)
*Goal: Master collections, error handling, generics, and traits.*

* **Day 21:** Common Collections: Vectors (`Vec<T>`).
* **Day 22:** Common Collections: Strings (`String` vs `&str`).
* **Day 23:** Common Collections: Hash Maps (`HashMap<K, V>`).
* **Day 24:** Error Handling: Unrecoverable errors with `panic!`.
* **Day 25:** Error Handling: Recoverable errors with `Result<T, E>`.
* **Day 26:** The `?` operator for propagating errors.
* **Day 27:** Generic Data Types (In Functions, Structs, Enums, and Methods).
* **Day 28:** Traits: Defining Shared Behavior.
* **Day 29:** Traits as Parameters, Returning Types that Implement Traits.
* **Day 30:** Validating References with Lifetimes.
* **Day 31:** Lifetime Annotation Syntax (Structs, Methods, Static Lifetimes).
* **Day 32:** Automated Tests: Writing tests (`#[test]`, `assert_eq!`).
* **Day 33:** Controlling How Tests Are Run, Testing Private Functions.
* **Day 34:** Integration Tests (the `tests` directory).
* **Day 35:** **Project Day!** Build a miniature `grep` tool (CLI search tool).
* **Day 36:** Improving the `minigrep` project (Refactoring, Error handling).
* **Day 37:** Adding environment variables to `minigrep`.
* **Day 38:** Writing errors to Standard Error (`stderr`) instead of Standard Output (`stdout`).
* **Day 39-40:** **Review and Mini-Project!** Build a text-based contact book that saves to a file using `serde` and `serde_json`.

---

## Phase 3: Advanced Concepts (Days 41 - 60)
*Goal: Functional programming features, smart pointers, and concurrency.*

* **Day 41:** Closures: Anonymous functions that capture their environment.
* **Day 42:** Iterators: Processing a series of items (`iter`, `into_iter`, `iter_mut`).
* **Day 43:** Performance of Iterators and Closures (Zero-cost abstractions).
* **Day 44:** Cargo Workspaces: Managing multiple related packages.
* **Day 45:** Publishing Crates to crates.io (Documentation comments, `cargo doc`).
* **Day 46:** Smart Pointers: `Box<T>` for allocating data on the heap.
* **Day 47:** The `Deref` Trait (Treating smart pointers like regular references).
* **Day 48:** The `Drop` Trait (Running code on cleanup).
* **Day 49:** `Rc<T>`: The Reference Counted Smart Pointer (Multiple ownership).
* **Day 50:** `RefCell<T>` and the Interior Mutability Pattern.
* **Day 51:** Reference Cycles and Memory Leaks (Creating trees).
* **Day 52:** Fearless Concurrency: Using Threads to Run Code Simultaneously.
* **Day 53:** Message Passing: Transferring data between threads (`mpsc` channels).
* **Day 54:** Shared-State Concurrency: Mutexes (`Mutex<T>`).
* **Day 55:** Shared-State Concurrency: `Arc<T>` (Atomic Reference Counting).
* **Day 56:** Extensible Concurrency with the `Sync` and `Send` Traits.
* **Day 57:** Object-Oriented Programming Features in Rust.
* **Day 58:** Implementing an Object-Oriented Design Pattern (State Pattern).
* **Day 59-60:** **Project Day!** Build a multi-threaded web server from scratch.

---

## Phase 4: Ecosystem, Macros, and Unsafe Rust (Days 61 - 75)
*Goal: Advanced language features and integrating with other languages.*

* **Day 61:** Advanced Lifetimes (Lifetime Subtyping, Bounds, Trait Object Lifetimes).
* **Day 62:** Advanced Traits (Associated Types, Default Type Parameters, Fully Qualified Syntax).
* **Day 63:** Advanced Types (Newtype Pattern, Type Aliases, The Never Type `!`, Dynamically Sized Types).
* **Day 64:** Advanced Functions and Closures (Function Pointers, Returning Closures).
* **Day 65:** Macros: Declarative Macros (`macro_rules!`).
* **Day 66:** Macros: Procedural Macros (Custom `#[derive]`, Attribute-like, Function-like).
* **Day 67:** Unsafe Rust: Dereferencing Raw Pointers.
* **Day 68:** Unsafe Rust: Calling Unsafe Functions, FFI (Foreign Function Interface).
* **Day 69:** Unsafe Rust: Accessing Mutable Static Variables, Implementing Unsafe Traits.
* **Day 70:** Async/Await Basics (Futures, `tokio` runtime).
* **Day 71:** Async Web Requests with `reqwest`.
* **Day 72:** Database Interaction: SQLx (PostgreSQL/SQLite) or Diesel.
* **Day 73:** Serialization/Deserialization mastery with `serde`.
* **Day 74-75:** **Project Day!** Build a RESTful API using Actix-Web or Axum and a database.

---

## Phase 5: Domain-Specific Applications & OS Development (Days 76 - 100)
*Goal: Specialize in complex, real-world domains like WebAssembly, Embedded, or OS Dev.*

*Note: Choose a track or mix and match! This guide focuses on getting towards OS Dev as requested.*

* **Day 76:** Introduction to `no_std` (Writing Rust without the standard library).
* **Day 77:** Freestanding Rust Binary (Building an executable that runs without an OS).
* **Day 78:** Booting a minimal kernel.
* **Day 79:** VGA Text Mode (Printing to the screen in a custom OS).
* **Day 80:** Setting up a testing framework for our OS (`custom_test_frameworks`).
* **Day 81:** CPU Exceptions and interrupts (Handling faults).
* **Day 82:** Double Faults (Setting up the Global Descriptor Table - GDT).
* **Day 83:** Hardware Interrupts (Programmable Interrupt Controller - PIC).
* **Day 84:** Handling keyboard input in our OS.
* **Day 85:** Memory Management Basics (Paging, Page Tables).
* **Day 86:** Heap Allocation (Setting up a custom allocator for our OS).
* **Day 87:** Async/Await in OS Development (Cooperative multitasking).
* **Day 88-90:** **OS Mini-Project:** Polish your kernel (Add a simple shell, colors, scrolling).
* **Day 91:** WebAssembly (Wasm) introduction with Rust (`wasm-bindgen`, `wasm-pack`).
* **Day 92:** Building a frontend web app with Rust using the Yew or Leptos framework.
* **Day 93:** Integrating Rust Wasm with a Javascript/TypeScript frontend.
* **Day 94:** GUI Development with Rust (e.g., Tauri, Iced, or eframe/egui).
* **Day 95:** Network Programming (TCP/UDP Sockets deep dive).
* **Day 96:** Building a custom terminal user interface (TUI) with `ratatui` (formerly `tui-rs`).
* **Day 97:** Advanced debugging and profiling Rust applications.
* **Day 98-99:** **Final Polish:** Documenting, testing, and optimizing your projects.
* **Day 100:** **Graduation!** Write a blog post about your journey, contribute to an open-source Rust project, or start your next big Rust app!

## Resources for the Journey
* **The Rust Programming Language (The Book):** https://doc.rust-lang.org/book/
* **Rust by Example:** https://doc.rust-lang.org/rust-by-example/
* **Writing an OS in Rust (by Philipp Oppermann):** https://os.phil-opp.com/
* **Tokio Tutorial:** https://tokio.rs/tokio/tutorial
* **Rustlings (Practice exercises):** https://github.com/rust-lang/rustlings
