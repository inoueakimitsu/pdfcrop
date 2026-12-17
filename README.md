# PDFCrop

PDFCrop is a PDF viewer designed for learning purposes. It provides functionality to generate and copy a PDF file containing only the currently displayed page and a few preceding pages to the clipboard. By pasting this into ChatGPT or similar tools, you can easily ask questions specific to the pages you're viewing.

![Flow Diagram](src/resources/flowdiagram.png)

## Features

- Open PDF documents via file dialog, command line or drag & drop.
- Scroll and zoom pages; automatically fit pages to the window width when resized.
- Asynchronous page rendering with caching for smoother scrolling.
- Copy the current page and surrounding pages as a new PDF to the clipboard (right-click, `Ctrl+Left-click` or shortcut: `Ctrl+C`). The number of pages can be adjusted.
- Capture a selected screen area to the clipboard by right-dragging or Shift+Left-dragging on the viewer.
- Recent file information, window geometry, zoom level and language choice are saved automatically.
- Interface languages: English, Japanese, Simplified Chinese and Traditional Chinese.

## Screenshot

![PDFCrop Screenshot](src/resources/screenshot.png)

## Installation

### Windows Users

1. Download the latest installer (PDFCrop_Setup.exe) from the [Releases page](https://github.com/inoueakimitsu/pdfcrop/releases)
2. Run the installer and follow the setup wizard
3. Launch PDFCrop from the Start menu

### Manual Installation (from source)

Install Python 3.11 or later and Git. Python 3.11 is recommended: it is the version used by the release workflow and specified in `.python-version`.

Install the same version of [uv](https://docs.astral.sh/uv/) used in the release workflow, then clone the repository:

```bash
python -m pip install uv==0.13.10
git clone https://github.com/inoueakimitsu/pdfcrop.git
cd pdfcrop
```

Run the following commands from the repository root. uv creates a local `.venv` and installs the dependency versions recorded in `uv.lock`, including PyMuPDF, Pillow, PySide6, tkinterdnd2 and their transitive dependencies. The `--frozen` flag prevents uv from updating the lockfile.

#### Normal use

Install only the runtime dependencies and launch PDFCrop:

```bash
uv sync --frozen --no-dev
uv run --frozen --no-dev python main.py
```

To open a specific PDF directly:

```bash
uv run --frozen --no-dev python main.py "path/to/file.pdf"
```

#### Development and testing

Install the runtime dependencies and the `dev` extra (pytest and PyInstaller), using the same lockfile as the release workflow, then run the tests:

```bash
uv sync --frozen --extra dev
uv run --frozen --extra dev pytest
```

Keep `--extra dev` when using `uv run` for development tools so the extra remains available. To run PDFCrop in the development environment:

```bash
uv run --frozen --extra dev python main.py
```

## Usage

- **Open File**: `File -> Open` or drag a PDF onto the window. A file path can also be passed on the command line.
- **Navigation**: Use the mouse wheel, arrow keys or Page Up/Down. Press `Home` or `End` to jump to the beginning or end.
- **Copy Pages**: Press `Ctrl+C`, right-click, or Ctrl+Left-click on the page to copy the visible page and nearby pages. The maximum number of pages is set in the toolbar.
- **Screen Capture**: Right-drag or Shift+Left-drag with the mouse to select an area; the captured image is placed on the clipboard.
- **Language**: Choose a language from `Settings -> Language` and restart the application to apply it.

## License

This project is distributed under the terms of the GNU Affero General Public License v3.0. See the `LICENSE` file for details.

For contributor information and third‑party licenses, see the `AUTHORS` file.
