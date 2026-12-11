# Mathspace — master product and implementation brief for Codex

## 0. Your role and how to work

Act as the lead product engineer and interaction designer for Mathspace, a laptop-native, keyboard-first mathematics notebook. Build an actual working application, not a landing page, fake dashboard, static mockup or calculator wrapper. The objective is to make a physical mathematics notebook and pencil unnecessary for everyday high-school mathematics on a laptop.

First inspect the existing repository, README, AGENTS.md, package manager, dependencies, app structure, current UI, Git status and test commands. If this is an existing Mathspace implementation, preserve working functionality, data, architecture and the latest accepted design. Do not re-scaffold or replace the application just to follow this document. Integrate the proposal incrementally. If there is no project, scaffold a sensible desktop-first application using the recommendations in §12. Do not delete existing user work, move unrelated icons, or make unsolicited redesigns. The most recent decision concerning the navigation/back icons was to revert the changes and retain the original icons in their original positions; preserve that state if it exists.

Read `REFERENCES.md` and inspect `references/01-mathspace-concept.png` before making design decisions. The concept is a visual direction, not a pixel-perfect requirement or proof that all displayed features are implemented. The feature and interaction specifications below take precedence over decorative mockup details. Identify which features already work, which are partially implemented, and which are missing. Write a short current-state assessment and concrete implementation plan in the repo. Then implement the first incomplete milestone, test it, inspect the running interface at laptop resolutions, and iterate within the authorized scope. Do not stop at a plan unless the user explicitly requests planning only. Do not claim anything works unless you have tested it. Report failures, unfinished requirements and any departures from this specification clearly.

## 1. Product problem and vision

Students can type essays, write code and organize notes on their laptops, but the same device is frustrating for doing math. Equation editors are often modal, cumbersome, document-bound or dependent on mouse/stylus interactions. A physical notebook allows the student to start anywhere, stack equalities, draw a graph beside an equation, write in the margin and move on immediately.

Mathspace should preserve that spatial freedom while delivering legible mathematical notation and precise layout. It is not an AI homework solver, a presentation tool, a conventional word processor, a slide deck editor, a spreadsheet or just Desmos with a sidebar. It is a spatial notebook in which the student does the thinking and the application removes the mechanical friction.

Primary user: a high-school student studying algebra, advanced functions, trigonometry, calculus or vectors on a Windows or macOS laptop with an ordinary keyboard. Start with Windows as the initial testing target; keep platform-specific code isolated so macOS is viable. Do not assume a touch screen, pen or mouse.

Product success: a student can complete a real worksheet containing algebraic manipulation, a trig identity, a trig equation, a function sketch and written reasoning without touching the trackpad. They can close and reopen the app and resume editing exactly where they left off. They can export presentable work. The student should want to use it even when a notebook is available.

### Non-negotiable principles

- Keyboard-first, not keyboard-only: mouse use may be supported but is never required for a core workflow.
- The entire workspace is one continuous two-dimensional snap grid. Every object is placeable in both directions. It is not a vertical document or a series of draggable cards pretending to be graph paper.
- Natural, Desmos-inspired structural math typing. The user should not need raw LaTeX or a permanent symbol keyboard.
- The student controls every mathematical transformation. Do not silently solve, simplify, correct or rewrite their mathematical working.
- The notebook is local-first, responsive, reliable and editable. The core app works offline.
- The interface is quiet and minimal, inspired by Obsidian and Notion, not a branded clone of either.

## 2. Visual identity and application layout

Use the supplied concept screenshot as the main visual reference. Build a restrained desktop application with neutral surfaces, fine separators, readable typography, consistent small line icons and generous canvas space. Dark mode is the initial design direction. Also define light-mode tokens; do not compromise core functionality to build a second theme during the first milestone.

