# Release Notes 0.5.0

## High-Level Summary
This is a **stability and correctness release**. The release addresses incorrect creation of various link types.

### 1. Link Creation
Note links and interface links could not be manually created. Also, edits to association names and cardinality values were not correctly persisted.

### 2. Incorrect Class Stereotype Persistence
Marking a stereotype on a class was not persisted and thus not reloaded.

### 3. Diagram Modified Indicator Corrected
Editing association labels did not cause the project to be marked as dirty. The end-user could not save edits.

## Detailed Issue List

This is a summary of all issues closed for this release.

### umldiagrammer

* [#77](https://github.com/hasii2011/umldiagrammer/issues/77): Test moving and edit of UML association label (bug)
* [#76](https://github.com/hasii2011/umldiagrammer/issues/76): Update umlshapes version (bug, Dependency Updates)
* [#75](https://github.com/hasii2011/umldiagrammer/issues/75): UI test found issue with persistence of UMLClass stereotype (bug, UI Tests)
* [#74](https://github.com/hasii2011/umldiagrammer/issues/74): Update to latest umlshapes (bug)
* [#73](https://github.com/hasii2011/umldiagrammer/issues/73): Update codeallyadvanced (Refactor, UI Usability)
* [#72](https://github.com/hasii2011/umldiagrammer/issues/72): Upgrade to lastest wxPython (Dependency Updates)
* [#69](https://github.com/hasii2011/umldiagrammer/issues/69): About dialog does not display in dark mode (duplicate, UI Usability)
* [#67](https://github.com/hasii2011/umldiagrammer/issues/67): Exit Handlers not firing (bug)
* [#61](https://github.com/hasii2011/umldiagrammer/issues/61): Fix About Dialog in Dark Mode (bug)
* [#52](https://github.com/hasii2011/umldiagrammer/issues/52): Make UI Tests screen resolution independent (UI Tests)
* [#51](https://github.com/hasii2011/umldiagrammer/issues/51): Add .toolBarPosition and .projectTabPosition to preferences dialog (enhancement, UI Usability)

### umlmodel

* [#6](https://github.com/hasii2011/umlmodel/issues/6): Stereotype enumeration .toEnum is not complete (bug, enhancement)
* [#5](https://github.com/hasii2011/umlmodel/issues/5): General documentation update (documentation)

### umlshapes

* [#116](https://github.com/hasii2011/umlshapes/issues/116): Diagram Modified indicator not quite right (bug)
* [#115](https://github.com/hasii2011/umlshapes/issues/115): Interface Links are not correctly created (bug)
* [#114](https://github.com/hasii2011/umlshapes/issues/114): Note Links are not correctly created (bug)
* [#113](https://github.com/hasii2011/umlshapes/issues/113): Create .pyi class for UmlPreferences (enhancement)
* [#112](https://github.com/hasii2011/umlshapes/issues/112): Put in debug feature for shape names (UI Usability)

### umlio

* [#18](https://github.com/hasii2011/umlio/issues/18): Persist and reload size of Association Link Labels (API Update)
* [#17](https://github.com/hasii2011/umlio/issues/17): Not Handling stereotype serialization on model class (bug)

### code-ally-advanced

* [#34](https://github.com/hasii2011/code-ally-advanced/issues/34): Redo Note Association Link Icon (HotFix, UI Usability)

### code-ally-basic

* [#45](https://github.com/hasii2011/code-ally-basic/issues/45): Single Copilot Statement (documentation)

  