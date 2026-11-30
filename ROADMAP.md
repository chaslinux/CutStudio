
# CutStudio Development Roadmap

Last updated: November 30, 2026

## 1. Project Vision

CutStudio is a cross-platform desktop vector design and
vinyl cutting application built using Python, PySide6,
and Qt 6.

The objective is to provide an accessible and reliable
vector design environment for:

- Vinyl cutting.
- Plotter workflows.
- Physical design and layout.
- Vector illustration.
- Multiple cutting machines.
- Standard vector file formats.

The application should support accurate physical
measurements, predictable object manipulation,
reliable document management, and extensible
machine integration.

### 1.1 Core Principles

Development should follow these principles:

- Cross-platform compatibility.
- Modular application architecture.
- Accurate physical measurements.
- Reliable document persistence.
- Non-destructive editing where practical.
- Open vector file formats.
- Predictable object positioning and geometry.
- Comprehensive automated testing.
- Extensible cutting machine support.
- Separation of document editing and machine-specific
  functionality.

### 1.2 Intended Application Direction

CutStudio is intended to become a vector design and
fabrication application rather than a general-purpose
raster graphics editor.

Development should prioritize:

- Creating and editing vector designs.
- Precise object positioning and sizing.
- Multi-object editing.
- Layer management.
- Accurate physical document dimensions.
- Preparing designs for vinyl cutting.
- Importing and exporting standard vector formats.
- Preparing designs for specific cutting machines.

The physical cutting mat, document dimensions, and
machine-specific usable cutting area must remain
independent concepts.

## 2. Current Development Status

CutStudio has progressed beyond its initial prototype.

The application currently provides:

- Modular Python and PySide6 application architecture.
- Core document and layer management.
- Rectangle, ellipse, and text objects.
- Physical measurement and cutting mat configuration.
- Qt graphics-based canvas.
- Object selection and manipulation.
- Alignment and distribution operations.
- Rotation-aware equal-gap distribution.
- Configurable grid and geometric snapping.
- Canvas zoom, navigation, and measurement rulers.
- Clipboard operations and Select All (Ctrl+A).
- Document snapshot-based Undo and Redo.
- Native project saving and loading.
- Project validation and backward compatibility.

### 2.1 Latest Automated Test Results

Latest reported result: 169 passed.

Verification date: November 30, 2026.

Reported execution time: 1.93 seconds.

Command:

    python -m pytest -q

These results must be reconfirmed against the current
working tree before subsequent development changes.

### 2.2 Verification Requirements

Automated tests do not replace manual GUI verification.

Continue verifying:

- Canvas interaction and navigation.
- Grid appearance and snapping.
- Rotated object manipulation.
- Alignment and distribution.
- Keyboard shortcuts and selection.
- Undo and Redo behaviour.
- Project persistence and recovery.

A feature should only be considered complete after
appropriate implementation and verification.

## 3. Development Phases

Development should proceed incrementally.

Completed functionality is marked `[x]`.

Outstanding functionality is marked `[ ]`.

A feature should only be marked complete after
implementation and appropriate verification.

### 3.1 Phase 1: Foundation and Architecture

Status: Substantially Complete

Implemented:

- [x] Establish Python virtual environment.
- [x] Install PySide6.
- [x] Create application entry point.
- [x] Implement main application window.
- [x] Implement menu bar and toolbar.
- [x] Implement drawing tools.
- [x] Implement properties and layers panels.
- [x] Establish core document architecture.
- [x] Implement document model.
- [x] Implement layer model.
- [x] Implement vector object model.
- [x] Implement physical measurement conversions.
- [x] Implement cutting mat configuration.
- [x] Implement graphics-based canvas.
- [x] Establish automated test suite.

Outstanding:

- [ ] Establish reproducible cross-platform Qt configuration.
- [ ] Document complete installation requirements.
- [ ] Implement automated application startup tests.
- [ ] Verify installation and startup on Windows.
- [ ] Verify installation and startup on macOS.
- [ ] Establish documented release and packaging procedures.

