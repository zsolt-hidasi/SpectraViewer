<p align="center">
  <a href="https://doi.org/10.5281/zenodo.20715098">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.20715098.svg" alt="DOI">
  </a>
</p>

<p align="center">
  <img src="assets/SpectraViewer_banner.png" alt="SpectraViewer banner" width="500">
</p>

# SpectraViewer

SpectraViewer is a lightweight desktop application for opening, browsing, visually inspecting, and exporting spectrum files. It is designed as a fast spectrum browser rather than a full spectrum-processing or spectrum-manipulation environment.

The program can collect supported spectrum files from a folder, from a folder tree, from a manually selected set of files, or from drag-and-drop input, then display them as a navigable list. It can also browse individual spectra stored in supported OPUS DataSeries files.

SpectraViewer does **not** replace OPUS or other dedicated spectroscopy software. It does not perform spectral processing, manipulation, identification, database searching, or quantitative analysis. Its purpose is quick viewing, convenient browsing, and straightforward spectrum export.

SpectraViewer displays a single spectrum at a time. It does not provide stacked or overlaid multi-spectrum views.

<p align="center">
  <img src="assets/SpectraViewer_screenshot.png" alt="SpectraViewer showing an FTIR spectrum and OPUS INFO metadata" width="1000">
</p>

## Current version

**Version:** 1.2.1<br>
**Release:** v1.2.1<br>
**Concept DOI:** 10.5281/zenodo.20715098<br>
**Author:** Zsolt Hidasi<br>
**Year:** 2026<br>
**License:** MIT License

## What's new in version 1.2.1

- A shared, non-modal **Spectrum data** window with two tabs, **INFO** and **MEAS**, for descriptive metadata and measurement/acquisition parameters.
- Display of available per-spectrum measurement information, including the OPUS UUID, instrument and experiment file, scan counts, resolution, measurement times, X-axis endpoints, and data-point count.
- Handling of genuine per-spectrum NSN, SRT, ERT, and NSS values when present in OPUS DataSeries.
- Preservation of available acquisition metadata for the selected spectrum in SpectraViewer's JCAMP-DX exports and restoration when those files are reopened in SpectraViewer.
- Automatic restoration of the **last viewed file** at startup when it is present in the rebuilt file list.
- Correction of obsolete sample-name and sample-form values appearing after the active OPUS SNM/SFM fields have deliberately been cleared.

## Supported spectrum formats

SpectraViewer currently supports:

- **OPUS native spectrum files** with numeric extensions, such as `.0`, `.1`, `.2`, `.12`, etc.
- **OPUS exported data point table files:** `.dpt`
- **JCAMP-DX files:** `.dx`, `.jdx`

Numeric extensions are not accepted blindly: native OPUS files are also checked for the OPUS binary file signature, so unrelated files with numeric extensions are skipped.

For OPUS files, SpectraViewer supports processed **Absorbance**, **Transmittance**, **Reflectance**, and **Kubelka–Munk** spectra, including compatible multi-spectrum DataSeries.

Not all supported file formats contain the same amount or structure of metadata. Depending on the file type and file content, SpectraViewer may display only the spectrum itself, or it may also display metadata such as sample name, sample form, or INFO fields.

## Main features