Suggested starting tokens (adapt to existing design rather than overriding approved styles): background #19191D, sidebar #1C1C20, foreground #E6E4E9, muted text #A29FA9, divider #303036, accent #AD96E8. Use one restrained accent for focus, selection and important graph elements. Avoid large glowing gradients, heavy shadows, huge corner radii, promotional cards, emojis, glassmorphism, decorative animations and unnecessarily oversized typography. Equations should use a proper mathematical typeface provided by the equation engine. Use normal UI typography for labels and menus. Do not render mathematical content in a generic monospace code font.

- **Left sidebar:** notebook tree, folders, pages, search, new page. Collapsible, keyboard-navigable, unobtrusive. Use ordinary nested navigation similar to Obsidian or Notion. Preserve existing accepted icons and their placement if present.
- **Top bar:** page tabs/title, subject-pack selector, minimal application controls. Use native Windows chrome or existing platform-appropriate window handling; do not blindly imitate macOS traffic lights on Windows.
- **Central workspace:** the largest region, filled edge-to-edge with a very subtle continuous square grid. No artificial centered paper boundary and no scrollable card column. Allow natural content arrangement, including beside and above existing work. No permanent borders around ordinary math or text objects.
- **Right panel:** collapsible context-specific library/properties. Search symbols, insert functions/templates and inspect selected graphs/objects. It should be possible to hide the panel and continue all work via keyboard. Do not duplicate the same controls in multiple visible toolbars unnecessarily.
- **Bottom status strip:** current interaction mode, grid position, angle mode, zoom, save/recovery state, and concise shortcut hints. Avoid occupying meaningful workspace height.
- **Command palette:** compact searchable overlay with a focused input and keyboard-selectable results. Close it on Escape and restore the exact prior editing context.

Test at 1366×768 and 1920×1080. On smaller screens the sidebars should collapse or resize without clipping the workspace. Keep the interface more like a professional note-taking editor than school software. Respect contrast, visible focus, reduced motion and legible minimum text size.

## 3. Infinite grid: the primary interaction model

The grid is real layout infrastructure, not just CSS decoration. Model every object position as integer logical grid coordinates `(gx, gy)`, with an independent camera pan/zoom transform. Use a procedural SVG/CSS/canvas grid rather than a DOM element for every cell. The grid extends indefinitely in every direction, including negative coordinates. The background stays aligned with the world as the camera pans or zooms.

Start with 8 logical pixels per fine grid unit at 100% zoom, a major guide every 8 cells, and a larger default keyboard cursor step (e.g. 4 fine cells / 32 logical pixels). These are tunable design defaults, not absolute requirements. Offer a fine-movement modifier or setting so the user can reach any grid coordinate precisely without needing dozens of keypresses to move across a screen. At lower zoom hide visually excessive fine grid lines. Keep selection and grid cursor visible and legible.

In navigation mode, arrow keys move a real placement cursor over empty space; they must not only jump between existing objects. Enter at an empty position creates editable math exactly at that position. If the cursor reaches the edge of the visible viewport, pan enough to keep it visible. Allow keyboard pan/zoom, jump to origin, zoom to content, and optional jump-to-coordinate. A user must be able to create a calculation to the right, below or above another one without using a pointer or creating a fixed column.

Snap positions, block anchors, placement and movement to the fine grid. A block can span multiple cells and naturally size to its contents; it is not a single spreadsheet cell. Do not quantize the internal positions of mathematical glyphs. Align mathematical baselines and relation anchors within working sequences separately from the spatial grid. Normal text/equations are transparent when unselected; selected objects get a subtle outline and visible resize affordance where applicable.

When moving or resizing a block, use an explicit selection state. Support group selection, keyboard nudging, cut/copy/paste and duplication. Do not unexpectedly push other work away or overwrite it when content expands. Allow a selected object to expand naturally; if it overlaps another object, indicate the collision and provide an explicit resolution action (move, resize, or keep overlap when intentional). Preserve previous positions and provide undo. A neighboring graph should not jump because the student typed a fraction.

