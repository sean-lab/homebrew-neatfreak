<div align="center">
  <img src="images/icon.png" width="88" height="88" alt="NeatFreak icon">
  <h1>NeatFreak</h1>
  <p><strong>A little order. A lot of calm.</strong></p>
  <p>Explore your files, understand folder sizes, and preview what matters.<br>A native file utility for your Mac.</p>
  <p>
    <img src="https://img.shields.io/badge/macOS-14%2B-1677FF?style=flat-square" alt="macOS 14 and later">
    <img src="https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-Universal-454545?style=flat-square" alt="Universal app for Apple Silicon and Intel">
    <img src="https://img.shields.io/badge/release-0.2.25%20preview-805AD5?style=flat-square" alt="0.2.25 preview">
  </p>
  <p><a href="#install">Install</a> · <a href="#made-for-your-workflow">Features</a> · <a href="https://github.com/sean-lab/homebrew-neatfreak/releases">Releases</a> · <a href="README.ko.md">한국어</a></p>
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/neatfreak-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/neatfreak-light.png">
  <img src="images/neatfreak-light.png" alt="NeatFreak demo workspace with fictional folders, recursive sizes, and file types" width="1240">
</picture>

<p align="center"><sub>Rendered from NeatFreak UI components with fictional demo data. No personal files or desktop captures.</sub></p>

## Made for your workflow

