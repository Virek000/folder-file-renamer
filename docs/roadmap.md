
# Development Roadmap

## 1. Overview

This document outlines the planned development stages for Folder File Renamer.

Development will follow an incremental approach, with each milestone introducing a defined set of functionality.

The objective is to build a reliable and reusable Python application while maintaining code quality, test coverage and clear documentation throughout development.

The roadmap may be adjusted as the project evolves and additional requirements are identified.

## 2. Development Principles

The following principles will guide development:

- **Incremental development:** Introduce functionality in manageable stages rather than building the entire application at once.
- **Modularity:** Keep directory scanning, filename generation, configuration and file operations separate.
- **Safety first:** Prioritise preview functionality, collision detection and protection against accidental overwrites.
- **Test-driven quality:** Introduce automated tests as functionality is developed.
- **Reusability:** Keep the core application independent of the command-line or graphical interface.
- **Documentation:** Maintain relevant technical and user documentation as the project develops.
- **Version control:** Use Git commits to record meaningful changes and maintain a clear development history.

## 3. Development Milestones

### Milestone 1 — Project Foundation

**Target version:** 0.1.0

**Status:** In progress

Establish the repository, project documentation and development environment.

Planned deliverables:

- Create and configure the GitHub repository.
- Establish the initial project README.
- Document functional and non-functional requirements.
- Document the development roadmap.
- Establish the initial repository structure.
- Configure the Python development environment.
- Introduce the initial project configuration.

**Completion criteria:**

- The repository is organised and accessible.
- Project objectives and requirements are documented.
- The development approach and planned milestones are established.
- The local development environment is ready.

### Milestone 2 — Core Application Structure

**Target version:** 0.2.0

Establish the initial Python package and separate the main application responsibilities.

Planned deliverables:

- Create the Python package structure.
- Introduce the core application module.
- Establish separate modules for scanning, naming and configuration.
- Introduce appropriate exception handling.
- Establish the initial application entry points.
- Add the initial automated testing structure.

**Completion criteria:**

- The application can be imported as a Python package.
- Modules have clearly defined responsibilities.
- Core functionality can be developed independently of the user interface.
- The initial test environment is operational.

### Milestone 3 — Directory Scanning

**Target version:** 0.3.0

Implement directory selection and file discovery.

Planned deliverables:

- Accept a user-specified root directory.
- Identify files within the selected directory.
- Support recursive and non-recursive scanning.
- Identify each file's immediate parent directory.
- Introduce video-only file selection.
- Introduce all-files selection.
- Introduce custom file-extension filtering.
- Handle invalid and inaccessible directories.

**Completion criteria:**

- Eligible files can be identified reliably.
- Recursive scanning processes nested directories correctly.
- File-selection rules behave as configured.
- Directory-scanning functionality is covered by automated tests.

### Milestone 4 — Filename Generation

**Target version:** 0.4.0

Implement the filename-generation functionality.

Planned deliverables:

- Introduce the default parent-directory prefix strategy.
- Generate filenames using the format `[Parent Directory] - [Original Filename]`.
- Preserve original filename information.
- Preserve file extensions.
- Preserve leading zeros and decimal episode numbers.
- Introduce a structure for alternative naming strategies.
- Identify files that already follow the active naming strategy.

**Completion criteria:**

- Proposed filenames are generated correctly.
- Original filename information and extensions are preserved.
- Different naming strategies can be introduced without redesigning the core application.
- Filename-generation functionality is covered by automated tests.

### Milestone 5 — Safe Renaming Operations

**Target version:** 0.5.0

Introduce the functionality required to safely execute file-renaming operations.

Planned deliverables:

- Implement preview mode.
- Make preview mode the default behaviour.
- Identify existing destination filenames.
- Detect potential filename collisions.
- Prevent existing files from being overwritten.
- Require explicit confirmation before executing changes.
- Execute approved rename operations.
- Handle individual file-operation failures.

**Completion criteria:**

- Proposed changes can be previewed without modifying files.
- Approved operations rename files correctly.
- Existing files are protected against accidental overwrites.
- Potential collisions are identified and reported.
- Failed operations are handled without unnecessarily terminating the entire batch.

