
# CutStudio Software Architecture

## 1. Project Overview

CutStudio is a cross-platform desktop vector design application
built using Python, PySide6, and Qt 6.

The application is intended for:
- Vector design and editing.
- Vinyl cutting and plotter workflows.
- Accurate physical measurements.
- Multiple vector file formats.
- Future cutting machine integration.

The application uses a modular architecture separating:
- Core document and data management.
- User interface and application coordination.
- Canvas rendering and interaction.

The document model is authoritative. Graphics items provide
the visual representation of document objects.

## 2. Application Architecture

### 2.1 Core

Location:

    cutstudio/core/

The core package contains document models and supporting
functionality.

Principal modules:

| Module | Responsibility |
|---|---|
| constants.py | Shared application constants |
| document.py | Document model and dimensions |
| history.py | Document Undo and Redo |
| layer.py | Layer model and object collections |
| mat.py | Physical cutting mat configuration |
| objects.py | Vector document objects |
| project_file.py | Project serialization and validation |
| units.py | Physical measurement conversions |

#### Document Management

`document.py` maintains the document model.

Responsibilities include:
- Document identification.
- Document dimensions.
- Layer collections.
- Active layer management.
- Document state.

#### Layers

`layer.py` manages document layers.

Responsibilities include:
- Layer identification.
- Layer names.
- Object collections.
- Layer visibility.
- Layer locking.

#### Vector Objects

`objects.py` defines document objects.

Current object types include:
- Rectangles.
- Ellipses.
- Text.

Objects maintain their properties, including:
- Unique identifiers.
- Position.
- Dimensions.
- Rotation.
- Fill and stroke properties.
- Text and font properties where applicable.

Object validation belongs in the core model rather than
the graphical interface.

#### Project Persistence

`project_file.py` handles native CutStudio project files.

Responsibilities include:
- Project serialization.
- Project loading.
- Project structure validation.
- Project version checking.
- Document reconstruction.
- Backward compatibility.

The project format preserves document information,
layers, vector objects, and physical cutting mat configuration.

Invalid project data should be rejected with appropriate
project errors.

#### Physical Cutting Mat Configuration

`mat.py` defines the `CuttingMatConfig` dataclass.

Responsibilities include:
- Maintaining physical mat dimensions in millimetres.
- Validating dimensions.
- Rejecting non-finite values.
- Rejecting zero and negative dimensions.
- Providing default 12 x 12 inch dimensions.

Cutting mat configuration is independent of document
dimensions and document history.

#### Measurement Units

`units.py` provides centralized physical measurement
conversions.

The application uses millimetres as its primary document
measurement unit.

Qt graphics scene coordinates use 96 units per inch.

Conversions must remain centralized to avoid inconsistent
measurement calculations.

#### Document History

`history.py` provides the `UndoHistory` class.

History uses independent document snapshots created with
Python's `deepcopy`.

Responsibilities include:
- Recording document states.
- Restoring previous states through Undo.
- Restoring subsequent states through Redo.
- Discarding redo history following new edits.
- Avoiding identical snapshots.
- Limiting stored operations.
- Resetting history when replacing a document.

The default history limit is 100 operations.

The history module is independent of PySide6 and Qt graphics.

### 2.2 User Interface

Location:

    cutstudio/ui/

The UI package contains the graphical application and
coordinates interaction between the document model
and canvas.

Principal modules:

- `main_window.py`
- `grid_settings_dialog.py`
- `mat_settings_dialog.py`

#### Main Window

`main_window.py` coordinates the application.

Responsibilities include:
- Main application window.
- Menus and toolbars.
- Drawing tool activation.
- Document creation and management.
- Object creation and editing.
- Object selection and manipulation commands.
- Properties panel.
- Layer management.
- Clipboard operations.
- Undo and Redo integration.
- Project saving and loading.
- Unsaved-change protection.
- Cutting mat configuration.
- Grid configuration.
- Canvas navigation controls.
- Status bar updates.

The main window coordinates document operations with
the canvas renderer.

It should not become the location for core document
validation or unrelated geometry algorithms.

#### Grid Settings Dialog

`grid_settings_dialog.py` provides grid configuration.

Responsibilities include:
- Grid spacing configuration.
- Inches and millimetres.
- Built-in spacing presets.
- Custom spacing.
- Major grid interval selection.
- Input validation.

