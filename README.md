# SpaceLens

**See what takes up space and track how it changes.**

SpaceLens is a cross-platform desktop app for exploring local storage on Windows, Linux, and macOS. Scan a folder to find large files and directories, see how space is used, and compare saved scans over time.

![SpaceLens Explorer showing a studio library in the directory tree, interactive treemap, details panel, and contents table](docs/images/explorer.png)

## Features

- **Overview** shows Windows drive capacity, scan progress, and recent results.
- **Explorer** lets you browse current and saved scans with a directory tree, interactive treemap, and file details.
- **Insights** shows your largest files and folders, file types, and size distribution.
- **History** lets you reopen or delete locally saved scans and set how many to keep.
- **Comparison** shows which files were added, removed, or modified and which folders grew or shrank between two scans of the same folder.
- **Trends** charts size, file count, and folder count across compatible scans.

## Screenshots

The screenshots show four scans of the same example studio library.

| Overview                                                                                                   | Insights                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| ![Overview with Windows drive capacity, the folder scan panel, and recent scans](docs/images/overview.png) | ![Insights with scan totals and a file category chart for the studio library](docs/images/insights.png) |

| Scan History                                                                                                | Storage Trends                                                                                             |
| ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| ![History listing four completed studio library scans with the latest scan marked](docs/images/history.png) | ![Storage Trends showing logical size across four observations in one scan series](docs/images/trends.png) |

| Comparison Summary                                                                                                         | Detailed Changes                                                                                                           |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| ![Comparison summary with observed size and count differences and file change classifications](docs/images/comparison.png) | ![Detailed file changes with added, removed, and modified rows and their signed byte differences](docs/images/changes.png) |

## Getting started

Use [Run locally](#run-locally) to start SpaceLens or build the package for your operating system.

1. Launch **SpaceLens** in development mode or open the package built for your platform.
2. Select **Scan Folder** on Overview and choose a directory.
3. Open **Explorer** or **Insights** when the scan completes. Scan the same folder again to compare results under **History**.

## Run locally

Use Git, npm, and Node.js **22.22.2 or later in the 22.x line**, or **24.15.0 or later in the 24.x line**.

```sh
git clone https://github.com/byndzieyes/SpaceLens.git
cd SpaceLens
npm ci
npm run dev
```

To preview the production application, build it and then start Electron.

```sh
npm run build
npm start
```

To create a package, run the command for your target platform.

```sh
npm run build:win    # Windows x64: NSIS (.exe)
npm run build:linux  # Linux: AppImage, snap, deb
npm run build:mac    # macOS: DMG
```

The app bundles are written to `out/` and the platform packages to `dist/`.

## Technology and architecture

SpaceLens uses Electron, React, and TypeScript, with Tailwind CSS for styling and D3 hierarchy for treemap layout. electron-vite builds the app, and electron-builder creates platform packages.

The React interface calls Electron's main process through a typed preload API. A background worker scans folders without changing files. A separate worker handles SQLite, which stores completed scans and serves analysis queries.

## Testing

Vitest and Testing Library cover scanning, snapshot storage, comparison queries, and UI interactions. Main application testing was performed on Windows x64.

```sh
npm test
npm run typecheck
npm run lint
```

## Known limitations

- Comparison uses file metadata and does not detect renames. Inaccessible files can leave a scan partial and some changes indeterminate.
- Preparing a large comparison can take several seconds. Scanning and comparison preparation run separately.
- Snapshot sizes reflect logical file size. Trends shows up to 100 recent scans per compatible series.