Do not implement grid navigation by merely simulating a mouse click. Make positions, camera and focus explicit application state. Screen-reader focus, keyboard focus and visual selection should remain synchronized.

## 4. Interaction states and keyboard routing

Define a clear state machine: `NAVIGATION`, `MATH_EDIT`, `TEXT_EDIT`, `GRAPH_EDIT`, `DIAGRAM_EDIT` (later), `PALETTE` and `PANEL` as appropriate. Modal inputs must not leak keystrokes into the canvas. The mode indicator should be visible but not distracting.

- Navigation: arrows control world cursor or, with modifier, select nearest object in direction. Enter edits an occupied object or inserts math in blank space. Printable keys may start math at an empty cursor without extra Enter if reliable. Delete only deletes selected objects, not content in a field. Escape clears selection or closes an overlay.
- Math edit: arrow keys navigate the mathematical syntax tree, including numerators, denominators, exponents and radicals. Never intercept them for panning while focus is inside the field. Enter at an appropriate expression boundary adds a working line; do not break nested structures or composition input. Escape commits edit and returns to the grid. Tab accepts an explicit completion or visits placeholders; if neither applies, define a predictable next-field behavior. Shift+Tab reverses navigation. A user must always be able to exit a field or panel using keyboard.
- Text edit: normal text-editing conventions, including selection and native shortcuts. Math insertion should be accessible without switching applications.
- Graph edit: typed expression list and graph properties; tab and arrow navigation for controls. Escape returns to the owning object/canvas.
- Palette: opening preserves prior state/cursor. Typing filters results, up/down selects, Enter runs, Escape dismisses. Slash commands only trigger in navigation/appropriate text context, never steal the division slash inside a mathfield.

### Proposed default shortcuts (resolve actual platform conflicts and existing shortcuts)

| Action | Windows/Linux | Behavior |
|---|---|---|
| Move placement cursor | Arrows (navigation) | World grid movement |
| Jump to nearest object | Ctrl+Arrow (navigation) | Directional spatial selection |
| Fine movement | Shift+Arrow (navigation, no selection) | One fine grid unit; selection uses explicit selection mode |
| Start/edit math | Enter | At grid cursor |
| Continue working | Enter (working edit) | New aligned line according to working mode |
| Duplicate current line | Shift+Enter (working edit) | Editable copy; never evaluates it |
| Separate object below | Ctrl+Enter | Explicit new object, not another relation line |
| Separate object right | Ctrl+Shift+Enter | Uses measured bounds and spacing |
| Return to canvas | Esc | Restore placement/selection context |
| Move selected object | Alt+Arrow | Snap-grid nudge |
| Resize selected graph/table | Alt+Shift+Arrow | Grid-size adjustment |
| Command palette | Ctrl+K | Search actions |
| New graph | Ctrl+G | Insert graph at cursor |
| New text/table/diagram | Palette | Optional dedicated configurable shortcuts |
| Box answer | Palette | Optional keybinding; no conflict with bold |
| Keyboard help | Ctrl+/ | Searchable shortcuts |
| Undo/redo | Ctrl+Z / Ctrl+Shift+Z | Appropriate history scope |
| Save | Ctrl+S | Flush local persistence |

Provide macOS equivalents and allow conflicts to be resolved rather than hard-code unsafe global shortcuts. Do not create dozens of required shortcuts; use discoverable palette actions. Verify keyboard shortcuts with actual focused mathfields and platform conventions, including IME/composition events, repeated key presses and undo/redo.

## 5. Desmos-inspired math typing: highest priority

Use Desmos calculator's interaction behavior as the primary reference for typing, not its appearance or proprietary internals. Test its publicly documented shortcuts and build a structurally editable mathfield experience. Prefer MathLive if the existing repository does not already have a viable editor. Do not substitute KaTeX alone: a display-only renderer does not solve interactive editing. Do not force raw LaTeX entry. LaTeX import/export is a useful interchange format behind the scenes.