- Open individual spectrum files.
- Open multiple selected spectrum files as a custom list.
- Open folders and browse all supported spectrum files in the selected folder.
- Optionally include subfolders in the scan.
- Drag and drop files or folders into the application window.
- Browse files with Previous/Next, Home/End, and Page Up/Page Down navigation.
- Browse spectra inside supported OPUS DataSeries files with dedicated controls or the Up/Down arrow keys.
- Use **Single file** mode to inspect only one selected spectrum without loading the surrounding folder context.
- Restore the previous browsing context and, where possible, the last viewed spectrum file on the next launch.
- Display filename, Sample Name, and Sample Form in copyable read-only header fields.
- Open a shared **Spectrum data** window with **INFO** and **MEAS** tabs; switch tabs with `Ctrl+Tab` or `Ctrl+Shift+Tab` when that window has focus.
- Display the active OPUS INFO block on the **INFO** tab, or read back INFO metadata embedded in JCAMP-DX files exported by SpectraViewer.
- Inspect available measurement and acquisition parameters for the selected spectrum on the **MEAS** tab, including UUID, instrument, experiment file, measurement number and times, resolution, sample/background scans, actual X endpoints, and number of points.
- Keep an open data window up to date when browsing files or spectra within an OPUS DataSeries, without changing its selected tab.
- Read the active OPUS sample-name and sample-form fields without substituting obsolete values from HISTORY/COMMAND_LINE after those fields have been cleared.
- Select the character encoding used to display text metadata in OPUS and JCAMP-DX files when needed.
- Choose the X-axis display direction.
- Use an optional crosshair cursor to read approximate coordinates.
- Toggle the crosshair with the right mouse button in the plot area.
- Change the displayed spectrum color.
- Configure spectrum line width and minor X/Y-axis ticks through `SpectraViewer.ini`.
- Export the currently selected spectrum as a JCAMP-DX (`.dx`) file, including an individual spectrum selected from an OPUS DataSeries.
- Export the current plot as PNG, JPEG, PDF, or SVG.
- Use Matplotlib's built-in toolbar for zooming, panning, and restoring the view.
- File-count and large-OPUS safeguards help avoid accidental loading of very large collections or unusually large files; OPUS files larger than 100 MiB are not opened.

## Operating logic

SpectraViewer is not based purely on the traditional "open one file, show one file" model. In normal operation, opening a single supported spectrum file usually creates a browsable list from the file's surrounding context.

When a single file is opened and **Include subfolders** is not enabled, SpectraViewer scans the folder containing that file and builds a list from the supported spectrum files found there. The opened file becomes the current item in the list.

When **Include subfolders** is enabled, SpectraViewer scans the same folder recursively and includes supported files from its subfolders as well. The resulting files are handled as one navigable list.

When a supported OPUS DataSeries is opened, the file remains one item in the file list, while its individual spectra can be browsed sequentially inside the file.

When **Single file** mode is enabled, SpectraViewer opens and displays only one selected spectrum file. The surrounding folder context is not loaded, and subfolder traversal is temporarily disabled.

Single file mode applies consistently to:

- file dialog opening,
- manually typed paths,
- drag-and-drop opening.

If multiple files are dropped while Single file mode is active, SpectraViewer shows a warning and does not load them as a list.

When Single file mode is disabled again, SpectraViewer restores the previously stored **Include subfolders** setting and rebuilds the folder context from the current spectrum.

The Previous and Next navigation controls are automatically disabled when the active list contains fewer than two files.

At startup, SpectraViewer attempts to rebuild the previously used folder/file context from `SpectraViewer.ini` and select the last viewed file, provided it is still included in the rebuilt list. If it is absent, the usual starting file is selected. This restores the file selection, not the position of an individual spectrum within a DataSeries. Custom lists assembled from files in different folders are **not** saved and cannot be reconstructed in full on startup.

## File loading and drag and drop

SpectraViewer can load spectra in several ways:

### File dialog

Use **File...** to select one or more supported spectrum files.

- Selecting one file normally loads its surrounding folder context.
- Selecting multiple files creates a custom navigable list from the selected supported files.
- In Single file mode, only one supported file can be opened.

### Folder dialog

Use **Folder...** to select a folder. SpectraViewer scans the selected folder and builds a list from the supported spectrum files found there.

If **Include subfolders** is active, the selected folder is scanned recursively.

### Path field

The Path field shows the current file or folder context. A file or folder path can also be typed or pasted into the field and opened with Enter.

### Drag and drop

Files or folders can be dragged onto the SpectraViewer window.

- Dropping a single supported spectrum file follows the same logic as opening a file normally.
- Dropping a folder scans that folder.
- Dropping multiple files creates an ad-hoc playlist from the dropped supported files.
- Unsupported files are skipped.
- In Single file mode, dropping multiple files produces a warning instead of creating a playlist.

Drag-and-drop support depends on the availability of `tkinterdnd2` and the underlying Tcl/Tk environment.

## User interface overview

The main window contains:

- a Path field,
- **Folder...** and **File...** buttons,
- **Include subfolders** and **Single file** checkboxes,
- file navigation buttons,
- image export and color controls,
- a file counter,
- X-axis display direction and crosshair options,
- a metadata character-encoding selector,
- the spectrum display area,
- copyable filename / Sample Name / Sample Form header fields,
- the Matplotlib navigation toolbar,
- DataSeries navigation controls,
- **INFO** and **MEAS** buttons for opening the shared Spectrum data window,
- a status bar.

The **INFO** button selects the INFO tab and is enabled when the current spectrum has readable INFO data (either native OPUS fields or recoverable fields in a SpectraViewer-exported DX file). The **MEAS** button selects the MEAS tab and is available for any loaded spectrum, although measurement metadata may be limited for non-OPUS files. The window is non-modal, read-only, and allows text selection and copying. Both tabs update with the current file or DataSeries spectrum; changing metadata encoding also refreshes native OPUS INFO text.

## Configuration file

SpectraViewer stores selected settings in `SpectraViewer.ini`, located next to the program script or executable. The file is created automatically when needed.

Stored settings include:

- spectrum color and line width,
- crosshair state,
- X-axis direction,
- Single file and subfolder settings,
- window geometry,
- last used path and last viewed spectrum file,
- metadata encoding,
- advanced warning thresholds,
- minor X/Y-axis tick settings.

For example, the `[open]` section stores both the browsing context and the last viewed file:

```ini
[open]
single_file = false
recursive = true
last_path = C:\FTIR\Spectra
last_file = C:\FTIR\Spectra\Resins\shellac.0
```

The `last_file` value is a full file path. During startup restoration, the file is selected only if it belongs to the rebuilt, permitted file list. Saving `last_path` and `last_file` does not save custom multi-folder playlists. The active DataSeries spectrum index is not restored.

Advanced settings currently include:

```ini
[advanced]
warn_file_count = 5000
large_opus_warn_mb = 20
```

`warn_file_count` may be set from 1 to 19999. The hard maximum of 20000 files is internal and cannot be overridden. `large_opus_warn_mb` may be set above 0 and up to 100 MiB. Invalid values fall back to their defaults. OPUS files larger than **100 MiB** cannot be opened, regardless of the warning setting.

When a scan finds OPUS files above the configured warning threshold, the user may choose to **load the complete file list**, **load only files below the warning threshold**, or **cancel**. A file exceeding the 100 MiB hard limit may still appear in the complete list, but SpectraViewer prevents it from being opened.

The spectrum line width is also configurable in the INI file. The default is `1.5`; valid values are `0.1` to `5.0`.

Minor tick marks on each axis can be enabled or disabled independently using the following settings (both enabled by default):

```ini
[view]
x_minor_ticks = true
y_minor_ticks = true
```