#### Mat Settings Dialog

`mat_settings_dialog.py` provides cutting mat configuration.

Available presets include:
- 12 x 12 inches.
- 12 x 24 inches.
- 12 x 36 inches.
- 12 x 48 inches.

Custom dimensions are entered in inches and converted
to millimetres.

### 2.3 Canvas

Location:

    cutstudio/ui/canvas/

The canvas uses Qt's `QGraphicsView` and graphics scene
framework.

Principal modules:

- `cutting_mat.py`
- `renderer.py`
- `rulers.py`

#### cutting_mat.py

The `CuttingMat` class manages canvas display and interaction.

Responsibilities include:
- Physical cutting mat display.
- Grid rendering.
- Grid snapping.
- Object selection.
- Rubber-band selection.
- Object movement.
- Object resizing.
- Object rotation.
- Resize handle interaction.
- Rotation handle interaction.
- Canvas zoom.
- Canvas panning.
- Geometry change notifications.

Canvas navigation uses the Qt view transformation matrix
and scrollbars.

The physical cutting mat dimensions determine the graphics
scene dimensions.

#### renderer.py

The canvas renderer translates document objects into
Qt graphics items.

Responsibilities include:
- Creating graphics items.
- Adding objects to the graphics scene.
- Maintaining graphics item references.
- Synchronizing graphics items with document objects.
- Rebuilding the scene.
- Updating object geometry.
- Managing resize handles.
- Managing rotation handles and connectors.
- Managing layer visibility and locking.
- Supporting object duplication and deletion.

The renderer maintains the relationship between the
document model and its graphical representation.

Selection manipulation handles are separate from
the underlying document objects.

#### rulers.py

The ruler widgets display physical measurements around
the canvas.

Responsibilities include:
- Horizontal measurement ruler.
- Vertical measurement ruler.
- Measurement markings in inches.
- Minor and major ruler divisions.
- Synchronization with canvas coordinates.
- Updates following zoom and scrolling.

Ruler positioning must remain synchronized with the
visible graphics viewport.

Ruler measurements must represent physical scene
coordinates rather than screen pixel dimensions.


## 3. Document and Canvas Workflow

### 3.1 Document Ownership

The document model is the authoritative representation
of the design.

The Qt graphics scene is a visual representation of
the document model.

The main window coordinates operations between the
document and canvas.

The renderer maintains synchronization between document
objects and their graphical representations.

Responsibilities are separated as follows:

| Component | Responsibility |
|---|---|
| Core document | Authoritative design data |
| Core objects | Vector object properties |
| Core layers | Object collections and layer state |
| Main window | Application coordination |
| Canvas | User interaction and navigation |
| Renderer | Graphics item synchronization |
| Project file | Document persistence |
| History | Document state restoration |

Graphics items must not become the authoritative source
of document information.

Changes made through canvas interaction must be synchronized
back into the document model.

### 3.2 Document and Cutting Mat Independence

CutStudio maintains two separate dimensional concepts.

Document dimensions:
- Belong to the document model.
- Describe the design document.
- Are preserved through document history.
- Are stored in native project files.

Physical cutting mat dimensions:
- Are maintained through `CuttingMatConfig`.
- Describe the physical mat displayed by the canvas.
- Determine the graphics scene dimensions.
- Are independent of document history.
- Are persisted separately in project files.

Changing the cutting mat must not modify document dimensions
or object geometry.

Future machine profiles must distinguish physical mat
dimensions from machine-specific usable cutting areas.

### 3.3 Application Workflow

The general application workflow is:

1. The user interacts with the main window or canvas.
2. The main window coordinates document operations.
3. The document model maintains authoritative object data.
4. The renderer creates or updates graphics items.
5. Canvas interactions modify object geometry.
6. Changes are synchronized with the document model.
7. History records document state changes.
8. The project file module handles persistence.

The document model, renderer, and history system must
remain consistent following editing operations.

## 4. Coordinate System and Physical Measurements

### 4.1 Measurement Units

CutStudio uses millimetres as its primary document
measurement unit.

Qt graphics scene coordinates use 96 units per inch.

The core units module provides centralized conversions
between millimetres, inches, and scene units.

All physical measurements must remain independent
of display resolution and canvas zoom.

