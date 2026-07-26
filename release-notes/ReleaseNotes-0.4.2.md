# Release Notes 0.4.2

## High-Level Summary

The big deal for me is this is the first time, I have released any of my applications as Apple Code Signed Disk Images

This is a **stability and correctness release**.  The release addresses broken user interactions, incorrect application states, and visual rendering defects.

### 1. Keyboard and Input Event Fixes

The Delete key was non-functional, and unsupported key codes caused errors.  The update added **Backspace** as an additional delete mapping.

### 2. Project Dirty-State and File Management

Cut/Delete operations modified diagrams without setting the dirty flag.  The internal document manager was updated to provide a single, reliable modification notification point.  Additionally, the double-click file opening action failed to enable the toolbar.  Finally, saving new projects did not update the *Recent Files* list.

### 3. Diagram Rendering and Shape Movement Correctness

Composition relationship labels were rendered at miniature sizes due to a font scaling defect.  The undo/redo system incorrectly treated UML links as independently moved shapes.  UML links are now properly exempted since they auto-adjust relative to connected shapes.

---

## Detailed Issue List

This is a summary of all issues closed for this release.

### umldiagrammer

- [#68](https://github.com/hasii2011/umldiagrammer/issues/68): Fix UmlNotebook._indicateCurrentProjectModified (wontfix, Refactor)
- [#66](https://github.com/hasii2011/umldiagrammer/issues/66): File --> Manage Project fails (Debug)
- [#65](https://github.com/hasii2011/umldiagrammer/issues/65): Delete Key does not work (bug)
- [#64](https://github.com/hasii2011/umldiagrammer/issues/64): Cut/Delete does not mark project as modified (bug)
- [#62](https://github.com/hasii2011/umldiagrammer/issues/62): Composition Labels are miniature (bug)
- [#58](https://github.com/hasii2011/umldiagrammer/issues/58): Creating new project and immediately saving does not update recent files list 🐛 (bug)
- [#57](https://github.com/hasii2011/umldiagrammer/issues/57): Double Clicking to Load file does not enable toolbar 🐛 (bug)

### umlshapes

- [#111](https://github.com/hasii2011/umlshapes/issues/111): Key code not supported (bug)
- [#110](https://github.com/hasii2011/umlshapes/issues/110): Send frame modified message (Functionality Update)
- [#108](https://github.com/hasii2011/umlshapes/issues/108): Exempt UML Links from move shape command (bug)
