# Release Notes 0.6.0

## High-Level Summary

This is a **major feature, user experience, and stability release**. It introduces:

- Complete Sequence Diagram authoring with save and reload support,
- Full undo and redo fidelity for multi-shape dragging and automated layouts,
- Link routing that preserves intermediate bends when moving connected shapes, and
- Smoother rendering and reliable shape resizing across the UML frame.

### 1. Sequence Diagram Modeling, Interaction, Save & Reload

- **Execution Specifications**: Added full support for Sequence Diagram execution specifications and lifelines that scale naturally.
- **Save & Reload**: Added complete save and reload support for sequence diagrams to and from project files.
- **Interactive Editing & Controls**:
  - Added a toolbar split-button dropdown and Sequence Diagram right-click context menu for switching across all five message types (`Synchronous`, `Asynchronous`, `Return`, `Lost`, `Found`) and all six combined fragment operators (`loop`, `alt`, `opt`, `par`, `break`, `critical`), with sticky multi-element creation and `Escape` cancellation.
  - Interactive combined fragment placement (`CommandCreateSDCombinedFragment`) opening `DlgEditCombinedFragment` with operator-appropriate default guards (`[condition]` / `[else]` for `alt`), snapping vertically to lifeline time steps, ordering fragments behind lifelines so enclosed lifelines remain clickable, and supporting undo and redo.
  - Context-sensitive right-click editing on existing Sequence Diagram shapes (`Edit Message...` populated with existing diagram message names, live `Change Message Type`, `Edit Combined Fragment...`, and `Rename Instance...`).
  - Interactive sequence diagram instance creation (`CommandCreateSDInstance`) with full undo and redo support.
  - Interactive message creation between lifelines with automatic execution specification generation and lifeline auto-growth.
  - Supports interactive editing of combined fragment operators (`alt`, `opt`, `loop`, `par`, `break`, `critical`) and operand guard conditions.
  - Enabled keyboard (Escape) and mouse dismissal for sequence message editing dialogs.
  - Prevented moving Lost or Found messages from shortening or collapsing diagram lifelines.
  - Directly opens the message editor on double-clicking a sequence message label.
  - Fixed crashes when dragging selected sequence diagram shapes.
  - Added full Undo/Redo support for sequence diagram message creation (`CreateSDMessageCommand`) and Cut/Delete + Undo/Redo support for `UmlSDInstance`, `UmlSDCombinedFragment`, and `UmlSDExecution`, and ensured sequence diagram creation and sizing mark frames as modified.

### 2. Rendering Stability & Shape Resizing Fixes

- **Shape Resizing**: Fixed errors when interactively resizing shapes in the UML frame.
- **Rendering Performance**: Updated the internal drawing subsystem for smoother rendering and improved display reliability.

### 3. Link Bend Preservation & Full Undo/Redo

- **Moving Connected Shapes**: Preserves intermediate bends and line endpoints when dragging connected shapes together, keeping links intact.
- **Complete Undo/Redo**: Restores all link bends, intermediate points, and line routing to their exact prior positions on undo and redo.
- **Automated Layout Undo**: Fully supports undo and redo for automated layout arrangements (such as Diagram Arranger and Sugiyama layout).

### 4. Layout Algorithms & Routing Enhancements

- **Hierarchical Layout (Sugiyama)**: Improved hierarchical layout with more accurate node ordering, clean link routing, and elimination of leftover line handles.
- **Orthogonal Routing**: Improved orthogonal routing calculations so links reliably connect to the nearest shape edge without errors.
- **Diagram Arranger**: Centered and balanced automatic layout positioning across the UML frame.

### 5. UML Frame Usability & UI Polish

- **Status Bar & Tool Guidance**: Preserved active tool instructions on the status bar by preventing toolbar hover and leave events from inadvertently clearing prompts.
- **Action Architecture**: Decoupled sequence diagram action handling and lollipop interface creation from the main application frame, routing them directly through `ActionSupervisor` via pub/sub, and streamlined `UmlDiagrammerAppFrame` initialization.
- **Implement Interface**: Added clear guidance and error prevention when creating or naming interfaces for a class.
- **Popup Menus**: Corrected right-click context menu positioning so menus appear at the cursor position even on scrolled UML frames.
- **Use Case Diagrams**: Removed inappropriate cardinality labels from links between Actors and Use Cases.
- **Grid Snapping**: Aligns shapes accurately to the grid across the entire UML frame.
- **Window Geometry Persistence**: Verified that application startup height no longer grows on exit and removed the obsolete `HACK_ADJUST_EXIT_HEIGHT` workaround.