### 3.2 Phase 2: Canvas and Navigation

Status: Substantially Complete

Implemented:

- [x] Cutting mat display.
- [x] Configurable cutting mat dimensions.
- [x] Built-in cutting mat presets.
- [x] Custom cutting mat dimensions.
- [x] Grid display.
- [x] Configurable grid spacing.
- [x] Grid spacing presets.
- [x] Grid spacing in inches and millimetres.
- [x] Configurable major grid intervals.
- [x] Differentiated major and minor grid lines.
- [x] Independent grid visibility control.
- [x] Grid snapping.
- [x] Stroke-independent geometric snapping.
- [x] Grid-aligned object resizing.
- [x] Multi-object group snapping.
- [x] Preservation of relative positions during group snapping.
- [x] Ctrl + mouse wheel zoom.
- [x] Dedicated Zoom In and Zoom Out controls.
- [x] Zoom to Fit.
- [x] Middle-mouse-button canvas panning.
- [x] Permanent zoom percentage display.
- [x] Permanent cutting mat dimension display.
- [x] Horizontal measurement ruler.
- [x] Vertical measurement ruler.
- [x] Ruler synchronization with scrolling and zoom.
- [x] Cutting mat configuration persistence.

Outstanding:

- [ ] Complete manual verification of grid appearance.
- [ ] Verify grid visibility at different zoom levels.
- [ ] Verify grid spacing accuracy.
- [ ] Verify major and minor grid line contrast.
- [ ] Verify individual object snapping.
- [ ] Verify multi-object group snapping.
- [ ] Verify snapping with rotated objects.
- [ ] Verify resizing with snapping enabled.
- [ ] Implement object-to-object snapping.
- [ ] Implement alignment guides.
- [ ] Improve canvas rendering performance.
- [ ] Further improve canvas navigation usability.

Current default grid configuration:

- Grid spacing: 6.35 mm (1/4 inch).
- Major interval: 4 minor divisions.
- Major line spacing: 25.4 mm (1 inch).
- Grid visibility: enabled.
- Snap to Grid: disabled.

Grid visibility and snapping are independent settings.

#### Canvas Navigation Requirements

Future navigation improvements must preserve:

- Accurate physical measurements.
- Consistent zoom behaviour.
- Ruler alignment.
- Predictable panning.
- Correct scene dimensions.
- Reliable behaviour across different window sizes.

### 3.3 Phase 3: Object Editing

Status: In Progress

Implemented:

- [x] Rectangle objects.
- [x] Ellipse objects.
- [x] Text objects.
- [x] Exact 25.0 x 25.0 mm default rectangle dimensions.
- [x] Exact 25.0 x 25.0 mm default ellipse dimensions.
- [x] Object selection.
- [x] Multi-selection.
- [x] Rubber-band selection.
- [x] Object movement.
- [x] Eight resize handles.
- [x] Resizing after object rotation.
- [x] Opposite-edge resize anchoring.
- [x] Opposite-corner resize anchoring.
- [x] Shift-based aspect-ratio locking.
- [x] Aspect-ratio locking with all eight resize handles.
- [x] Object rotation.
- [x] Rotation handle.
- [x] Rotation handle connector.
- [x] Improved rotation handle hit detection.
- [x] Stable rotation handle positioning.
- [x] Shift-based rotation snapping.
- [x] Rotation snapping in 15-degree increments.
- [x] Object duplication.
- [x] Ctrl+D duplication shortcut.
- [x] Object deletion.
- [x] Unique object identifiers.
- [x] Object validation.
- [x] Object alignment.
- [x] Object distribution.
- [x] Rotation-aware equal-gap distribution.
- [x] Ctrl+A Select All.
- [x] Copy.
- [x] Cut.
- [x] Paste.
- [x] Undo and Redo.
- [x] Document snapshot history.
- [x] History operation limits.
- [x] Redo-branch invalidation.
- [x] Document state restoration.
- [x] Layer visibility and locking restoration.
- [x] Object identifier preservation during restoration.
- [x] Selection restoration where objects still exist.
- [x] Graphics synchronization following restoration.

