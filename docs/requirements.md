# Functional and Non-Functional Requirements

## 1. Purpose

This document defines the functional and non-functional requirements for Folder File Renamer.

It establishes the expected behaviour, supported functionality, safety considerations and technical objectives of the application.

The requirements will serve as the reference point for implementation, testing and future enhancements.

Folder File Renamer is a Python application designed to simplify the process of renaming files using the name of their immediate parent directory.

The application will allow users to select a directory, identify eligible files and generate new filenames according to configurable naming rules.

The application will initially focus on video files but will support other file types through configurable extension filters.

## 2. Scope

Folder File Renamer is a configurable Python application designed to automate file-renaming operations using the names of parent directories.

The initial use case involves renaming television series episodes, although the application should support a broader range of file types and naming conventions.

The application will initially provide a reusable Python interface, followed by a command-line interface and potentially a graphical user interface.

## 3. Functional Requirements

### 3.1 Directory Selection and Scanning

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The application must allow the user to specify a root directory for processing. | High |
| FR-002 | The application must identify eligible files within the selected directory. | High |
| FR-003 | The application must support recursive directory scanning. | High |
| FR-004 | When recursive processing is enabled, the application must identify files within nested directories. | High |
| FR-005 | Each file must use its immediate parent directory name as the default naming reference. | High |
| FR-006 | The application must handle invalid or inaccessible directories gracefully. | High |

### 3.2 File Selection

| ID | Requirement | Priority |
|---|---|---|
| FR-007 | The application must support video-only file selection. | High |
| FR-008 | The application must support processing all eligible file types. | High |
| FR-009 | The application must support user-defined file extensions. | High |
| FR-010 | File extensions must be configurable without modifying the core application logic. | High |

### 3.3 Filename Generation

| ID | Requirement | Priority |
|---|---|---|
| FR-011 | The application must support prefixing filenames with the parent directory name. | High |
| FR-012 | The default naming convention must be `[Parent Directory] - [Original Filename]`. | High |
| FR-013 | The application must support alternative filename-generation strategies. | Medium |
| FR-014 | The application must preserve original filename information when using the prefix strategy. | High |
| FR-015 | The application must preserve file extensions. | High |
| FR-016 | The application must preserve decimal episode numbers exactly. | High |
| FR-017 | The application must preserve leading zeros in filenames. | High |
| FR-018 | Naming strategies and relevant parameters must be configurable. | High |

### 3.4 Rename Safety

| ID | Requirement | Priority |
|---|---|---|
| FR-019 | The application must provide a preview of proposed filename changes. | High |
| FR-020 | Preview mode must be the default operating mode. | High |
| FR-021 | The application must not overwrite existing files. | Critical |
| FR-022 | The application must identify potential filename collisions before executing changes. | Critical |
| FR-023 | The application must detect files that have already been renamed according to the active naming strategy. | High |
| FR-024 | The application must report unsuccessful rename operations. | High |
| FR-025 | The application must allow the user to explicitly confirm rename operations. | High |

### 3.5 Logging and Reporting

| ID | Requirement | Priority |
|---|---|---|
| FR-026 | The application must report the number of files discovered, eligible, excluded and renamed. | Medium |
| FR-027 | The application must provide useful error messages. | High |
| FR-028 | The application should maintain an operation log. | Medium |

## 4. Non-Functional Requirements

### 4.1 Maintainability

- NFR-001: The application must use a modular structure.
- NFR-002: Functions and modules must have clearly defined responsibilities.
- NFR-003: Code should follow recognised Python conventions.
- NFR-004: Configuration must be separated from core processing logic.

### 4.2 Reliability and Safety

- NFR-005: The application must maintain overall data integrity.
- NFR-006: Errors affecting individual files should not unnecessarily terminate an entire batch operation.
- NFR-007: File operations should use appropriate cross-platform Python functionality.
- NFR-008: Renaming operations should be predictable and repeatable.

### 4.3 Portability

- NFR-009: Windows will be the initial development and testing environment.
- NFR-010: Linux and macOS compatibility should be considered during development.

### 4.4 Testability

- NFR-011: Core functionality must be covered by automated tests.
- NFR-012: Tests should use temporary directories and synthetic files rather than personal data.
- NFR-013: Important error conditions and edge cases must be tested.

### 4.5 Extensibility

- NFR-014: Additional file-selection rules should be possible without redesigning the application.
- NFR-015: Additional naming strategies should be possible without changing unrelated functionality.
- NFR-016: The core functionality must be independent of the user interface.

## 5. Technical Constraints

- The primary programming language will be Python (version Python 3.11+).
- Python's standard library will be preferred wherever practical.
- External dependencies should be introduced only when they provide meaningful benefits.
- Git and GitHub will be used for version control and source-code management.
- Pytest will be used for automated testing.

## 6. Initial Acceptance Criteria

The initial implementation will be considered successful when:

1. A user can specify a directory.
2. The application can discover eligible files.
3. Recursive scanning works correctly.
4. Files are renamed using their immediate parent directory names.
5. The original filename and extension are preserved.
6. Leading zeros and decimal episode numbers remain unchanged.
7. Preview mode displays proposed changes without modifying files.
8. Existing files are never overwritten.
9. Naming collisions are identified and reported.

## 7. Example Behaviour

Given the following directory structure:

```text
Breaking Bad/
├── 01.mp4
├── 02.mp4
├── 07.5.mp4
└── 12.5.mp4
```

The default naming strategy should produce:

| Original filename | Proposed filename |
|---|---|
| `01.mp4` | `Breaking Bad - 01.mp4` |
| `02.mp4` | `Breaking Bad - 02.mp4` |
| `07.5.mp4` | `Breaking Bad - 07.5.mp4` |
| `12.5.mp4` | `Breaking Bad - 12.5.mp4` |

For recursive processing, the immediate parent directory must be used.

For example:

```text
Breaking Bad/
└── Season 01/
    └── 01.mp4
```

The proposed filename must be:

```text
Season 01 - 01.mp4
```

It must not use the higher-level `Breaking Bad` directory as the prefix.

## 8. Scope and Future Considerations

The initial implementation will focus on safe file discovery, filename generation and renaming.

Potential future enhancements include:

- Undoing previous renaming operations.
- Additional filename templates.
- More advanced episode-number extraction.
- Processing multiple root directories.
- Exporting operation reports.
- Graphical user interface enhancements.
- Application packaging and distribution.

These enhancements are not mandatory for the initial implementation and may be prioritised as the project develops.