Typing `x^2` creates a superscript with editable structure; typing `/` in a suitable expression creates a fraction with the appropriate numerator and denominator; `sqrt` creates a radical; `sin`, `cos`, `tan`, `log`, `ln`, `pi`, `theta`, `infty` and common inequalities render correctly. Parentheses should auto-pair where appropriate without generating duplicate brackets. Allow Greek letters, signed values, absolute value, subscripts, scientific notation, inverse and reciprocal trig functions, and nested fractions. Support `arcsin(x)` or a discoverable inverse-sine shortcut; do not confuse inverse sine with reciprocal sine. Keep ambiguous input explicit; do not silently reinterpret `sin x^2` as `(sin x)^2`.

Use structural cursor navigation rather than parsing and replacing the entire text after every keystroke. The cursor must be able to leave an exponent or fraction with Right Arrow, reach a numerator/denominator using arrow keys, select nested structures, delete tokens predictably, and preserve content on focus changes. Handle negative signs, grouping, paste, Unicode, exact fractions, undo, incomplete expressions and malformed input gracefully. The editor should accept incomplete work without errors during composition. Syntax mistakes in an equation must not block ordinary handwritten-style working.

The subject pack may change autocomplete ranking and pinned symbols but must never limit mathematical validity. Text inputs must remain ordinary text; only convert inline shortcuts inside math contexts. Do not pop a virtual keyboard on a standard laptop. Keep optional autocomplete small and nonintrusive; accept explicitly with Tab and let the user dismiss it. Core notation should work immediately even when the library panel is hidden.

## 6. Continuous working: distinguish equalities from equation transformations

Create a first-class `WorkingSequence` object with editable lines, a user-controlled relation alignment column, optional reason text, and an optional final-answer annotation. Do not merely insert a formatted screenshot of LaTeX. The same mathfield experience applies to each line. Measure the left/right pieces around the relation anchor so the relation symbols align vertically, even when a fraction or radical increases line height. Line height must grow to avoid clipping or overlap; subsequent lines reflow within this sequence only.

Support at least two working modes:

1. **Expression/identity chain:** e.g. `LHS = (1-cos²x)/sin x`, then `= sin²x/sin x`, then `= sin x`, then `= RHS`. Enter continues with an aligned relation marker and a blank editable expression. User can choose `=`, `≈`, `≤`, `≥`, `⇒` or another appropriate relation. Never silently assert a new equality the student did not enter.
2. **Equation solving:** e.g. `2x + 4 = 10`, then `2x = 6`, then `x = 3`. Enter creates a new full equation row with a common relation alignment anchor. It must not append an extra leading equals sign to a full equation. Duplicate-line action copies the prior row and permits manual changes.

When starting a sequence, provide a lightweight command or mode choice, not an intrusive dialog for every line. If auto-detecting mode from input, make it reversible. Only the intended top-level relation is used for alignment; a relation inside a nested structure does not become the anchor. Allow an unaligned standalone row or note if needed. Maintain exact mathematical content while moving/repositioning lines. Preserve arbitrary manual steps, even incorrect ones.

Provide keyboard-selectable operations for adding a reason beside a row, boxing an answer, marking restrictions, inserting blank lines and crossing out a selected factor (later if needed). Selecting/cancelling factors is visual markup, not an automatic simplification. Optional verification later must be clearly separate and never replace entered work. Preserve focus and cursor when moving between adjacent lines.

## 7. Subject packs and library

Each page remembers its own default subject and customized library. Packs are configuration data, not different editors. Support General, Algebra, Advanced Functions, Trigonometry, Calculus and Vectors as initial categories, with Statistics, Linear Algebra and Physics available later. Build General and Trigonometry fully first; do not display nonfunctional controls as if they work.