### 4.2 Physical Measurement Accuracy

Object dimensions and positions must preserve their
intended physical measurements.

Canvas zoom changes only the visual representation.

Zooming must not modify:
- Document dimensions.
- Object dimensions.
- Object positions.
- Object rotations.
- Cutting mat dimensions.

Future import, export, and cutting operations must use
physical document measurements rather than screen pixels.

### 4.3 Cutting Mat Measurements

Physical cutting mat dimensions are stored in millimetres.

The default configuration is:

- Width: 304.8 mm.
- Height: 304.8 mm.
- Equivalent size: 12 x 12 inches.

Predefined configurations are provided through
the mat settings dialog.

Custom dimensions are entered in inches and converted
to millimetres.

Mat dimensions must be finite and greater than zero.

### 4.4 Measurement Rulers

The canvas includes horizontal and vertical rulers.

Current configuration:
- Measurements displayed in inches.
- Four minor divisions per inch.
- Major markings at whole-inch intervals.
- Scene-coordinate positioning.
- Updates following canvas zoom.
- Updates following horizontal and vertical scrolling.

Rulers use the canvas transformation to calculate
visible measurement positions.

Ruler measurements must remain aligned with the
physical cutting mat coordinate system.

### 4.5 Canvas Zoom and Navigation

Canvas zoom is controlled through the Qt view
transformation matrix.

Current functionality includes:
- Ctrl + mouse wheel zoom.
- Dedicated Zoom In and Zoom Out controls.
- Zoom In and Zoom Out keyboard shortcuts.
- Zoom to Fit.
- Mouse-position-anchored interactive zoom.
- Viewport-centre-anchored toolbar zoom.
- Middle-mouse-button panning.
- Zoom percentage reporting.

Interactive zoom limits:

- Minimum: 10%.
- Maximum: 500%.

The zoom percentage represents the current view
transformation, not a change in physical object size.

Panning uses Qt scrollbars.

Rulers must update when the canvas is zoomed or panned.

## 5. Object Editing and Geometry

### 5.1 Object Manipulation

The canvas currently supports:
- Individual object selection.
- Multi-object selection.
- Rubber-band selection.
- Object movement.
- Object resizing.
- Aspect-ratio-constrained resizing.
- Object rotation.
- Rotation snapping.
- Object duplication.
- Object deletion.
- Select All.

The main window coordinates editing commands with
the document model and history system.

### 5.2 Resizing

The canvas provides eight resize handles.

Resizing must preserve predictable geometric behaviour,
including when objects have been rotated.

Shift-based resizing constrains the aspect ratio.

Resize operations must maintain the intended opposite-edge
or opposite-corner anchoring behaviour.

Grid-aligned resizing must use consistent geometric
measurements.

### 5.3 Rotation

Objects support rotation through the canvas rotation handle.

Shift-based rotation snapping uses 15-degree increments.

The rotation handle and connector follow the object's
local orientation.

Handle positioning uses viewport transformation
coordinates to avoid unnecessary floating-point
rounding and visual jitter.

Selection handles must remain separate from the
underlying document geometry.

### 5.4 Geometric Bounds and Grid Snapping

Grid snapping uses geometric bounds rather than
Qt's stroke-expanded `sceneBoundingRect()`.

The canvas implements:

    _item_geometric_scene_bounds(item)

The helper calculates geometric scene bounds using
the item's unstroked local geometry and scene transform.

Current supported graphics item geometry includes:

- `QGraphicsRectItem`
- `QGraphicsEllipseItem`
- `QGraphicsTextItem`

This ensures snapping is not affected by pen stroke
expansion.

The same geometric approach supports rotated objects
and multi-object group snapping.

Future geometry operations should distinguish between:

- Actual object geometry.
- Stroke-expanded visual bounds.
- Selection and interaction bounds.

These concepts must not be treated as interchangeable.

### 5.5 Alignment and Distribution

Object alignment and distribution operations are
coordinated through the canvas editing functionality.

Current functionality includes:

- Object alignment.
- Object distribution.
- Rotation-aware equal-gap distribution.

Equal-gap distribution must account for the geometric
extents of rotated objects.

Spacing calculations must use consistent geometric
bounds rather than assuming all objects are axis-aligned.

### 5.6 Selection and Editing Terminology