| Explore | Understand | Take action |
| :--- | :--- | :--- |
| Move between folders with history (also with a mouse's back and forward buttons or a three-finger swipe), **Recent Folders** in the Go menu, parent navigation, and an editable path. Keep favorite folders in the sidebar, drag to reorder them, and drop files onto them. Open a folder in Terminal, iTerm, or another terminal app. Search file names across all subfolders, or the text inside files, from the search field. See every photo and video below a folder on a **Photos** timeline by month, dated from their file names, and jump to any month; photos in the cloud stay there. | Calculate folder sizes, including files inside subfolders. See the 100 largest files and folders across all subfolders. See where the space went on a **Disk map**: it names what takes the most room, with a button to select it, and a legend gives each color its kind. Double-click a folder to go deeper, and select any block to trash it or show it in Finder. Find the build output, dependencies and tool caches below a folder under **Developer caches**, such as node_modules, Rust targets, Xcode's DerivedData and the npm or Gradle caches, and trash what you don't need; they come back when a build needs them. See how much space is left on the volume. On **My Mac**, one Check shows how much you can free: the Trash, developer caches in your home folder, Downloads not used for 6 months and duplicates in Downloads, with large files to review, each with a button that opens those items. See how much the **Trash** holds at the bottom of the sidebar, flagged in orange when it is worth emptying; its size needs Full Disk Access, otherwise its number of items shows. | Select a range or several files and copy, move, duplicate, or trash them together. Drag files into folders to move them (onto another drive, or with Option held, they are copied, as in Finder), out to other apps or the Trash, or drop external files in to copy them. Rename several items at once: replace text, add text, or number them, with a preview. Add or remove Finder **tags**, see them as colored dots, and show only a folder's items with one tag from the sidebar. Show the items of a folder such as Downloads **not used recently**, for 3 months, 6 months or a year, by when they were last opened, changed or added, and trash them together. Find a folder's **duplicates**, the extra copies such as "report (2).pdf" with the same contents as another file, and trash them while one of each stays. Undo any move, copy, rename, tag change, Trash, or new item with ⌘Z. |
| Each file shows its type icon beside its name, and each app its own, as in Finder. Sort by column headers and adjust columns and side panels; the sort order and list or grid view are remembered. Apps and document packages open as in Finder, and **Show Package Contents** goes inside. Right-click a folder or file in Finder and choose **Open in NeatFreak** (under Services when Finder groups them), or drop a folder on the Dock icon. | Reuse cached size results while navigating and react to filesystem changes. | Preview supported files in the right panel, drag the preview taller or shorter, and choose an app with **Open With**. Compress items into a zip, and extract zip and tar archives next to them. |
| Open iCloud Drive and cloud folders such as OneDrive, Dropbox, and Google Drive from **Cloud** in the sidebar, and mounted network volumes from **Network**, with an eject button. | In folders with online-only files, see the size on this Mac next to the size including the cloud, see where each item's contents are in the **Status** column, and rank the largest files and folders either way. | Online-only files download only when you ask: previews and grid tiles use the cloud's thumbnails, **Download original** brings a file down, content search skips them, and copying, moving out of the cloud, compressing, or extracting asks first. Files that can't go to the Trash are deleted only after you confirm. In cloud folders, downloaded files that were only a look are marked, and **Remove Download** takes their downloads off your Mac while the files stay in the cloud. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/neatfreak-diskmap-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/neatfreak-diskmap-light.png">
  <img src="images/neatfreak-diskmap-light.png" alt="NeatFreak disk map of a fictional home folder, naming its largest folder above a legend of colors" width="1240">
</picture>

<p align="center"><sub>The disk map, rendered with fictional demo data.</sub></p>

Create folders and empty files from the **+** button or context menu. Browse **All items**, **Folders**, or **Files**, with file types grouped under Files. Wide lists scroll horizontally when the preview panel is open. In Git repositories, the right panel shows the current branch, remotes, and a colored commit graph.

**Comfortable on your Mac.** Light, dark, or system appearance. English, 한국어, 日本語, and 简体中文, including the menus macOS draws. Native keyboard shortcuts, macOS file-type icons, and VoiceOver labels for the file list and its buttons.

**Your files stay local.** No account to create and no file uploads. NeatFreak works with the files and folders you browse on your Mac. The app itself only goes online for a daily check for a new version, which you can switch off in Settings.

## Install

```sh
brew install --cask sean-lab/neatfreak/neatfreak
```

Requires **macOS 14 Sonoma or later**. One universal app supports **Apple Silicon and Intel**.

Prefer a manual download? Get the ZIP from [Releases](https://github.com/sean-lab/homebrew-neatfreak/releases), extract it, and move `NeatFreak.app` to Applications.

> **Preview release:** 0.2.25 is ad-hoc signed and not notarized by Apple. macOS may require approval in **System Settings → Privacy & Security** before opening it. This cask does not bypass Gatekeeper or change security settings.

Already installed manually? Quit NeatFreak and move the existing app out of `/Applications` before installing with Homebrew. Your documents are unaffected.

## Less reaching for the mouse

| Shortcut | Action |
| :--- | :--- |
| `↑` / `↓` | Move the file selection |
| Type a name | Select the first item whose name starts with what you type |
| `⌘` + click / `⇧` + click | Add to selection / select a range |
| `⌘A` / `⌥⌘A` | Select all visible items when the file list has focus / clear the selection |
| `⌘D` | Duplicate the selected items |
| `⌘[` / `⌘]` | Go back / forward |
| `⌘↑` | Open the enclosing folder |
| `⇧⌘G` | Edit the folder path; press Return to go |
| `⌃⌘T` | Add the selected folders, or the current one, to Favorites |
| `⌘F` | Search; choose this folder or all subfolders, names or contents. Esc clears the search |
| `⇧⌘N` | Create a folder |
| `⌃⌘N` | Create a folder and move the selected items into it |
| `⌘R` | Refresh the folder |
| `⌘Z` / `⇧⌘Z` | Undo / redo the last file operation |
| `⌘,` | Open Settings |

Double-click the title-bar path to edit it. While editing, use arrow keys to choose a folder suggestion, Tab to complete the path, and Return to navigate. Double-click the empty title-bar area to zoom the window, or whatever your Mac's title-bar double-click setting says.

## Keep it up to date

NeatFreak tells you when a new version is out: the Settings row in the sidebar shows **Update**, and **Settings › Updates** has the details. To update:

```sh
brew update
brew upgrade --cask sean-lab/neatfreak/neatfreak
```

To remove the app:

```sh
brew uninstall --cask neatfreak
```

Preferences are retained. To also remove saved preferences and locations, use `brew uninstall --cask --zap neatfreak`.

## A note about folder sizes

Sizes represent **logical file sizes**, not physical disk space used. APFS clones and sparse files can make those numbers differ. Totals may be partial when macOS denies access to a folder; a size scan does not grant additional filesystem permissions.

## Project & support

Built by **sean** · [seanlab@gmail.com](mailto:seanlab@gmail.com)

Found a problem or have an idea? [Open an issue](https://github.com/sean-lab/homebrew-neatfreak/issues) with your macOS version, app version, and steps to reproduce. Remove private file names and paths from any screenshots you share.

NeatFreak is free. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/writeforcoffee) to keep it going.

This is an independently maintained Homebrew tap containing installation definitions and binary releases. The application source repository remains private; this is not an official Homebrew cask.