Outstanding:

- [ ] Implement grouping and ungrouping.
- [ ] Improve multi-object manipulation.
- [ ] Improve selection feedback.
- [ ] Improve text editing.
- [ ] Implement additional vector object types.
- [ ] Improve geometry consistency across zoom levels.
- [ ] Implement advanced object transformation workflows.

#### Multi-Object Editing

Future multi-object editing should preserve:

- Individual object dimensions.
- Individual object rotations.
- Relative object positions where appropriate.
- Unique object identifiers.
- Layer assignments.
- Undo and Redo behaviour.

Grouping and ungrouping should integrate with
the existing document and history architecture.

Alignment and distribution must produce predictable
geometric results, including for rotated objects.

#### Clipboard Operations

Current clipboard functionality:

- Copy selected objects.
- Cut selected objects.
- Paste copied objects.
- Support multiple selected objects.
- Generate new identifiers for pasted objects.
- Insert pasted objects into the active layer.
- Offset pasted objects by 5 mm in X and Y.
- Reject paste operations on locked layers.
- Support Undo and Redo.
- Maintain independent clipboard snapshots.

The clipboard currently exists in application memory.

Outstanding:

- [ ] Consider operating system clipboard integration.
- [ ] Improve clipboard interoperability.

### 3.4 Phase 4: Properties and Layers

Status: Partially Complete

Implemented:

- [x] Display selected object type.
- [x] X position editing.
- [x] Y position editing.
- [x] Width editing.
- [x] Height editing.
- [x] Rotation editing.
- [x] Display measurements in millimetres and degrees.
- [x] Synchronize properties with canvas geometry.
- [x] Layer selection.
- [x] Multiple layers.
- [x] Layer visibility.
- [x] Layer locking.
- [x] Prevent movement of objects on locked layers.
- [x] Prevent editing objects on locked layers.
- [x] Prevent drawing on locked layers.
- [x] Protect locked-layer objects during duplication and deletion.
- [x] Preserve layer visibility when duplicating objects.
- [x] Support layer visibility and locking through Undo and Redo.
- [x] Refresh properties following document restoration.

Outstanding:

- [ ] Implement fill colour editing.
- [ ] Implement stroke colour editing.
- [ ] Implement stroke width editing.
- [ ] Implement font selection.
- [ ] Implement font size editing.
- [ ] Implement layer creation.
- [ ] Implement layer deletion.
- [ ] Implement layer reordering.
- [ ] Improve layer management interface.
- [ ] Improve multi-selection property editing.
- [ ] Improve property panel usability.
- [ ] Implement appropriate property validation and constraints.

Future property editing must maintain synchronization
between the document model, canvas representation,
and Undo/Redo history.

### 3.5 Phase 5: Document Management

Status: Substantially Complete

Implemented:

- [x] Document creation and management.
- [x] Native JSON-based project format.
- [x] Project saving and loading.
- [x] Project structure validation.
- [x] Project version checking.
- [x] Document modification tracking.
- [x] Unsaved-change protection.
- [x] Save, Discard, and Cancel handling.
- [x] Application-close confirmation.
- [x] Undo and Redo history.
- [x] Cutting mat configuration persistence.
- [x] Backward compatibility for older project files.
- [x] Duplicate layer and object identifier detection.
- [x] Strict validation of layer visibility and locking.
- [x] Non-finite dimension rejection.
- [x] Project persistence regression tests.

Outstanding:

- [ ] Implement autosave.
- [ ] Implement crash recovery.
- [ ] Implement recent project management.
- [ ] Improve recovery from interrupted saves.
- [ ] Consider project format migration support.
- [ ] Expand project compatibility testing.

