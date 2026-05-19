# Release Notes 0.4.0

This is a summary of all issues closed for this release.

## High-Level Summary

The latest release focuses on three areas:

### 1. UI & UX Modernization
- **Themed Toolbars:** Introduced support for multiple icon themes, including Neumorphic and Minimalist Glyph sets.
- **Mac OS Integration:** Generated new Mac-like icons to provide a more native look and feel on macOS.
- **Icon Refinement:** Updated several key icons (Lollipop, DefaultPreferences) and fixed alignment issues in the Neumorphic set.

### 2. Enhanced Diagramming Capabilities
- **Layout Algorithms:** Implemented a new general-purpose layout tool based on network algorithms and force-directed layouts.
- **Diagram Arranger Wizard:** Built a new wizard to allow dynamic selection of diagram arrangement algorithms.  Incorporated the ability to undo the layout in order to try a new layout based on different configuration paramters
- **Improved Shape Handling:** Refactored shape creation commands into `umlshapes`, added support for tracking moved positions, and implemented line optimization for links.

### 3. Core Infrastructure & Maintainability
- **Refactoring:** Tackled technical debt by breaking down "God Classes" (e.g., `UmlUtils`), removing homegrown dependencies in favor of standard libraries (e.g., `SemanticVersion`), and unifying Wizard code.
- **Bug Fixes:** Resolved critical issues related to diagram refresh logic, link control point updates, and text deletion/cutting bugs.
- **Dependency Management:** Synchronized and upgraded core dependencies across the entire project suite.

---

## Detailed Issue List

### umldiagrammer
- [#60](https://github.com/hasii2011/umldiagrammer/issues/60): Get latest umlextensions (Dependency Updates)
- [#59](https://github.com/hasii2011/umldiagrammer/issues/59): Use new Gemini generated Mac like icons (UI Usability)

### code-ally-advanced
- [#33](https://github.com/hasii2011/code-ally-advanced/issues/33): Neuromorphic icon set does not match standard (UI Usability)
- [#32](https://github.com/hasii2011/code-ally-advanced/issues/32): I need an alternate version of UML Lollipop Icon (UI Usability)
- [#31](https://github.com/hasii2011/code-ally-advanced/issues/31): I need an alternate version of DefaultPreferences Icon (enhancement, UI Usability)
- [#30](https://github.com/hasii2011/code-ally-advanced/issues/30): Missing typing and namespace markers in the resources namespace (bug)
- [#29](https://github.com/hasii2011/code-ally-advanced/issues/29): Generate new OSX L&F diagrammer tool bar icons (enhancement)
- [#28](https://github.com/hasii2011/code-ally-advanced/issues/28): Make Mystic block but not modal (enhancement)
- [#27](https://github.com/hasii2011/code-ally-advanced/issues/27): Update MysticStepBase (enhancement)
- [#26](https://github.com/hasii2011/code-ally-advanced/issues/26): Make Wizard code in pyfabricate common (DRY)

### code-ally-basic
- [#39](https://github.com/hasii2011/code-ally-basic/issues/39): Remove homegrown SemanicVersion (DRY, Deprecated)

### umlextensions
- [#21](https://github.com/hasii2011/umlextensions/issues/21): Build Wizard to select diagram arranger (enhancement)
- [#20](https://github.com/hasii2011/umlextensions/issues/20): Update dependencies (Dependencies)
- [#18](https://github.com/hasii2011/umlextensions/issues/18): Create a dialog for Diagram Arranger tool to allow dynamic algorithm selection (enhancement)
- [#19](https://github.com/hasii2011/umlextensions/issues/19): Build a UI command to save all positions of current shapes (enhancement)
- [#16](https://github.com/hasii2011/umlextensions/issues/16): Buiild general purpose layout tool based on network algorithms (enhancement)
- [#15](https://github.com/hasii2011/umlextensions/issues/15): Implement force directed layout tool

### umlshapes
- [#105](https://github.com/hasii2011/umlshapes/issues/105): Hard code Minimalist Glyph for now (UI Usabililty)
- [#103](https://github.com/hasii2011/umlshapes/issues/103): Fix bug in UMLPreferences (bug)
- [#100](https://github.com/hasii2011/umlshapes/issues/100): Keep track of which positions moved (enhancement)
- [#97](https://github.com/hasii2011/umlshapes/issues/97): Remove # noqa from len(NewType) expressions (Refactor)
- [#96](https://github.com/hasii2011/umlshapes/issues/96): Create BasicUtils
- [#94](https://github.com/hasii2011/umlshapes/issues/94): UmlUtils is becoming a "God Class" (Refactor)
- [#93](https://github.com/hasii2011/umlshapes/issues/93): Moving link control point location does not send diagram changed message (bug)
- [#92](https://github.com/hasii2011/umlshapes/issues/92): Edit of association labels does not issue diagram changed message (bug)
- [#91](https://github.com/hasii2011/umlshapes/issues/91): Implement a version of UmlLink.OptimizeLine (enhancement)
- [#90](https://github.com/hasii2011/umlshapes/issues/90): Fix BaseLinkCommand._createLink (enhancement)
- [#88](https://github.com/hasii2011/umlshapes/issues/88): UmlText Bug on Delete/Cut (bug)
- [#87](https://github.com/hasii2011/umlshapes/issues/87): Need 2 more commands for Use case diagrams (enhancement)
- [#86](https://github.com/hasii2011/umlshapes/issues/86): Move create shape commands from UML Diagrammer to here (Functionality Update)
- [#83](https://github.com/hasii2011/umlshapes/issues/83): Implemement a "real" diagram refresh() method (enhancement)

### umlio
- [#15](https://github.com/hasii2011/umlio/issues/15): Update dependencies (Dependencies, API Update)
- [#14](https://github.com/hasii2011/umlio/issues/14): Fix TODO in XmlLinksToUmlLinks (API Update)
- [#13](https://github.com/hasii2011/umlio/issues/13): Need to update data model once link is created (enhancement)

### orthogonal
- [#23](https://github.com/hasii2011/orthogonal/issues/23): Licensing (documentation)

### py-force-directed-layout
- [#20](https://github.com/hasii2011/py-force-directed-layout/issues/20): Upgrade for new UML Diagrammer (API Update)
