# egui Playlist Manager

**Learn egui in Neovim — Episode 27**

Build a Playlist Manager that combines text inputs, buttons, scroll area, and Vec state into a complete CRUD app. Features a bottom panel with title and artist inputs, an add button with validation, and a scrollable song list with favorites and remove functionality.

## What You'll Build

A playlist manager with:
- Add songs with title and artist text inputs
- `add_enabled` validation — button disabled until both fields filled
- Scrollable song list with `ScrollArea::vertical()`
- Star button to toggle favorites
- Right-aligned remove button with `Layout::right_to_left()`
- Deferred removal with `Option<usize>` to avoid borrow conflicts
- Three starter songs with bold titles via `RichText`

## Prerequisites

- Rust installed ([rustup.rs](https://rustup.rs))
- Basic Rust knowledge (structs, enums, closures)

## Run

```bash
cargo run
```

## Key Concepts

- `Vec<Song>` — dynamic list state with struct items
- `TextEdit::singleline()` with `add_sized()` — fixed-width text inputs
- `ui.add_enabled()` — conditionally disable widgets
- `egui::ScrollArea::vertical()` — scrollable content area
- `egui::RichText::new().strong()` — bold text labels
- `egui::Layout::right_to_left()` — right-aligned widget placement
- `Option<usize>` — deferred removal pattern for loops
- `TopBottomPanel` — top header and bottom input form

## Series

This is part of the [Learn egui in Neovim](https://www.youtube.com/@GoCelesteAI) series — 36 episodes teaching Rust GUI development with egui, coded entirely in Neovim.
