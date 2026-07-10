# Task 32 — Initial Hands-On Feedback

The first round of fixes from actually using the GUI in anger. A
grab-bag of concrete, independently-shippable items — each lands with a
test or a documented manual repro. Not a feature; the theme is "things
that felt wrong the first time a real user drove the tool."

## Items

### 1. Persistent BLF channel↔bus mapping

Loading a BLF assigns its channels to project buses (the ordered
project bus list maps 1:1 to BLF channel numbers — channel `N` ↔
`project.buses[N]`; see [`../../CLAUDE.md`](../../CLAUDE.md) § File
formats). That assignment is lost on reload: reopening the same BLF
makes the user re-map every time. Persist it so a reloaded BLF keeps
its channel→bus mapping.

**Design question — where it rides.** No sidecar files
([ADR 0010](../../docs/adr/0010-no-sidecar-files.md)). Either
- carry the mapping inside the BLF via its own extension mechanism
  (a `GLOBAL_MARKER`/metadata record), or
- store it in the project file keyed by BLF identity (path/hash).

Decide the contract before implementing; the ADR 0010 rule points at
"inside the file" but the mapping is arguably project-relevant rather
than file-intrinsic. Resolve this first.

### 2. Trace-view inline signals rework

The trace view's expanded-row decoded signals should render as inline
lines under the message row, replacing today's expand-to-show grid —
the trace-side counterpart to "signals are first-class." (Moved here
from Task 20; the signal-*view* panel stays in Task 20.) Treat the
current display as needing rework, not just a port.

### 3. Consistent time-label format across trace and plot

The relative-time label is formatted differently in the trace view and
the plot view. Both derive time through the shared `useTrace` timing
model ([ADR 0024](../../docs/adr/0024-trace-like-view-timing.md)); the
*rendering* diverges. Unify the format (one shared formatter) so a
timestamp reads identically in both surfaces.

### 4. Plot cursor values across all plot areas

A plot panel stacks multiple filter-defined plot areas
([ADR 0020](../../docs/adr/0020-filter-defined-plot-areas.md)). The
cursor should display each series' value in *every* plot area it
crosses, not just the area under the pointer — one shared x-cursor,
per-area value readouts.

### 5. Native window controls; fix macOS maximize

Prefer native OS window controls over the current custom chrome. In
particular, maximize/zoom on macOS does not behave correctly today.
Switch to native decorations and verify minimize / maximize (zoom) /
close on each supported OS.

## Exit criteria

- A reloaded BLF restores its channel↔bus mapping; the storage
  location is decided (per the design question) and documented; covered
  by a test.
- Trace-row expanded signals render as inline lines under the row (grid
  removed); covered by a frontend test.
- Trace and plot render the same relative-time string for the same
  timestamp; one shared formatter, covered by a test.
- The plot cursor shows per-series values in all stacked plot areas.
- Native window controls are in use; macOS maximize/zoom works, with a
  documented manual repro per OS.
