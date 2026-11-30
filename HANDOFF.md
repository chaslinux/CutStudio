
# CutStudio Development Handoff

## 1. Project Overview

CutStudio is a Python desktop vector design application built
using PySide6 and Qt 6.

Its primary purpose is vector design and preparation for vinyl
cutting, plotters, and other fabrication workflows.

Primary development environment:
- Linux Mint.
- Python 3.12.
- PySide6 / Qt 6.
- pytest.

Repository:

    ~/Code/CutStudio

GitHub:

    https://github.com/chaslinux/CutStudio

## 2. Starting Development

Activate the virtual environment:

    source .venv/bin/activate

Start the application:

    python -m cutstudio.main

Run automated tests:

    python -m pytest -q

Inspect repository status:

    git status --short

Review recent commits:

    git log -5 --oneline

## 3. Current Application Status

CutStudio has an established document model, Qt-based
canvas, and modular application interface.

Implemented functionality includes:

- Document and layer management.
- Rectangle, ellipse, and text objects.
- Object selection and multi-selection.
- Object movement, resizing, and rotation.
- Aspect-ratio constrained resizing.
- Object duplication and deletion.
- Copy, Cut, and Paste.
- Object alignment and distribution.
- Rotation-aware equal-gap distribution.
- Ctrl+A select all canvas objects.
- Undo and Redo.
- Configurable cutting mat dimensions.
- Configurable grid and geometric snapping.
- Canvas zoom and panning.
- Horizontal and vertical measurement rulers.
- Object properties editing.
- Native project saving and loading.
- Project validation and backward compatibility.
- Unsaved-change protection.

Latest reported test result:

    169 passed in 1.93s

Latest reported commit:

    8014043 Update HANDOFF and ROADMAP to reflect alignment changes.

These are historical observations. Always verify the current
repository state and test results before relying on them.

## 4. Development Priorities

Consult `ROADMAP.md` for the complete development plan.

Current outstanding areas include:

### Object Editing
- Grouping and ungrouping.
- Improved multi-object manipulation.
- Additional vector object types.
- Improved text editing.

### Properties and Layers
- Fill and stroke colour editing.
- Stroke width editing.
- Font selection and font size editing.
- Layer creation, deletion, and reordering.
- Improved multi-selection property editing.

### Canvas
- Complete manual verification of grid and snapping.
- Object-to-object snapping.
- Alignment guides.
- Rendering performance improvements.

### Document Management
- Autosave.
- Crash recovery.
- Recent project list.
- Improved project recovery.

### Future Development
- SVG import and export.
- PDF and PNG export.
- Path and node editing.
- Boolean vector operations.
- Cutting machine integration.

Priorities may change as development progresses.

## 5. Important Architectural Principles

- The document model is authoritative.
- Qt graphics items are visual representations of document objects.
- Keep core document functionality independent of Qt wherever
  practical.
- Maintain separation between document dimensions and physical
  cutting mat dimensions.
- Store physical measurements consistently in millimetres.
- Preserve object geometry during transformations.
- Account for rotation in geometric operations.
- Keep graphics items synchronized with document objects.
- Integrate editing operations with Undo and Redo.
- Maintain unique object identifiers.
- Preserve cross-platform compatibility.

See `ARCHITECTURE.md` for detailed technical information.

## 6. Development and Testing Policy

Development must proceed incrementally.

For significant changes:

1. Inspect the existing implementation.
2. Identify affected modules and dependencies.
3. Implement the smallest appropriate change.
4. Add automated regression tests.
5. Run the complete test suite.
6. Perform manual GUI verification where appropriate.
7. Review changes before committing.

Run:

    python -m pytest -q

Check:

    git diff --check

New tests should cover normal operation, boundary conditions,
invalid input, and relevant Undo/Redo behaviour.

Do not remove or weaken existing tests to accommodate
a new implementation.

Do not commit changes with failing tests.

## 7. Git Practices

Before development:

    git status --short
    git log -5 --oneline

Before committing:

    python -m pytest -q
    git diff --check
    git diff
    git status --short

Use descriptive commit messages.

Do not overwrite unrelated user changes.

Do not discard uncommitted work without explicit permission.

Never assume the working tree is clean.

## 8. Documentation Policy

Maintain three principal documents:

### HANDOFF.md

Concise starting point for future development sessions.

Contains current development context and essential instructions.

### ARCHITECTURE.md

Authoritative description of the actual application architecture,
module responsibilities, data flow, and design constraints.

### ROADMAP.md

Development phases, completed milestones, outstanding work,
and future priorities.

Avoid duplicating detailed technical explanations or historical
implementation notes between these documents.

Document implemented functionality accurately. Clearly distinguish
implemented, manually verified, and planned functionality.

## 9. Starting a New Development Session

At the beginning of each session:

1. Read `HANDOFF.md`.
2. Inspect `git status --short`.
3. Review recent commits.
4. Consult `ARCHITECTURE.md` when examining implementation details.
5. Consult `ROADMAP.md` when selecting development work.
6. Inspect actual source code before proposing changes.

Never assume that previous session information remains current.