Future project format changes must preserve backward
compatibility wherever practical and include regression tests.

Document persistence must maintain object geometry,
physical measurements, layer information, and cutting mat
configuration.

## 4. File Import and Export

Status: Planned

File import and export are essential capabilities for
interoperability with established vector design applications
and cutting machine workflows.

### 4.1 SVG Support

SVG is the primary planned interchange format.

- [ ] Implement SVG import.
- [ ] Implement SVG export.
- [ ] Preserve physical dimensions.
- [ ] Preserve object positions and rotations.
- [ ] Preserve supported vector geometry.
- [ ] Preserve fill and stroke properties where supported.
- [ ] Preserve layers where supported.
- [ ] Handle unsupported SVG elements appropriately.
- [ ] Test compatibility with external vector applications.
- [ ] Verify compatibility with Brother ScanNCut workflows.

### 4.2 PDF Support

- [ ] Implement PDF export.
- [ ] Preserve physical page dimensions.
- [ ] Preserve vector geometry where possible.
- [ ] Verify output using external PDF applications.
- [ ] Investigate PDF import where practical.

### 4.3 PNG Support

- [ ] Implement PNG export.
- [ ] Support configurable output resolution.
- [ ] Support transparent backgrounds.
- [ ] Preserve intended physical output dimensions.

### 4.4 Import and Export Reliability

Import and export functionality must include:

- Input validation.
- Appropriate error reporting.
- Physical dimension verification.
- Geometry preservation testing.
- Compatibility testing.
- Protection against malformed files.

SVG support should take priority over additional formats.

Import and export operations should work with the core
document model rather than depending directly on Qt
graphics scene objects.

## 5. Cutting Machine Integration

Status: Planned

The long-term objective is to support multiple cutting machines
through an extensible machine integration architecture.

Machine-specific functionality must remain separate from
general vector document editing.

### 5.1 Machine Integration Architecture

- [ ] Research supported machine communication protocols.
- [ ] Establish a machine communication architecture.
- [ ] Implement machine configuration profiles.
- [ ] Implement machine selection.
- [ ] Implement machine-specific settings.
- [ ] Implement cutting job preparation.
- [ ] Implement cutting previews.
- [ ] Implement supported cutter communication.
- [ ] Implement job status reporting.
- [ ] Implement connection error handling.
- [ ] Implement machine-specific usable cutting areas.
- [ ] Test with physical cutting machines.

### 5.2 Brother ScanNCut SDX125

The Brother ScanNCut SDX125 is an important target for
future machine compatibility.

Development objectives:

- [ ] Research SDX125 file and communication workflows.
- [ ] Implement an SDX125 machine profile.
- [ ] Support standard 12 x 12 inch mat configuration.
- [ ] Investigate optional 12 x 24 inch mat configuration.
- [ ] Distinguish physical mat dimensions from usable cutting area.
- [ ] Verify machine restrictions against manufacturer specifications.
- [ ] Verify SVG compatibility with Brother ScanNCut workflows.
- [ ] Test exported designs using actual machine workflows.
- [ ] Document supported capabilities and limitations.

Machine-specific dimensions and restrictions must be based
on verified manufacturer specifications.

Physical mat dimensions must never automatically be treated
as equivalent to usable cutting area.

### 5.3 Machine Integration Principles

- Keep machine-specific functionality separate from document editing.
- Avoid hard-coding machine restrictions into the document model.
- Support multiple machine profiles.
- Preserve document geometry when preparing cutting jobs.
- Validate machine restrictions before sending jobs.
- Provide clear feedback when designs exceed machine limits.

Physical machine testing is required before declaring
machine communication functionality complete.

## 6. Development Priorities

Development should proceed incrementally, prioritizing reliable
editing workflows and preservation of document geometry.

### 6.1 Immediate Priorities