---

## Detailed Issue List

This is a summary of all issues closed for this release across ecosystem repositories (since 2026-10-12).

### umldiagrammer

* [#89](https://github.com/hasii2011/umldiagrammer/issues/89): Make "sticky" SD creation an preference (enhancement)
* [#88](https://github.com/hasii2011/umldiagrammer/issues/88): Refactor lollipop creation to route directly through ActionSupervisor (Refactor)
* [#87](https://github.com/hasii2011/umldiagrammer/issues/87): Advanced Sequence Diagram Creation and Modification (enhancement)
* [#86](https://github.com/hasii2011/umldiagrammer/issues/86): Upgrade to umlshapes 5.4.0 and integrate Sequence Diagram layout & type fixes (Dependencies, mypy, Refactor)
* [#85](https://github.com/hasii2011/umldiagrammer/issues/85): Integrate updated ShapesMovedCommand (enhancement)
* [#84](https://github.com/hasii2011/umldiagrammer/issues/84): Sequence diagram creation (enhancement)
* [#3](https://github.com/hasii2011/umldiagrammer/issues/3): Startup Size height grows by 16 pixels on each exit (bug)

### umlmodel

* [#8](https://github.com/hasii2011/umlmodel/issues/8): Implement SDExecution (enhancement)
* [#7](https://github.com/hasii2011/umlmodel/issues/7): Remove UI attribute from SDInstance (Refactor)

### umlshapes

* [#148](https://github.com/hasii2011/umlshapes/issues/148): Migrate CommandCreateLollipopInterface into umlshapes.commands (Refactor, Functionality Update)
* [#147](https://github.com/hasii2011/umlshapes/issues/147): Support Cut and Delete for UmlSDInstance, UmlSDCombinedFragment, and UmlSDExecution (bug, Functionality Update)
* [#146](https://github.com/hasii2011/umlshapes/issues/146): Ensure Sequence Diagram shape creation and sizing set frameModified (bug, Functionality Update)
* [#145](https://github.com/hasii2011/umlshapes/issues/145): Submit undoable CreateSDMessageCommand from SDMessageCreationHandler (enhancement, Functionality Update)
* [#144](https://github.com/hasii2011/umlshapes/issues/144): Migrate CommandCreateSDInstance and CommandCreateSDCombinedFragment into umlshapes.commands (Refactor, Functionality Update)
* [#143](https://github.com/hasii2011/umlshapes/issues/143): Sequence Diagram commands, frameModified tracking, and Cut/Delete support (enhancement, Functionality Update)
* [#142](https://github.com/hasii2011/umlshapes/issues/142): Need a common place for the sequence diagram layout helper (Functionality Update)
* [#141](https://github.com/hasii2011/umlshapes/issues/141): Regression from #133: Interactive shape resizing passes floats to wx.DC.SetClippingRegion causing TypeError (bug)
* [#140](https://github.com/hasii2011/umlshapes/issues/140): Lollopop interface enhancement (enhancement, Functionality Update)
* [#139](https://github.com/hasii2011/umlshapes/issues/139): Bug when selecting the created interface name (bug)
* [#138](https://github.com/hasii2011/umlshapes/issues/138): Preserve link intermediate bend points and endpoints when dragging connected shapes together (bug)
* [#137](https://github.com/hasii2011/umlshapes/issues/137): ShapesMovedCommand Undo/Redo does not restore link intermediate control points (bends) (bug)
* [#136](https://github.com/hasii2011/umlshapes/issues/136): <Refactor>[Typing]: Fix type checking errors following mypy upgrade (Refactor)
* [#135](https://github.com/hasii2011/umlshapes/issues/135): Generalize movable shape parameter typing in UmlFrame and ShapeMoveInfo (Refactor)
* [#134](https://github.com/hasii2011/umlshapes/issues/134): Refactor rubber-band selection lifecycle in UmlFrame to eliminate Optional[ShapeSelector] (Refactor)
* [#133](https://github.com/hasii2011/umlshapes/issues/133): Discard umlshapes.lib.ogl (Refactor, Functionality Update)
* [#132](https://github.com/hasii2011/umlshapes/issues/132): Add DlgEditCombinedFragment dialog for interactive editing of SD combined fragments (enhancement, Functionality Update, UI Usability)
* [#131](https://github.com/hasii2011/umlshapes/issues/131): Fix dialogs (enhancement)
* [#130](https://github.com/hasii2011/umlshapes/issues/130): Ensure UmlSDMessageEventHandler releases mouse capture and DlgEditSDMessage supports keyboard/mouse dismissal (bug, enhancement, Functionality Update)
* [#129](https://github.com/hasii2011/umlshapes/issues/129): UmlBaseEventHandler does not handle dragging of SD shapes (bug)
* [#128](https://github.com/hasii2011/umlshapes/issues/128): UmlSDMessageEventHandler._growLifeLinesIfNeeded collapses lifelines when dragging Lost or Found messages (bug)
* [#125](https://github.com/hasii2011/umlshapes/issues/125): Migrate virtual environment to pyenv-3.13.18
* [#124](https://github.com/hasii2011/umlshapes/issues/124): UmlSDMessageLabel missing pub-sub engine wiring and double-click edit delegation (bug)
* [#123](https://github.com/hasii2011/umlshapes/issues/123): Fix pubsub/umlframe goof in sd shape constructors (bug, Functionality Update)
* [#122](https://github.com/hasii2011/umlshapes/issues/122): SDExecution Domain Model Integration (enhancement)
* [#120](https://github.com/hasii2011/umlshapes/issues/120): Make sequence diagram draw correctly (enhancement)
* [#119](https://github.com/hasii2011/umlshapes/issues/119): Use common control from codeallyadvanced (TODO)
* [#109](https://github.com/hasii2011/umlshapes/issues/109): The UmlClassMenuHandler does not position popup correctly (bug)
* [#89](https://github.com/hasii2011/umlshapes/issues/89): Link from Actor to use case should not have cardinality (bug)
* [#71](https://github.com/hasii2011/umlshapes/issues/71): Snaps to grid does not visually work for us (bug)
* [#56](https://github.com/hasii2011/umlshapes/issues/56): Write technical documentation on how cut/copy/paste works 📝 (documentation)
* [#2](https://github.com/hasii2011/umlshapes/issues/2): Look at TODO in UmlClassEventHandler.OnLeftClick (TODO)

### umlio

* [#21](https://github.com/hasii2011/umlio/issues/21): Fix mypy warnings/errors (Dependencies, API Update)
* [#20](https://github.com/hasii2011/umlio/issues/20): DeSerialize Sequence Diagrams (enhancement, API Update)
* [#19](https://github.com/hasii2011/umlio/issues/19): Serialize Sequence Diagrams (enhancement, API Update)

### umlextensions

* [#40](https://github.com/hasii2011/umlextensions/issues/40): Update ShapesMovedCommand calls to track link bend and endpoint positions for undo/redo (bug, enhancement)
* [#38](https://github.com/hasii2011/umlextensions/issues/38): Fix SugiyamaGlobals.cmpBarycenter sort key function and type safety (bug)
* [#37](https://github.com/hasii2011/umlextensions/issues/37): Refactor Sugiyama (Refactor)
* [#36](https://github.com/hasii2011/umlextensions/issues/36): Demo Visualizer for Sugiyama Layout (enhancement)
* [#35](https://github.com/hasii2011/umlextensions/issues/35): Improve Diagrammer Arranger layout positioning (bug, enhancement)
* [#34](https://github.com/hasii2011/umlextensions/issues/34): [Bug][Orthogonal Routing]: Replace exact-equality side check in whichConnectorSide with minimum edge distance (bug)
* [#33](https://github.com/hasii2011/umlextensions/issues/33): [Bug][Orthogonal Layout]: Fix ShowModal ID_OK check and stale selection control points after layout
* [#32](https://github.com/hasii2011/umlextensions/issues/32): [Bug][Sugiyama]: Clear intermediate line control points, use control.position, and finalize handles/labels
* [#31](https://github.com/hasii2011/umlextensions/issues/31): Upgrade dependencies & mypy 2.4.1 and resolve wxPython/umlshapes typing & API compatibility issues (Dependencies)
* [#30](https://github.com/hasii2011/umlextensions/issues/30): [Investigate][Links]: Audit ordering and interaction between addLineControlPoint / InsertLineControlPoint and addLink (bug)

### orthogonal

* [#27](https://github.com/hasii2011/orthogonal/issues/27): Demo Program FlowNet and Orthogonal (enhancement)
* [#26](https://github.com/hasii2011/orthogonal/issues/26): Demo Program for DoublyConnectedEdgeList.py (enhancement)