Canvas editing terminology should remain consistent
across menus, toolbars, keyboard shortcuts, and
application documentation.

The interface should use terminology that accurately
describes the corresponding canvas operations.

Select All selects canvas objects rather than
unrelated interface elements.

## 6. Clipboard and Document History

### 6.1 Clipboard Operations

The main window coordinates clipboard operations.

Current functionality includes:

- Copy selected objects.
- Cut selected objects.
- Paste copied objects.
- Support multiple selected objects.
- Generate unique identifiers for pasted objects.
- Insert pasted objects into the active layer.
- Offset pasted objects by 5 mm in X and Y.
- Respect active-layer locking.
- Support Undo and Redo.

Clipboard contents are maintained independently
of document history.

The current clipboard exists in application memory.

Operating system clipboard integration remains
a possible future improvement.

### 6.2 Undo and Redo

The `UndoHistory` class manages document snapshots.

The default history limit is 100 operations.

Available operations include:

- `record(document)`
- `undo()`
- `redo()`
- `clear(document)`

Available state properties include:

- `can_undo`
- `can_redo`
- `undo_count`
- `redo_count`

Recording a new state after Undo discards the
previous redo branch.

Identical document states are not recorded.

### 6.3 History Integration

The main window coordinates history operations.

Following Undo or Redo, the application must:

- Restore the document model.
- Synchronize the renderer.
- Rebuild or update graphics items.
- Refresh properties.
- Refresh layer information.
- Restore selection where possible.
- Preserve object identifiers.

Replacing a project must reset the appropriate
document history.

Clipboard contents must remain independent
of document history.

### 6.4 History Testing

History functionality must be tested independently
of the graphical interface wherever practical.

Regression tests should cover:

- Recording document changes.
- Undo.
- Redo.
- Redo-branch invalidation.
- Duplicate snapshot rejection.
- History limits.
- Document replacement.
- Object creation and deletion.
- Clipboard operations.
- Canvas editing operations.
- Selection restoration.

New editing operations must integrate correctly
with Undo and Redo.


## 7. Testing Architecture

### 7.1 Test Framework

The project uses pytest.

Tests are maintained in:

    tests/

Run the complete test suite using:

    python -m pytest -q

The test suite should cover core document functionality,
GUI integration, geometry, persistence, and editing operations.

### 7.2 Testing Principles

New functionality must include appropriate automated tests.

Testing should prioritize:

- Core functionality independent of the GUI.
- Document integrity.
- Object geometry.
- Physical measurement accuracy.
- Undo and Redo behaviour.
- Project persistence.
- Canvas interaction.
- Layer visibility and locking.
- Clipboard operations.
- Regression prevention.

GUI functionality should use PySide6 testing facilities
where practical.

Mouse-driven operations, keyboard shortcuts, and visual
behaviour should receive manual verification where
automated testing is insufficient.

### 7.3 Regression Testing

Changes to existing functionality must not introduce
regressions.

Particular attention should be given to:

- Object movement and positioning.
- Rotated object geometry.
- Resizing and rotation.
- Grid snapping.
- Multi-object operations.
- Alignment and distribution.
- Document history.
- Clipboard operations.
- Project loading and saving.
- Physical measurement accuracy.

Run the complete test suite before committing
significant changes.

Documentation must not claim functionality is verified
solely because related tests pass.

## 8. Architectural Development Principles

### 8.1 Separation of Responsibilities

Keep document logic separate from graphical interface logic.

Core modules should remain independent of PySide6
wherever practical.

Avoid placing document validation, file-format handling,
or general geometry algorithms inside the main window.

Introduce additional modules when their responsibilities
justify separation.

### 8.2 Document Independence

The document model must remain the authoritative
representation of the design.

Graphics items must not become the primary storage
location for document information.

Documents should remain usable by future importers,
exporters, cutting services, and other application
components without requiring a running GUI.

### 8.3 Geometry Integrity

All physical dimensions must remain accurate.

Geometry calculations must account for object rotation
where appropriate.

Distinguish between:

- Object geometry.
- Visual bounds.
- Stroke-expanded bounds.
- Selection interaction bounds.

Avoid relying on Qt graphics bounding rectangles
when their stroke expansion would produce inaccurate
physical geometry.

New geometry operations must include tests for
rotated objects and relevant boundary conditions.