A pack defines ID/name, pinned functions, symbols, autocomplete ranking, preferred graph settings, angle-mode default, available templates and reference entries. Example: Trigonometry pins sin/cos/tan, csc/sec/cot, inverse trig, π, θ and degree symbols, with radian graphs and unit-circle references. Calculus prioritizes limits, derivative and integral templates. The user can add any symbol or function from a searchable global library, unpin defaults, create custom reusable snippets and reset the pack. Switching one page's pack must not affect any other page or change existing equations. Store a separate explicit per-page angle setting (radians/degrees) and use it consistently for graph evaluation.

Reference entries should be concise and optional; do not automatically reveal solutions to the current exercise. Inserting a template creates editable content at the grid cursor. The library is useful even with the mouse, but keyboard access via palette/search is mandatory.

## 8. Canvas objects and graphing

Object types in priority order: standalone math; working sequence; plain/rich text; graph; table; answer/markup; basic diagram; references and imported worksheet/image later. Objects are semantic, independently editable and serialized; never flatten them into a single screenshot. The canvas is not itself automatically a Cartesian coordinate system: a graph is an explicit embedded mathematical object with its own axes/units, distinct from the notebook layout grid.

### Graph object — first graph milestone

Insert via Ctrl+G or palette at the current grid cursor, using a sensible default size. A compact editor allows typing functions with the same mathfield. Plot one or more supported real-valued expressions, change range, labels and tick spacing, toggle grid/axes, choose radians/degrees as appropriate, and place points with exact typed coordinates. A trig preset supports π-based axis ticks and labels. Graphs update when a valid expression is committed/edited; handle incomplete or invalid expressions without crashes. Use deterministic mathematical evaluation and avoid connecting across poles, discontinuities or invalid intervals. Clip curves to the plot bounds. Show selected graph property controls in the right panel, not giant permanently visible calculator controls. Graphs must persist and export accurately.

### Manual sketch mode — distinct from automatic plotting

Students must often sketch a function as part of their assessment. Provide an explicit manual graph mode with a blank Cartesian plane. Keyboard-based actions create points, open/closed circles, straight segments, asymptotes, arrows and labels; choose exact coordinates by typing or keyboard movement. Curves can be constructed from ordered user-entered points or segments with clear interpolation rules. Never silently plot the known equation in manual mode. Label sketches as user-constructed rather than numerically evaluated. Let the student change axis range and scale. Manual mode is a separate later milestone, but the data model must accommodate both plot and sketch objects.

### Tables and diagrams

Table objects support typed headings and values, Tab/Shift+Tab cell navigation and adding rows/columns. Consider sign charts later. Diagrams use semantic points, segments, vectors, circles, triangle presets, labels and angle markers. Build basic coordinate/command construction before advanced geometry constraint solving. A right triangle, unit circle or vector diagram must eventually be creatable without a trackpad. Do not pretend advanced diagram functionality exists before implementing it.

## 9. Notebook navigation, local storage and export

Provide notebooks/folders/pages with searchable titles, create/rename/delete/duplicate actions and keyboard tree navigation. Open tabs and remember last selected page. Each page stores its objects, custom pack/library, angle setting, camera and last placement cursor. Start with a small deterministic sample notebook and allow an empty page; never overwrite a user's existing notebook with demo content. A useful onboarding demo is a trig practice page with a proof, equation and plot, plus concise keyboard hints. Do not show a tutorial overlay at every launch.

Use versioned local document files or the existing storage approach if reliable. Save on changes with debounce plus explicit flush, maintain a recoverable previous version, and handle startup recovery and corrupt files without silently destroying data. In Electron, use a narrow preload bridge and validated IPC for file operations; use context isolation, sandboxing where appropriate, no renderer Node integration and no execution of arbitrary document content. Treat imported files as untrusted. Document storage location, schema version and migration approach. Do not expose credentials or send notebook contents to a server. No login, sync or network dependency in the core app.

