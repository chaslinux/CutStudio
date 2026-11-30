# CutStudio

An open-source vector design application for Linux, with a long-term
goal of supporting desktop cutting machines such as the Brother
ScanNCut SDX125.

## About CutStudio

CutStudio began as an effort to provide an alternative for Linux
users who rely on Brother ScanNCut cutting machines.

Brother's CanvasWorkspace software has not provided the same
desktop experience across Linux and other operating systems.
This creates difficulties for users who want to continue using
their cutting machines without depending on proprietary software.

CutStudio aims to provide an independent alternative.

The project is not intended to be a direct clone of Brother's
CanvasWorkspace. Instead, the objective is to develop a capable
vector design application with accurate physical measurements,
reliable object editing, and eventually support for multiple
cutting machine platforms.

The project is under active development.

## Current Development Status

CutStudio has progressed beyond its initial prototype and now
includes a modular document architecture, Qt-based graphical
canvas, object manipulation, project persistence, and automated
regression testing.

## Screenshots

The following screenshot shows the current state of CutStudio
during development.

<img width="1419" height="954" alt="CutStudio application showing the canvas and editing interface" src="https://github.com/user-attachments/assets/01163a56-d37d-4b4c-a0ac-45b82f42e1c3" />

### Implemented Functionality

#### Canvas and Navigation

- Configurable physical cutting mat dimensions.
- Built-in cutting mat presets.
- Custom cutting mat dimensions.
- Configurable grid spacing in millimetres and inches.
- Major and minor grid lines.
- Independent grid visibility and snapping controls.
- Grid snapping.
- Stroke-independent geometric snapping.
- Multi-object group snapping.
- Zoom In and Zoom Out.
- Zoom to Fit.
- Ctrl + mouse wheel zoom.
- Middle-mouse-button canvas panning.
- Horizontal and vertical measurement rulers.
- Permanent zoom percentage display.
- Permanent cutting mat dimension display.

#### Object Editing

- Rectangle creation.
- Ellipse creation.
- Text object creation.
- Exact 25.0 x 25.0 mm default rectangle dimensions.
- Exact 25.0 x 25.0 mm default ellipse dimensions.
- Object selection and multi-selection.
- Rubber-band selection.
- Object movement.
- Eight resize handles.
- Resizing of rotated objects.
- Opposite-edge and opposite-corner resize anchoring.
- Shift-constrained aspect-ratio resizing.
- Object rotation.
- Rotation handle and connector.
- Rotation snapping in 15-degree increments.
- Object duplication and deletion.
- Object alignment.
- Object distribution.
- Rotation-aware equal-gap distribution.
- Ctrl+A Select All.
- Copy, Cut, and Paste.

#### Document Management

- Multiple document layers.
- Layer visibility.
- Layer locking.
- Protection of locked-layer objects.
- Editable object position and dimensions.
- Editable object rotation.
- Native CutStudio project format.
- JSON-based project serialization.
- Project validation and version checking.
- Cutting mat configuration persistence.
- Unsaved-change protection.
- Save, Discard, and Cancel handling.
- Undo and Redo.
- Document snapshot-based history.
- Clipboard operations with independent object copies.
- Backward compatibility for older project files.

### Automated Testing

The latest reported automated test result, dated
November 30, 2026, is:

    169 passed

Reported execution time:

    0.93 seconds

Run the complete test suite using:

    python -m pytest -q

Automated testing covers document functionality, canvas
integration, object editing, geometry, history, clipboard
operations, grid configuration, and project persistence.

Automated tests do not replace manual verification of
interactive graphical behaviour.

### Development Status

CutStudio is not yet ready to replace established commercial
vector design or cutting software.

Some existing functionality still requires additional manual
verification.

Outstanding development includes:

- Object grouping and ungrouping.
- Improved multi-object editing.
- Improved text editing.
- Fill and stroke property editing.
- Font selection and font size editing.
- Layer creation, deletion, and reordering.
- Object-to-object snapping.
- Alignment guides.
- Autosave and crash recovery.
- SVG import and export.
- Advanced vector path editing.
- PDF and PNG export.
- Cutting job preparation.
- Cutting machine profiles and communication.

## Project Architecture

CutStudio uses Python and PySide6.

The application separates document functionality from
graphical presentation and future machine-specific functionality.

Principal components include:

| Component | Responsibility |
|---|---|
| Core document model | Document and object management |
| Layer model | Layer visibility and locking |
| Vector object model | Rectangle, ellipse, and text objects |
| History | Undo and Redo |
| Project persistence | Native project serialization and validation |
| Cutting mat configuration | Physical mat dimensions and presets |
| Canvas | Object interaction, navigation, grid, and snapping |
| Renderer | Graphics item creation and synchronization |
| Rulers | Physical measurement display |

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed
architectural information.

See [ROADMAP.md](ROADMAP.md) for development plans and
outstanding functionality.

See [HANDOFF.md](HANDOFF.md) for current development status
and instructions for continuing development.

## Installation

### Supported Development Environment

The current development environment has been tested on:

- Linux Mint 22.3.
- Ubuntu 24.04-based systems.
- Python 3.
- PySide6.

Other Linux distributions may work but have not necessarily
been tested.

Windows and macOS compatibility have not yet been established.

### Clone the Repository

If you keep your projects in `~/Code`:

```bash
mkdir -p ~/Code
cd ~/Code
git clone https://github.com/chaslinux/CutStudio.git
cd CutStudio
```

### Install Dependencies

CutStudio includes a development environment installation
script for Debian and Ubuntu-based systems.

Run:

```bash
cd ~/Code/CutStudio
chmod +x install-dev-environment.sh
./install-dev-environment.sh
```

The script:

1. Installs required system packages.
2. Creates a Python virtual environment.
3. Activates the virtual environment.
4. Upgrades pip.
5. Installs Python dependencies from requirements.txt.
6. Runs the automated test suite.
7. Launches CutStudio.

Alternatively, install the dependencies manually:

```bash
sudo apt update

sudo apt install -y \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    build-essential \
    libgl1 \
    libegl1 \
    libxkbcommon-x11-0 \
    libxcb-cursor0 \
    libxcb-icccm4 \
    libxcb-image0 \
    libxcb-keysyms1 \
    libxcb-randr0 \
    libxcb-render-util0 \
    libxcb-shape0 \
    libxcb-xfixes0
```

Create and activate the virtual environment:

```bash
cd ~/Code/CutStudio

python3 -m venv .venv
source .venv/bin/activate
```

Install Python dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Running CutStudio

Activate the virtual environment:

```bash
cd ~/Code/CutStudio
source .venv/bin/activate
```

Launch the application:

```bash
python -m cutstudio.main
```

## Running Automated Tests

Activate the virtual environment:

```bash
cd ~/Code/CutStudio
source .venv/bin/activate
```

Run the complete test suite:

```bash
python -m pytest -q
```

For more detailed test output:

```bash
python -m pytest -v
```

## Physical Measurements and Geometry

Accurate physical measurements are a fundamental design
requirement.

CutStudio stores document object dimensions and positions
using millimetres.

Unit conversions are centralized within the core measurement
system.

The following concepts must remain independent:

- Document dimensions.
- Physical cutting mat dimensions.
- Machine-specific usable cutting area.

Canvas zoom must never change actual document geometry
or physical object dimensions.

Object rotation, resizing, alignment, and distribution
must preserve predictable geometric behaviour.

## Future Development

### Vector Editing

- Bézier curves.
- Path creation and editing.
- Node selection and manipulation.
- Path joining and splitting.
- Boolean geometry operations.
- Compound paths.
- Text-to-path conversion.

### File Import and Export

SVG is the primary planned interchange format.

Planned capabilities include:

- SVG import.
- SVG export.
- Physical dimension preservation.
- Vector geometry preservation.
- PDF export.
- PNG export.
- Compatibility testing with external vector applications.

### Cutting Machine Integration

The Brother ScanNCut SDX125 is an important target for
future machine compatibility.

Planned capabilities include:

- Machine configuration profiles.
- Machine-specific cutting areas.
- Cutting job preparation.
- Cutting previews.
- Machine communication.
- Job status reporting.
- Connection error handling.

The physical cutting mat must not be confused with
the machine's actual usable cutting area.

Machine communication has not yet been implemented.

Physical machine testing will be required before
machine integration can be considered complete.

## Development Contributions

CutStudio is under active development.

Development should preserve the existing document architecture,
physical measurement accuracy, object geometry, and Undo/Redo
behaviour.

New functionality should include appropriate automated
regression tests.

Before committing changes, run:

```bash
python -m pytest -q
git diff --check
```

Consult the following documents before making significant
architectural changes:

- [HANDOFF.md](HANDOFF.md) — Development handoff and current priorities.
- [ARCHITECTURE.md](ARCHITECTURE.md) — Technical architecture.
- [ROADMAP.md](ROADMAP.md) — Development roadmap.

## License

See [LICENSE](LICENSE) for licensing information.
