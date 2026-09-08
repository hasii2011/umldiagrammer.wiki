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
