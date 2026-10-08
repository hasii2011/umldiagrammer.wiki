# Release Notes 0.5.1

## High-Level Summary

This is a **feature enhancement and stability release**.  It introduces:

-   An automated GitHub Actions CI build and packaging workflow,
-   Incorporates the UML Extensions preferences panel
-   Adds an application restart workflow for configuration updates
-   enhances toolbar icon sizing and
-   Addresses layout routing and project file history bugs.

### 1.  GitHub Actions CI Build & Notarization
Added a full CI workflow for automated testing, bundling, and macOS artifact generation, ensuring reliable distribution builds.

### 2.  UML Extensions Preferences Integration
Added the UML Extensions preferences panel to the application preferences dialog. This enables configuration of layout algorithm parameters and force-directed routing directly from the UI.

### 3.  Application Restart Mechanism
Implemented an in-app restart prompt and workflow to automatically reload the application when visual preferences and settings that require a clean restart are changed.

### 4.  Toolbar & Icon Sizing Enhancements
Added support for new toolbar icon dimensions and improved toolbar layout integration with updated UI components.

### 5.  Layout Algorithm & Link Fixes
Resolved an issue where:

-   Sugiyama Layout did not correctly recreate links post-layout
-   Introduced an undo option for Sugiyama layout operations,
-   Eliminated duplicate associations when reverse engineering Python code.

### 6.  File History Correction
Fixed a bug where saving a new project with "Save As" incorrectly placed the default project name into the recent file history.

## Detailed Issue List

This is a summary of all issues closed for this release.

### umldiagrammer

* [#82](https://github.com/hasii2011/umldiagrammer/issues/82): Create a CI Build (Infrastructure)
* [#81](https://github.com/hasii2011/umldiagrammer/issues/81): Save new project places incorrect entry in file history (bug)
* [#80](https://github.com/hasii2011/umldiagrammer/issues/80): Need the UML Extensions Preferences Panel (enhancement)
* [#79](https://github.com/hasii2011/umldiagrammer/issues/79): Implement restart mechanism
* [#78](https://github.com/hasii2011/umldiagrammer/issues/78): Incorporate new toolbar icon size (enhancement, Dependency Updates)

### umlshapes

* [#118](https://github.com/hasii2011/umlshapes/issues/118): Update codeallyadvanced (Unit Tests)
* [#117](https://github.com/hasii2011/umlshapes/issues/117): Update ShapesMovedCommand to allow alternate name (Functionality Update)

### umlextensions

* [#28](https://github.com/hasii2011/umlextensions/issues/28): Update critical dependencies (Dependencies)
* [#27](https://github.com/hasii2011/umlextensions/issues/27): Update to latest codeallyadvanced (Dependencies)
* [#26](https://github.com/hasii2011/umlextensions/issues/26): Create extensions preference panel (enhancement)
* [#25](https://github.com/hasii2011/umlextensions/issues/25): Use new py-force-directed-layout dialog (Refactor)
* [#24](https://github.com/hasii2011/umlextensions/issues/24): Update dependencies (Dependencies)
* [#23](https://github.com/hasii2011/umlextensions/issues/23): Sugiyama Layout does not correctly create links after layout (bug)
* [#22](https://github.com/hasii2011/umlextensions/issues/22): Put in an "undo" option for Sugiyama layout (enhancement)
* [#14](https://github.com/hasii2011/umlextensions/issues/14): InputPython extension seems to duplicate some associations (bug)
* [#6](https://github.com/hasii2011/umlextensions/issues/6): IExtensionsFacade getSelectedUmlShapes not needed (Refactor)
* [#5](https://github.com/hasii2011/umlextensions/issues/5): ExtensionsFacade need not be Abstract (Refactor)

### orthogonal

* [#25](https://github.com/hasii2011/orthogonal/issues/25): Update main documentation (documentation)
* [#24](https://github.com/hasii2011/orthogonal/issues/24): Update Dependencies

### py-force-directed-layout

* [#30](https://github.com/hasii2011/py-force-directed-layout/issues/30): Get latest codeallyadvanced widgets (API Update, Dependencies)
* [#29](https://github.com/hasii2011/py-force-directed-layout/issues/29): Create standard configuration panel here (enhancement)
* [#28](https://github.com/hasii2011/py-force-directed-layout/issues/28): Update Configuration Max Value (enhancement)
* [#27](https://github.com/hasii2011/py-force-directed-layout/issues/27): Fix README (documentation)
* [#26](https://github.com/hasii2011/py-force-directed-layout/issues/26): Fix CI Build (Update Infrastructure)
* [#25](https://github.com/hasii2011/py-force-directed-layout/issues/25): Fix typo Configuration (enhancement, DRY)
* [#24](https://github.com/hasii2011/py-force-directed-layout/issues/24): Stop using DialSelector (Refactor)
* [#22](https://github.com/hasii2011/py-force-directed-layout/issues/22): Code not using configuration values for minMaxX and minMaxY (bug)

### code-ally-advanced

* [#41](https://github.com/hasii2011/code-ally-advanced/issues/41): Incorporate new components (enhancement, UI Usability)
* [#40](https://github.com/hasii2011/code-ally-advanced/issues/40): Update dependencies (Update dependencies)
* [#39](https://github.com/hasii2011/code-ally-advanced/issues/39): Modernize the DirectorySelector widget (UI Usability)
* [#38](https://github.com/hasii2011/code-ally-advanced/issues/38): Update DualSpinnerControl to maintain better sizes (UI Usability)
* [#37](https://github.com/hasii2011/code-ally-advanced/issues/37): Re-implement a dial control (enhancement, UI Usability)
* [#36](https://github.com/hasii2011/code-ally-advanced/issues/36): Do new version Note Link icon for the other 2 styles (wontfix, UI Usability)
* [#35](https://github.com/hasii2011/code-ally-advanced/issues/35): Add extra size icon for toolbar (UI Usability)