- [ ] Complete manual verification of alignment and distribution.
- [ ] Verify rotation-aware equal-gap distribution.
- [ ] Verify Ctrl+A selection behaviour.
- [ ] Verify multi-object editing and selection behaviour.
- [ ] Continue regression testing of canvas interactions.
- [ ] Identify and address outstanding object editing issues.

### 6.2 Object Editing

- [ ] Implement grouping and ungrouping.
- [ ] Improve multi-object manipulation.
- [ ] Improve selection feedback.
- [ ] Improve text editing.
- [ ] Implement additional vector object types.
- [ ] Improve transformation consistency.

### 6.3 Properties and Layers

- [ ] Implement fill colour editing.
- [ ] Implement stroke colour editing.
- [ ] Implement stroke width editing.
- [ ] Implement font selection and font size editing.
- [ ] Implement layer creation and deletion.
- [ ] Implement layer reordering.
- [ ] Improve multi-selection property editing.
- [ ] Improve property validation.

### 6.4 Canvas

- [ ] Complete outstanding manual grid verification.
- [ ] Implement object-to-object snapping.
- [ ] Implement alignment guides.
- [ ] Improve canvas rendering performance.
- [ ] Improve navigation usability.

### 6.5 Document Management

- [ ] Implement autosave.
- [ ] Implement crash recovery.
- [ ] Implement recent project management.
- [ ] Improve project recovery and error reporting.

### 6.6 Future Development

Following improvements to the existing editing workflow,
development should prioritize:

1. SVG import and export.
2. Advanced vector geometry and path editing.
3. Improved text editing.
4. PDF and PNG export.
5. Cutting job preparation.
6. Machine profiles and cutter integration.

New functionality must preserve existing document integrity,
physical measurement accuracy, and Undo/Redo behaviour.

## 7. Important Source Files

The following files contain principal application functionality.
Inspect the actual project structure before assuming that
modules or responsibilities have not changed.

### Application

- `cutstudio/main.py` — Application entry point.
- `cutstudio/ui/main_window.py` — Main window, menus, toolbars,
  document operations, properties, layers, and application workflow.

### Core

- `cutstudio/core/document.py` — Document model.
- `cutstudio/core/objects.py` — Vector object definitions.
- `cutstudio/core/layer.py` — Layer management.
- `cutstudio/core/history.py` — Undo and Redo history.
- `cutstudio/core/project_file.py` — Project serialization and validation.
- `cutstudio/core/mat.py` — Physical cutting mat configuration.
- `cutstudio/core/units.py` — Physical measurement conversions.

### Canvas

- `cutstudio/ui/canvas/cutting_mat.py` — Canvas interaction,
  navigation, grid, snapping, and object manipulation.
- `cutstudio/ui/canvas/renderer.py` — Graphics item rendering
  and synchronization with the document model.
- `cutstudio/ui/canvas/rulers.py` — Horizontal and vertical
  measurement rulers.

### Dialogs

- `cutstudio/ui/grid_settings_dialog.py` — Grid configuration.
- `cutstudio/ui/mat_settings_dialog.py` — Cutting mat configuration.

### Tests

- `tests/` — Automated regression test suite.

Run the complete test suite using:

    python -m pytest -q

Consult `ARCHITECTURE.md` for detailed module responsibilities
and architectural relationships.

## 8. Development and Verification Policy

All development must preserve existing functionality and
maintain reliable document editing behaviour.

### 8.1 Implementation Requirements

- Inspect existing code before making changes.
- Follow the established application architecture.
- Keep document logic independent of Qt graphics components.
- Avoid unnecessary dependencies and architectural complexity.
- Preserve physical measurement accuracy.
- Preserve object geometry during transformations.
- Maintain consistent application terminology.
- Avoid duplicating document state between the model and renderer.

### 8.2 Testing Requirements

New functionality must include appropriate automated tests.

Before committing changes, run:

    python -m pytest -q

Check the resulting changes using:

    git diff --check

Tests should cover:

- Normal operation.
- Boundary conditions.
- Invalid input.
- Undo and Redo behaviour.
- Document persistence where applicable.
- Regression of existing functionality.

GUI functionality should receive manual verification
where automated testing cannot adequately establish
visual or interactive correctness.

### 8.3 Geometry and Measurement Requirements

- Store physical object dimensions in millimetres.
- Use centralized unit conversion functions.
- Preserve geometry during rotation and resizing.
- Account for object rotation during alignment and distribution.
- Avoid relying on stroke-expanded bounds when geometric
  bounds are required.
- Never allow canvas zoom to change physical dimensions.
- Keep physical cutting mat dimensions independent
  of document dimensions.

### 8.4 Documentation Requirements

Documentation must describe actual implemented behaviour.

Clearly distinguish between:

- Implemented functionality.
- Functionality awaiting verification.
- Planned functionality.

Update the relevant documentation whenever significant
functionality or architectural behaviour changes.

## 9. Git and Repository Practices

Maintain a clean, understandable Git history.

### 9.1 Before Development

Inspect the repository:

    git status --short
    git log -5 --oneline

Confirm the current branch and identify any uncommitted changes.

Do not overwrite or discard existing user changes.

### 9.2 Before Committing

Run the complete automated test suite:

    python -m pytest -q

Check whitespace and formatting:

    git diff --check

Review changed files:

    git status --short
    git diff --stat
    git diff

Perform manual GUI verification where appropriate.

### 9.3 Commit Practices

- Use descriptive commit messages.
- Keep commits focused on related changes.
- Include relevant automated tests.
- Update affected documentation.
- Do not commit temporary files, virtual environments,
  or generated artifacts.
- Do not amend existing commits unless explicitly requested.

### 9.4 Repository Integrity

- Preserve existing work.
- Avoid destructive Git commands.
- Investigate unexpected changes before proceeding.
- Keep the working tree clean when completing a development task.
- Ensure committed documentation matches the implemented code.

## 10. Documentation Maintenance

CutStudio maintains three primary development documents.

### 10.1 HANDOFF.md

Purpose: Provide a concise starting point for the next development
session.

Maintain only information needed to resume development:

- Current development status.
- Latest verified test results.
- Immediate development priorities.
- Important architectural constraints.
- Development and testing workflow.

Avoid historical development logs and duplicated architectural
descriptions.

### 10.2 ARCHITECTURE.md

Purpose: Describe the actual application architecture.

Maintain:

- Current modules and responsibilities.
- Document and canvas relationships.
- Coordinate and measurement systems.
- Object editing and geometry behaviour.
- Clipboard and history architecture.
- Testing architecture.
- Architectural constraints.

Do not describe planned functionality as implemented.

### 10.3 ROADMAP.md

Purpose: Track project progress and future development.

Maintain:

- Project direction.
- Current implementation status.
- Development phases.
- Outstanding functionality.
- File import and export plans.
- Cutting machine integration plans.

Remove completed historical detail when it no longer helps
guide future development.

### 10.4 Documentation Consistency

Keep all three documents consistent.

Avoid duplicating detailed information between documents.

Use HANDOFF.md for immediate development context,
ARCHITECTURE.md for technical implementation details,
and ROADMAP.md for development planning.

---

## 11. Starting a New Development Session

At the beginning of a development session:

1. Read `HANDOFF.md`.
2. Inspect the current Git status.
3. Review recent commits.
4. Consult `ROADMAP.md` for development priorities.
5. Consult `ARCHITECTURE.md` when architectural details
   are needed.
6. Inspect relevant source files before modifying code.

Useful initial commands:

    cd ~/Code/CutStudio
    git status --short
    git log -5 --oneline
    python -m pytest -q

Confirm the actual repository state rather than relying
on previously recorded development notes.

Continue with the highest-priority outstanding task.

Do not assume that previously reported functionality
remains unchanged without checking the current implementation.