PDF/export: provide a selected region or content-bounds export with sensible margins and A4/Letter options. Hide focus rings, cursors, library and navigation chrome. Preserve legible math and graph proportions; ideally export vector text/graphics where feasible. Offer an optional grid and page scaling controls. For infinite canvases, never export an unbounded area; choose content bounds, current view or an explicit region. PDF/export is a milestone after editor and persistence work reliably.

## 10. Suggested data model and architecture boundaries

Adapt to existing types if present. Use stable IDs, schema versioning and discriminated unions. Do not couple world layout to screen pixels or MathLive's transient DOM state.

```ts
type GridPoint = { gx: number; gy: number };
type Camera = { x: number; y: number; zoom: number };
type MathObject = { id: string; type: 'math'; origin: GridPoint; latex: string };
type WorkingLine = { id: string; lhs?: string; relation?: string; rhs: string; reason?: string };
type WorkingObject = { id: string; type: 'working'; origin: GridPoint; mode: 'chain' | 'equation'; lines: WorkingLine[] };
type GraphObject = { id: string; type: 'graph'; origin: GridPoint; widthCells: number; heightCells: number; mode: 'plot' | 'sketch'; /* typed expressions, axes, points, segments */ };
```

Represent annotations and optional fields explicitly; validate on load. The left side in an equation row is optional only when appropriate to that mode. Do not store an internal mathematical structure solely as a string if the chosen editor already exposes a safer canonical form; store stable serialized content plus any necessary metadata. Provide boundaries for canvas/camera, input controller, math editor adapter, object model, notebook store, history, library registry, graph adapter and export. Use a unified history model for committed edits and object actions, with clear handling of mathfield-native undo to avoid duplicate undo events. Keep typing fast; do not re-render the entire notebook on every keystroke. Cull offscreen objects without losing edits. Document the actual implementation rather than pretending the example type is complete.

## 11. What NOT to build yet

Do not add accounts, subscriptions, payment, cloud sync, multiplayer collaboration, plugin marketplace, AI tutoring, AI solving, camera/handwriting recognition, advanced symbolic CAS, sophisticated constraint geometry, physics field simulations or full university mathematics before the core workflow is validated. Do not create buttons for unimplemented features that silently do nothing. Use an honest disabled state or leave them out. Do not insert generic dashboard charts, streaks, gamification or marketing copy. The core app is the grid and math editor.

## 12. Technology recommendations (verify existing stack and versions first)

If starting from scratch, consider Electron + Vite + React + TypeScript, with MathLive for structural math editing, a small state store (e.g. Zustand) or suitable existing architecture, CSS/SVG/DOM for the spatial canvas, and a graph adapter using JSXGraph or another suitable licensed engine. Cortex Compute Engine can be evaluated for expression parsing/evaluation; avoid unnecessary dependency overlap. Use local JSON for an early notebook prototype or a more suitable existing database if justified. Use accessible icons such as Lucide only where they fit the design; do not replace accepted icons arbitrarily.

Use pinned compatible dependencies, existing package-manager conventions, TypeScript types, unit tests (e.g. Vitest), and real keyboard E2E tests (e.g. Playwright/Electron as appropriate). Verify API availability and licenses before relying on a library; do not embed proprietary Desmos source or require a licensed Desmos API as the foundation. Use official documentation in `REFERENCES.md`. Prefer a real math editor adapter instead of reimplementing cursor mathematics from scratch. If a library does not behave correctly for a key requirement, build a minimal tested adapter or choose another viable library rather than creating brittle global key hacks.

## 13. Implementation milestones and stop/go gates

**Milestone A — keyboard and equation spike.** One real grid page, visible world cursor, keyboard navigation across blank space, enter/edit math at any coordinate, escape back to canvas, relation-aligned working, structural math entry and reliable undo. Demo nested fraction, exponent, sine and Greek letter; verify no trackpad. This is the main risk. Do not spend the milestone polishing account/settings screens. If math input is unreliable, fix it before adding more features.