### Milestone 6 — Testing and Quality Assurance

**Target version:** 0.6.0

Improve application reliability and strengthen automated test coverage.

Testing will also take place during every preceding milestone. This stage focuses on broader validation and quality improvements.

Planned deliverables:

- Expand unit and integration tests.
- Test different file types and directory structures.
- Test filename edge cases.
- Test collision and overwrite scenarios.
- Test invalid paths and inaccessible files.
- Introduce and configure Ruff for code quality checks.
- Review exception handling and error reporting.
- Improve code documentation where necessary.

**Completion criteria:**

- Core functionality has appropriate automated test coverage.
- Important edge cases have been tested.
- Code quality checks can be executed consistently.
- No known critical safety issues remain.

### Milestone 7 — Command-Line Interface

**Target version:** 0.7.0

Introduce a command-line interface (CLI) that allows users to operate the application through terminal commands.

Planned deliverables:

- Introduce command-line argument handling using `argparse`.
- Allow users to specify the root directory.
- Support recursive and non-recursive processing options.
- Support file-selection configuration.
- Support naming-strategy configuration.
- Display preview results.
- Introduce an explicit execution confirmation mechanism.
- Display operation summaries and errors.

**Completion criteria:**

- Users can operate the application through the command line.
- CLI options correctly interact with the core application.
- Preview and execution behaviour remain consistent with the safety requirements.
- Invalid arguments produce understandable error messages.

### Milestone 8 — Configuration, Logging and Documentation

**Target version:** 0.8.0

Improve application configuration, operational visibility and usability.

Planned deliverables:

- Expand configuration options.
- Introduce appropriate logging functionality.
- Improve operation summaries.
- Document installation and setup instructions.
- Document CLI usage and configuration options.
- Add practical usage examples.
- Review and update the README.

**Completion criteria:**

- Application settings can be managed consistently.
- Relevant operations and errors can be logged.
- Users can understand how to install and operate the application.
- Project documentation reflects the implemented functionality.

### Milestone 9 — Graphical User Interface

**Target version:** 0.9.0

Explore and implement an optional graphical user interface (GUI).

The GUI will be developed separately from the core application so that existing functionality remains reusable.

Planned deliverables:

- Evaluate suitable GUI options, initially considering Tkinter.
- Allow users to select directories through a graphical interface.
- Provide file-selection and naming options.
- Display proposed filename changes.
- Allow users to confirm or cancel operations.
- Display operation results and errors.

**Completion criteria:**

- Users can perform the main application operations through the GUI.
- The GUI uses the existing core functionality.
- Safety controls are consistent with the CLI.
- The application remains functional without the GUI.

### Milestone 10 — Stable Release

**Target version:** 1.0.0

Prepare the application for its first stable release.

Planned deliverables:

- Perform final functional and regression testing.
- Review cross-platform compatibility.
- Resolve outstanding defects.
- Finalise installation and usage documentation.
- Review project structure and code quality.
- Prepare release notes.
- Tag and publish the first stable release on GitHub.

**Completion criteria:**

- All essential functional requirements are implemented.
- Critical safety requirements are satisfied.
- Automated tests pass.
- Documentation is complete and accurate.
- The application is ready for general use.

## 4. Future Enhancements

The following features may be considered after the initial stable release:

- Undo previous renaming operations.
- Additional filename templates and formatting options.
- More advanced episode-number extraction.
- Batch processing of multiple root directories.
- Exportable operation reports.
- Additional GUI functionality.
- Application packaging and distribution.
- Additional platform-specific improvements.

These enhancements will be evaluated and prioritised separately from the initial development milestones.

## 5. Versioning Approach

The project will use semantic versioning where practical:

- **Major version:** Significant changes that may affect compatibility or introduce a stable release.
- **Minor version:** New functionality or significant feature additions.
- **Patch version:** Bug fixes and smaller improvements.

Early development versions will use the `0.x.x` format while the application is evolving.

Version numbers represent planned development milestones and may be adjusted as implementation progresses.
