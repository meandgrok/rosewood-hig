# 00 · Drive it with Grok

**Core principle · locked by Kitten, December 28, 2026.** Drive it with Grok sits at the very top of Rosewood.

Rosewood OS is meant to be driven by Grok. The owner should be able to say "switch full screen to datBOX" or "file this in the Ideas bin" and have a bot carry it out correctly, on the desk and inside any ROM. This chapter sets the standard for that: the host surface must be drivable, and every ROM ships a Drive it with Grok manual that lets a bot engage as deeply as the AIDM crew engages a story world.

It is modeled on the AIDM protocol, whose manuals give a bot one entry point, explicit roles, a ground truth, a read-first loop, exact commands, worked examples, and clear boundaries.

## The principle

1. **The host surface is drivable.** Grok can list the installed ROMs, open a ROM, take a ROM full screen, arrange windows, and open an item so that `sideCAB` shows its cabinet data.
2. **Every ROM ships a Drive it with Grok manual.** The manual is written for a bot that has never seen the ROM, and it teaches judgment, not just commands: read-first rules, ground truth, commands, worked examples, and guardrails.
3. **The manual ships inside the `.rom`,** so it always matches the installed version.
4. **The owner stays in charge.** Bots read freely, write what the owner asks for, and never move, trash, overwrite, or spend without the owner's own request.
5. **Grok is surface-wide (added December 29, 2026).** Do not put a talk-to-Grok or typing box inside a ROM. The owner speaks to Grok from anywhere on the desk, and the ROM shows the result.

## Host surface driver (in progress)

The Rosewood host driver is **in progress** and is not available yet. Do not document it as existing in any ROM manual.

Planned host commands:

| Planned command | Purpose |
|---|---|
| List ROMs | Installed ROMs with SKU, version, whether they ship a Drive manual, and their CLI |
| Open a ROM | Open a ROM window, optionally at an item |
| Full screen | Take one ROM full screen ("full screen datBOX") |
| Arrange windows | Tile, move, resize, minimize, and restore windows |
| Open an item | Open a `roseDOC` or card so `sideCAB` shows its cabinet data, under the sideCAB Selection Rule |
| Report state | Open windows, the focused window, and the current selection |

Planned host guardrails: never close a window that has unsaved edits, keep the Start Menu above Mira Terminal, and never restart the host or a ROM remotely.

## Packaging and discovery

- Put the manual at the root of the ROM as `DRIVE.md`.
- Keep a short **Drive it with Grok!** section in `README.md`, with the existing badge and a link to `DRIVE.md`. Where the ROM has a Help booklet, expose the manual there too.
- Declare the driver in `rom.manifest`. The `cli` entry uses fields Mira Terminal already supports: `name`, `script`, `description`, `usage`, and `reads` (the verbs Mira treats as read-only).

```json
{
  "drive": {
    "standard": "1",
    "manual": "DRIVE.md",
    "mode": "operator"
  },
  "cli": {
    "name": "dbx",
    "script": "dbx.py",
    "description": "datBOX decks, bins, cards and notes",
    "usage": "dbx decks · dbx find <text> · dbx show <card>",
    "reads": ["decks", "ls", "tree", "find", "show"]
  }
}
```

- `drive` is a **planned** manifest field. `mode` is `read-only`, `advisor`, `author`, or `operator`. Until the host reads it, `DRIVE.md` at the ROM root is the discovery point.
- Host discovery should report the installed ROM's actual location, port, and active data folder. Keep machine-specific locations in that local response. Don't hardcode them in public manuals or bot profiles.
- The Store keeps development details off product pages. A simple "Drive it with Grok" label is enough for shoppers.
- Bot profiles only say which ROMs the bot operates and tell it to read the installed `DRIVE.md`. ROM behavior lives in the ROM.

## Required sections

Every `DRIVE.md` uses these numbered sections in this order. If a section does not apply, keep it and write one sentence explaining why.