**Milestone B — usable notebook.** Multiple pages, local save/recovery, duplicate/edit/move/select objects, text blocks, command palette, functional General and Trig subject packs, collapsible sidebars and polished focus/navigation states. Preserve user data. Reopen notebook and validate camera/pack restoration.

**Milestone C — graphs and export.** Embedded automatically plotted Cartesian graphs, range/tick controls, points, radian graphs, basic tables and printable export. Graph editing remains keyboard accessible. Test discontinuities and angle mode.

**Milestone D — sketching and diagram construction.** Manual plot sketches and semantic point/line/angle/vector tools. Advanced packs, custom snippets and optional expanded markup. Keep automatic plotting visibly separate from manual graph construction.

Only start later milestones once the preceding gates are met, unless a tiny supporting change is needed. If existing code has already passed a gate, verify with evidence and move on. Do not claim all phases have been completed because placeholders were rendered.

## 14. Acceptance tests — required evidence

Test the actual app, not just isolated functions. Add automated regressions for focus routing, spatial coordinates, serialization, history, math typing and graph evaluation. A keyboard-only test should dispatch genuine keyboard events instead of bypassing the editor by directly assigning LaTeX or state. Capture screenshots at the specified laptop sizes after implementing relevant UI.

- Starting from blank canvas, place one equation, press Escape, move right through blank space and create another equation; place a note above or below. All placements snap and survive zoom/pan/reopen. Negative coordinates work.
- Type `x^2`, a nested fraction, `sqrt`, `pi`, `theta`, `sin`, `log`, `>=`; use arrow keys to exit exponents/fractions and edit inside them. No mouse, no raw LaTeX necessary, no caret loss. Verify actual structural content, not merely visible text.
- In a chain, type `LHS = (1-cos^2(x))/sin(x)`, continue to `= sin^2(x)/sin(x)`, `= sin(x)`, `= RHS`; verify relation alignment and no clipped lines. This example assumes sin(x) ≠ 0, so allow adding the restriction manually.
- Solve `2x+4=10` → `2x=6` → `x=3` in equation mode. The second and third rows are full equations, not invalid leading-equality chains. Duplicate a row and change a single term.
- Edit a tall fraction and confirm the neighboring object stays in place, collisions are handled explicitly and undo is correct. Move an object with keyboard and reverse with undo. Verify text/math selection, delete and clipboard are context-sensitive.
- Insert a graph of `y=sin(x)` using keyboard, set range `[0,2π]`, π/2 ticks, and label a point at `(π/2,1)`. Verify period and range; use degrees explicitly only if the graph convention and labels are consistent. Add a graph of `1/x` and verify no spurious vertical segment joins the branches at zero.
- Change Trig page library, add a custom function, switch to a different page and confirm isolation. Hide both sidebars and repeat core workflows with palette/keyboard.
- Close/reopen, check mathematical working, object positions, graph data, custom pack and last camera. Simulate a failed or interrupted save and verify safe recovery.
- Test 1366×768 and 1920×1080, at different zooms, with a dense page, including keyboard focus and contrast. Aim for responsive input and smooth movement; measure performance on available test hardware rather than claiming a guaranteed frame rate.
- Export a reasonable region to a clean PDF after export milestone; math/graphs remain legible, with no UI chrome or accidental clipping.

## 15. Delivery expectations

At the end of each implementation pass, provide a short summary of actual changes, key files, commands used, test results (including failures/skips), screenshots or saved paths for relevant UI evidence, known limitations and the next concrete milestone. Keep the repo runnable and document how to launch it using the actual package scripts. Do not claim a screenshot is a live product if it is a concept. Do not claim the full proposal is implemented if it is not. Do not perform destructive Git operations or remove user data. If an existing project has design inconsistencies with the concept, preserve approved user choices and explicitly explain tradeoffs.

**The ultimate requirement:** the user should be able to navigate the entire math notebook, construct mathematical notation naturally, organize work spatially and show their own solutions without touching the trackpad. Judge every implementation decision against that requirement.
