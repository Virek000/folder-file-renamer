# Folder File Renamer

A configurable Python application for dynamically renaming files using their parent directory names.

## Overview

Folder File Renamer is a Python-based application designed to simplify repetitive file-renaming tasks.

The application aims to dynamically generate filenames using the name of the directory containing each file, while preserving the original filename and file extension.

The initial use case is renaming television series episodes, where filenames typically consist of episode numbers such as `01`, `02`, `07.5`, `12.5`, etc.

The project is being developed with flexibility in mind, allowing users to configure file-selection rules, naming conventions and directory-processing behaviour.

## Project Objectives

- Automate repetitive file-renaming tasks.
- Dynamically generate filenames using parent directory names.
- Support configurable file-selection criteria.
- Support recursive directory processing.
- Preserve original filenames and file extensions where applicable.
- Provide configurable naming conventions.
- Prevent accidental overwriting and unintended file modifications.
- Provide a reusable Python interface and, eventually, user-friendly application interfaces.

## Example

**Original directory structure:**

```text
Breaking Bad/
├── 01.mp4
├── 02.mp4
├── 03.mp4
├── 07.5.mp4
└── 08.mp4
```

**Expected result:**

```text
Breaking Bad/
├── Breaking Bad - 01.mp4
├── Breaking Bad - 02.mp4
├── Breaking Bad - 03.mp4
├── Breaking Bad - 07.5.mp4
└── Breaking Bad - 08.mp4
```

The default naming convention will be:

`[Parent Directory Name] - [Original Filename].[Extension]`

## Planned Features

The following functionality is planned for development:

- **Configurable file selection:** Process video files, all eligible files or user-defined file extensions.
- **Recursive directory processing:** Discover and process files within nested directories.
- **Configurable naming conventions:** Support filename prefixing and alternative naming strategies.
- **Filename preservation:** Retain original filenames, including decimal episode numbers and leading zeros.
- **Preview mode:** Display proposed filename changes before applying them.
- **Duplicate detection:** Identify potential filename collisions.
- **Error handling:** Handle inaccessible directories, locked files and unsuccessful rename operations.
- **Logging:** Record completed operations and errors.
- **Command-line interface:** Allow users to run the application from a terminal.
- **Graphical interface:** Provide a user-friendly way to select directories and manage renaming operations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| pathlib | File and directory handling |
| pytest | Automated testing |
| argparse | Command-line interface |
| Git | Version control |
| GitHub Actions | Continuous integration |

## Project Structure

The project will follow a modular Python package structure, separating core functionality, file discovery, filename generation, configuration and user interfaces.

The repository will also include dedicated directories for automated tests, documentation and examples.


## Development Roadmap

Development will take place incrementally, with functionality introduced and tested in stages.

| Version | Planned milestone |
|---|---|
| 0.1.0 | Project foundation and documentation |
| 0.2.0 | Core application structure |
| 0.3.0 | Directory scanning and file selection |
| 0.4.0 | Filename generation |
| 0.5.0 | Safe renaming operations |
| 0.6.0 | Testing and quality assurance |
| 0.7.0 | Command-line interface |
| 0.8.0 | Configuration, logging and documentation |
| 0.9.0 | Graphical user interface |
| 1.0.0 | First stable release |

The roadmap represents planned development milestones and may be adjusted as the project evolves.

## Project Status

**Current status: Initial planning and repository setup.**

This project is under active development. Features and documentation will be updated as development progresses.

## Contributing

Suggestions, bug reports and feature requests are welcome.

Please refer to the project's contribution guidelines as they become available.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