### 8.4 Measurement Integrity

Use centralized unit conversion functions.

Physical dimensions must be stored and maintained
independently of display resolution.

Zooming, panning, and display scaling must never
modify physical document measurements.

### 8.5 Undo and Redo Integrity

Document modifications must integrate with the
existing history architecture.

Operations affecting multiple objects should be
recorded as coherent editing operations.

Undo and Redo must restore consistent document,
renderer, and selection state.

### 8.6 Cross-Platform Compatibility

Use PySide6 and Qt abstractions wherever possible.

Maintain compatibility with:
- Linux.
- Windows.
- macOS.
- X11.
- Wayland.

Avoid hardcoded operating-system-specific paths.

Verify platform-specific behaviour before introducing
dependencies on display-server functionality.

### 8.7 Maintainability

Extend the existing architecture before introducing
unnecessary packages or directory structures.

New modules should have clearly defined responsibilities.

Avoid duplicating document state between the model
and renderer.

Prefer small, independently testable changes.

Preserve existing functionality when introducing
new features.

## 9. Planned Architectural Expansion

The following areas describe future architectural
directions. They are not statements of implemented
functionality.

### 9.1 Advanced Vector Geometry

Potential future capabilities:

- Path objects.
- Bézier curves.
- Node editing.
- Freehand drawing.
- Path joining and splitting.
- Path closure.
- Boolean geometry operations.
- Compound paths.
- Path simplification.

Geometry algorithms should remain independent
of Qt graphics wherever practical.

### 9.2 File Import and Export

Planned formats:

- SVG.
- PDF.
- PNG.

SVG should be the primary vector interoperability
format.

Import and export should operate on the core
document model rather than relying directly
on graphics scene objects.

Physical dimensions and supported vector properties
must be preserved.

### 9.3 Text Editing

Potential future functionality:

- Font selection.
- Font size editing.
- Text alignment.
- Advanced text manipulation.
- Text-to-path conversion.

Text functionality should integrate with the
existing document and object models.

### 9.4 Cutting Machine Integration

Future machine functionality may include:

- Machine profiles.
- Machine configuration.
- Cutting job preparation.
- Cutting previews.
- Machine communication.
- Job status reporting.
- Machine-specific operating restrictions.

Machine-specific functionality should remain
separate from general document editing.

Physical mat dimensions must remain distinct from
machine-specific usable cutting areas.

### 9.5 Document Services

Potential future services include:

- Autosave.
- Crash recovery.
- Recent project management.
- Document recovery.
- Project migration.

These services should be introduced when their
responsibilities justify dedicated modules.

### 9.6 Canvas Expansion

Potential future canvas capabilities include:

- Object-to-object snapping.
- Alignment guides.
- Improved rendering performance.
- Additional measurement units.
- Improved ruler presentation.
- Advanced navigation controls.

New canvas functionality must preserve accurate
physical geometry.

## 10. Architecture Maintenance

This document describes the actual application
architecture and its current responsibilities.

Update it when significant architectural changes
are implemented.

Documentation must distinguish between:

- Implemented functionality.
- Tested functionality.
- Manually verified functionality.
- Planned functionality.

Do not document proposed modules as existing modules.

Do not describe planned functionality as implemented.

When architectural responsibilities change, update
the corresponding module descriptions.

Maintain consistency between:

- `ARCHITECTURE.md`
- `HANDOFF.md`
- `ROADMAP.md`

The documents have different purposes:

| Document | Purpose |
|---|---|
| ARCHITECTURE.md | Actual architecture and design constraints |
| HANDOFF.md | Concise context for continuing development |
| ROADMAP.md | Development progress and outstanding work |

Avoid duplicating lengthy implementation histories
across all three documents.

The architecture document should describe current
design decisions rather than become a chronological
development log.

## 11. Development Verification

Before committing significant changes:

1. Run the complete automated test suite.
2. Review test failures.
3. Perform relevant manual GUI verification.
4. Inspect the resulting Git diff.
5. Check Markdown and documentation accuracy.
6. Run:

       git diff --check

7. Confirm that only intended files have changed.

Architecture changes must preserve the separation
between document data, graphical presentation,
and application coordination.

New functionality should extend existing architectural
responsibilities rather than introduce unnecessary
complexity.