Deleting `SpectraViewer.ini` restores the default settings.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+O` | Open file |
| `Ctrl+Shift+O` | Open folder |
| `Left` / `Right` | Previous / Next file |
| `Page Up` / `Page Down` | Jump backward / forward by 25 files |
| `Home` / `End` | First / Last file |
| `Up` / `Down` | Previous / Next spectrum in DataSeries |
| `Ctrl+E` | Export the current spectrum as JCAMP-DX (`.dx`) |
| `Ctrl+Shift+E` | Export the current plot as an image |
| `Ctrl+Shift+C` | Change spectrum color |
| `Ctrl+I` | Open the INFO tab when INFO data are available |
| `Ctrl+M` | Open the MEAS tab (measurement/acquisition parameters) |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Switch INFO/MEAS tabs when the data window has focus |
| Right-click on the plot | Toggle the crosshair |
| `F1` | About window |

## Spectrum export (JCAMP-DX)

The currently selected spectrum can be exported to a JCAMP-DX (`.dx`) file using **Export JCAMP-DX** (`Ctrl+E`). This also works when browsing an individual spectrum inside a supported OPUS DataSeries file.

SpectraViewer writes a JCAMP-DX 5.01 text file using a suitable data representation (`XYDATA` or `XYPOINTS`). Its export was designed with interoperability in mind, but import behavior can differ among spectroscopy applications and versions. Compatibility with every JCAMP-DX reader is not guaranteed.

When available, SpectraViewer preserves native OPUS INFO fields and acquisition metadata for the selected spectrum (including UUID and genuine per-spectrum values) in an additional, zlib-compressed and Base64-encoded, SpectraViewer-specific UTF-8 metadata field. When the exported DX file is reopened in SpectraViewer, these data can be displayed on the INFO and MEAS tabs. This also preserves information such as Hungarian accented text for a SpectraViewer-to-SpectraViewer round trip. **Other applications are not expected to interpret this application-specific field**, and should not be relied upon to display the original INFO or measurement metadata.

Only the currently selected spectrum is exported from an OPUS DataSeries; the complete series is not embedded in the resulting DX file.

## Plot export

The currently displayed spectrum plot can be exported as:

- PNG,
- JPEG,
- PDF,
- SVG.

The exported image reflects the visible plot state. If the crosshair is enabled and visible, it is included in the saved figure.

## Requirements

SpectraViewer is a Python/Tkinter application. The source version requires:

- Python 3,
- NumPy,
- Matplotlib,
- Tkinter / Tcl-Tk,
- `tkinterdnd2` for drag-and-drop support,
- `brukeropus` for reading OPUS files.

Development and testing are performed primarily on Windows. Core functionality may also work on other systems where the required Python packages and Tcl/Tk support are available, although some platform-dependent behavior may differ.

## Installation from source

Clone or download the repository, then install the required Python packages in a virtual environment.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

On Linux or macOS, use the appropriate activation command for your shell, for example:

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

## Running SpectraViewer

From the project folder:

```bash
python SpectraViewer.py
```

## Portable/bundled distribution

A bundled Windows distribution may include an isolated Python environment and launcher scripts. In that case, the program can be started by running the provided launcher, such as `SpectraViewer.bat`.

When available, the portable ZIP package is provided in the repository's release section.

The bundled distribution is intended to run without modifying system-level Python installations, Windows Registry settings, or other existing Python environments.

## Important notes and limitations

SpectraViewer is intended for quick viewing and browsing rather than full spectral processing.

For compatible OPUS files, processed Absorbance, Transmittance, Reflectance, and Kubelka–Munk spectra can be displayed as individual spectra or browsed sequentially from DataSeries files. OPUS containers may also contain images, auxiliary data, or other blocks that SpectraViewer does not attempt to display.

Large composite OPUS files may require substantial memory and loading time. SpectraViewer therefore warns before opening unusually large OPUS files; the default warning threshold is 20 MiB and can be adjusted in `SpectraViewer.ini` up to 100 MiB. The warning threshold is separate from the **100 MiB hard limit**: larger native OPUS files are not opened.

SpectraViewer does not perform spectral correction, preprocessing, baseline correction, normalization, library searching, peak picking, or quantitative analysis. JCAMP-DX export converts the displayed spectrum to an exchange format; it is not a spectral-processing operation.

## Localization

The English user interface is the primary public GitHub version.

A matching Hungarian UI variant is available for version 1.2.1. The English and Hungarian variants share the same program logic and differ only in the language of the user-facing text.

## Repository structure

```text
SpectraViewer/
  SpectraViewer.py
  history.txt
  README.md
  LICENSE
  requirements.txt
  CITATION.cff
  .gitignore
  assets/
    SpectraViewer.ico
    SpectraViewer_banner.png
    SpectraViewer_logo.png
    SpectraViewer_screenshot.png
  localized/
    hu/
      SpectraViewer_1.2.1_HU.py
      SpectraViewerMan_HU.pdf
  docs/
    SpectraViewer_User_Manual_1.2.1.docx
    SpectraViewerMan_EN.pdf
```

## Citation and DOI

SpectraViewer is archived on Zenodo and has a citable **concept DOI**: `10.5281/zenodo.20715098`. This DOI identifies the software across releases; the DOI badge above and the `doi` field in `CITATION.cff` deliberately use the concept DOI.

If you use SpectraViewer in research, teaching, or documentation, please cite the **specific version** you used by referring to the version DOI on its Zenodo release page, where available.

A `CITATION.cff` file is included so that GitHub can display citation information for the repository.

## License

SpectraViewer is released under the MIT License.

## Acknowledgements

SpectraViewer was developed by Zsolt Hidasi with assistance from OpenAI ChatGPT during design, refactoring, documentation, and release preparation.