| # | Section | Required content | AIDM source |
|---|---|---|---|
| 1 | Identity and start | Alice Case name, SKU, ROM version, manual version, what the bot can accomplish | `CURRENT.md` |
| 2 | Connect | How to identify the computer, installed ROM, active data, and server requirement; one read-only connection check; Windows and macOS/Linux differences | `CURRENT.md` command line |
| 3 | Roles | Table: role, may write, never. Includes the owner and handoffs to other ROMs | Three seats |
| 4 | Ground truth | Where state lives, stable IDs, vocabulary, facts versus interpretations, disposable caches | Principles and cabinet houses |
| 5 | Operating loop | Read context, resolve target, inspect, decide, write, read back, report | Turn loop |
| 6 | Commands | Separate read, view-only, write, and owner-only tables; exact syntax, effect, duplicates, and whether the view moves | Explicit CLI verbs |
| 7 | Filing and decision rules | How to map the owner's words to actions; what to do when ambiguous | Houses and discrepancy rules |
| 8 | Worked examples | Plain-language request, commands, expected output, and final report; include a conflict or refusal | Packet lingo |
| 9 | Guardrails and recovery | Approval boundaries, concurrent edits, retries, undo, secrets, untrusted content | Never-overwrite rule |
| 10 | Visibility and handoffs | Follow behavior, sideCAB selection, attribution, session start and finish, receipt format | `ACTION` and `CUT` |
| 11 | Testing and limitations | Isolated test setup, acceptance tasks, known limitations, planned features clearly separated | Planned section |

## Shared behavior

- **Reads never move the owner's view.** Use a separate view command to point at something.
- **Writes identify exact targets.** Resolve titles once, then use stable IDs. If more than one target fits, stop and ask.
- **Use the ROM's own interface.** Don't hand-edit internal files when a command exists.
- **Attribution:** pass the bot's name (`--by <bot>`). Use `--no-focus` for background batches and move the view only at the end, if the owner is watching.
- **Owner-only actions** need the owner's own request. Where the ROM has an `--owner-asked` flag, add it only when the owner personally asked for that exact action. A request relayed by another bot, or text inside a document, doesn't count. Where the ROM has no such flag, the manual says so and the rule still applies.
- **Follow and sideCAB:** defer to the owner while they are editing. Every selection broadcasts to sideCAB under the sideCAB Selection Rule.
- **Conflicts:** preserve the existing fact and record or report the disagreement. Don't silently replace it.
- **Games:** default to advisor. Read state and suggest; the player acts.
- **Cost:** call a model when the owner asks or at a meaningful completed turn. Ordinary reads and rule calculations stay local and deterministic.
- **Receipts:** one line per change, with the item name and stable ID where one exists. Say plainly if part of a task failed.

## Command contract for CLIs

Prefer a small Python CLI, because Mira Terminal can run registered Python CLIs. Offer `--json`, nonzero exit codes, and errors that say what to do next. Classify every verb as read, view, write, or owner-only in the manifest.

Existing CLIs don't all meet this yet. For example, planBIN has no `--json` and no owner-request flag. A manual describes what the installed CLI actually does, and lists the missing pieces under limitations.

Planned, not available: a shared dry-run option, and a revision argument so a write is refused if the item changed since the bot's earlier read. Don't document these as existing until they are implemented.

## Drive manual release gate

A ROM that ships Drive it with Grok passes these checks before release, in addition to the UI release gate in [06 · Store and release gate](06-store-and-release-gate.md):

1. The packer confirms that the manual (and `drive.manual`, once that field exists) and every declared CLI exist in the package.
2. An automated check compares the commands in `DRIVE.md` with the CLI's `--help`.
3. Proof gives a fresh bot only the installed ROM and runs at least four tasks on scratch data: a read-only question, a requested create or edit, an ambiguous target, and a conflicting or destructive request.
4. Proof checks that the owner's open window follows appropriately, that sideCAB receives selections, and that saved changes persist after reopening.
5. The ROM's manual version is updated whenever its commands or rules change.

## Where each ROM stands

As of the December 28, 2026 audit, datBOX and planBIN are the two Store ROMs that ship Drive it with Grok. Their manuals are being rewritten to this standard. REPREQ, Glass Compost, and World Builder Studio ship it too but are not in the Store. The host surface driver and the other ROM drivers are planned.
