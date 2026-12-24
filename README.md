# Xovi Extensions

This repo consists of multiple xovi (.qmd) extensions that are QoL improvements to the xochitl interface. 

Extensions have been tested only for the latest reMarkable OS version, though they may work on newer versions.

Beta releases are not tested nor supported.

## Installation

Installation via the [Vellum package manager](https://github.com/vellum-dev/vellum) is recommended. Dependencies are handled automatically.  

### Manual

All extensions require qt-resource-rebuilder, some will require other xovi extensions. See each extension for details. 

Instructions to install xovi can be found [here](https://github.com/asivery/rmpp-xovi-extensions). 

Download the extensions from the folder matching your reMarkable software version. 

Copy the `.qmd` files to `/home/root/xovi/exthome/qt-resource-rebuilder/` and restart xovi.

## Support

For bug reports, feature requests, and questions, go to [support.scottlabs.io/p/qmd-extensions](https://support.scottlabs.io/p/qmd-extensions).

## Compatibility

<details>
<summary>Compatibility table</summary>

<!-- compat:begin -->
| File | reMarkable 1 | reMarkable 2 | Paper Pro | Paper Pro Move | Paper Pure |
| ---- | :----------: | :----------: | :-------: | :------------: | :--------: |
| **createDocumentFromPages.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **createPagesPaperProSize.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **createPagesRM2Size.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **defaultTemplate.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **disableInfiniteScroll.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **disableSelectionAutoScroll.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **duplicateAnnotatedPages.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **ebook-font-size-picker.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **filterAnnotatedPages.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **fixBatteryIndicator.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **fixLightIndicatorGap.qmd** | ❌ | ❌ | ✅ | ✅ | ❌ |
| **ghostbuster.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **hideDevModeIcon.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **hideHyperlinkBackButton.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **hideZoomIndicator.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **link-touch-targets.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **miniLightSleep.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **nav-sidebar-scroller.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **penLayerMemory.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **preventNotebookZoomOut.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **quickSettingsBluetooth.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **quickSettingsClockSerif.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **quickSettingsScreenshot.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **quicksheetUseTemplate.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **settings-sidebar-scroller.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **settingsRmSyncRestart.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **share-button-to-menu.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **sortTemplatesRecent.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **stylusButtonEraser.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **stylusButtonUndoRedo.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **tags-button-to-menu.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **tocFromSelection.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **touchLock.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **unlockMethodsContent.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **white-ebook-margins.qmd** | ✅ | ✅ | ✅ | ✅ | ✅ |
<!-- compat:end -->

</details>

## Extensions

### betterToc
Moved to https://github.com/rmitchellscott/xovi-bettertoc

### betterTocCollapse
[![vellum](https://img.shields.io/badge/vellum-bettertoc--collapse-purple)](https://vellum.delivery/#/package/bettertoc-collapse/)


Adds chevrons to collapse / expand ToC entries based on indent.  
Requires betterToc

### createDocumentFromPages
[![vellum](https://img.shields.io/badge/vellum-create--document--from--pages-purple)](https://vellum.delivery/#/package/create-document-from-pages/)

Adds button in the More menu of Page Overview (Notebook, PDF, EPUB) to create a new document from the selected pages. EPUB pages will be exported as PDF, annotations are preserved.

Requires:
- [librarian](https://github.com/rmitchellscott/rm-librarian)
- [qt-command-executor](https://github.com/asivery/rm-xovi-extensions)
- [xovi-message-broker](https://github.com/asivery/rm-xovi-extensions)

<img src="assets/createDocumentFromPages.png" height="400"/>

### createPagesPaperProSize
[![vellum](https://img.shields.io/badge/vellum-createpages--paperpro-purple)](https://vellum.delivery/#/package/createpages-paperpro/) 

Overrides new page creation to use Paper Pro dimensions. Designed to allow better interoperability between rM2/Move and Paper Pro.  
Designed for use alongside preventNotebookZoomOut.qmd on the Move.

### createPagesRM2Size
[![vellum](https://img.shields.io/badge/vellum-createpages--rm2-purple)](https://vellum.delivery/#/package/createpages-rm2/)

Overrides new page creation to use reMarkable 2 dimensions. Designed to allow better interoperability between Move and reMarkable 2.  
Designed for use alongside preventNotebookZoomOut.qmd on the Move.

### defaultTemplate
[![vellum](https://img.shields.io/badge/vellum-default--template-purple)](https://vellum.delivery/#/package/default-template/)

Long-press a template to set it as the default, used when creating new notebooks, adding pages to notebooks/PDFs/ePUBs, and creating quicksheets.
Does not work with Meeting Notes.    
Conflicts with quicksheetUseTemplate.

<img src="assets/defaultTemplate.png" height="400"/>

### disableInfiniteScroll
[![vellum](https://img.shields.io/badge/vellum-disable--infinite--scroll-purple)](https://vellum.delivery/#/package/disable-infinite-scroll/)

Disables infinite scroll by limiting zooming and scrolling to page boundaries.
Adds two items to the Display settings to control behavior:

<img src="assets/disableInfiniteScroll-settings.png" height="150"/>

### disableSelectionAutoScroll
[![vellum](https://img.shields.io/badge/vellum-disable--selection--autoscroll-purple)](https://vellum.delivery/#/package/disable-selection-autoscroll/)

Disables the auto scrolling when moving a selection added in 3.24.

### duplicateAnnotatedPages
[![vellum](https://img.shields.io/badge/vellum-duplicate--annotated--pages-purple)](https://vellum.delivery/#/package/duplicate-annotated-pages/)

Adds an option to the Duplicate menu to duplicate only pages that have been annotated. ePUBs will be converted to PDFs.

Requires:
- [librarian](https://github.com/rmitchellscott/rm-librarian)
- [qt-command-executor](https://github.com/asivery/rm-xovi-extensions)
- [xovi-message-broker](https://github.com/asivery/rm-xovi-extensions)

<img src="assets/duplicateAnnotations.png" height="400"/>

### ebook-font-size-picker
[![vellum](https://img.shields.io/badge/vellum-ebook--font--size--picker-purple)](https://vellum.delivery/#/package/ebook-font-size-picker/)

Replaces the ebook font size buttons with a point size dropdown (8–24 pt).

<img src="assets/ebook-font-size-picker.png" height="400"/>

### filterAnnotatedPages
[![vellum](https://img.shields.io/badge/vellum-filter--annotated--pages-purple)](https://vellum.delivery/#/package/filter-annotated-pages/)

Adds a button to the Page Overview to show only pages with annotations.

<table>
  <tr>
    <td><img src="assets/filterAnnotations-all.png" height="400"/></td>
    <td><img src="assets/filterAnnotations.png" height="400"/></td>
  </tr>
</table>

### fixBatteryIndicator
[![vellum](https://img.shields.io/badge/vellum-fix--battery--indicator-purple)](https://vellum.delivery/#/package/fix-battery-indicator/)

Fixes a bug in 3.24+ with the main navigator battery icon not updating in certain cases.

### fixLightIndicatorGap
[![vellum](https://img.shields.io/badge/vellum-fix--light--indicator--gap-purple)](https://vellum.delivery/#/package/fix-light-indicator-gap/)

Removes the gap reserved for the frontlight icon when the light is off on Paper Pro and Paper Pro Move.

### ghostbuster
[![vellum](https://img.shields.io/badge/vellum-ghostbuster-purple)](https://vellum.delivery/#/package/ghostbuster/)

Triggers a full screen refresh with a 5-finger tap in documents.

### hideDevModeIcon
[![vellum](https://img.shields.io/badge/vellum-hide--dev--mode--icon-purple)](https://vellum.delivery/#/package/hide-dev-mode-icon/)

Hides the developer mode icon next to the battery icon.

### hideHyperlinkBackButton
[![vellum](https://img.shields.io/badge/vellum-hide--hyperlink--back--button-purple)](https://vellum.delivery/#/package/hide-hyperlink-back-button/)

Hides the "Back" button when clicking PDF hyperlinks.

### hideZoomIndicator
[![vellum](https://img.shields.io/badge/vellum-hide--zoom--indicator-purple)](https://vellum.delivery/#/package/hide-zoom-indicator/)

Auto-hides zoom indicator after 4 seconds (like the scrollbars).

### link-touch-targets
[![vellum](https://img.shields.io/badge/vellum-link--touch--targets-purple)](https://vellum.delivery/#/package/link-touch-targets/)

Makes PDF and ebook hyperlinks easier to tap. A tap that just misses a link opens the nearest link within 4 mm.

### miniLightSleep
[![vellum](https://img.shields.io/badge/vellum-mini--light--sleep-purple)](https://vellum.delivery/#/package/mini-light-sleep/)

Replaces the light sleep banner with text saying "Sleeping" at the top right of the screen.

### nav-sidebar-scroller
[![vellum](https://img.shields.io/badge/vellum-nav--sidebar--scroller-purple)](https://vellum.delivery/#/package/nav-sidebar-scroller/)

Makes the main sidebar scrollable.

### penLayerMemory
[![vellum](https://img.shields.io/badge/vellum-pen--layer--memory-purple)](https://vellum.delivery/#/package/pen-layer-memory/)

Remembers which layer each pen tool was last used on, and switches to that layer when the pen is selected. Erase and selection tools remain on the currently selected layer.

### preventNotebookZoomOut
[![vellum](https://img.shields.io/badge/vellum-prevent--notebook--zoom--out-purple)](https://vellum.delivery/#/package/prevent-notebook-zoomout/)

Forces all notebook pages to start at 1x zoom with optional horizontal offset in Settings > Display. Only affects notebooks, only affects portrait orientation.

### quickSettingsBluetooth
[![vellum](https://img.shields.io/badge/vellum-quicksettings--bluetooth-purple)](https://vellum.delivery/#/package/quicksettings-bluetooth/)

Adds a toggle to enable/disable Bluetooth to the quick settings menu.

- [xovi-bluetoothsettings](https://github.com/rmitchellscott/xovi-bluetoothsettings) 0.2.0 or higher
- [qt-command-executor](https://github.com/asivery/rm-xovi-extensions)

### quickSettingsClockSerif
[![vellum](https://img.shields.io/badge/vellum-quicksettings--clock--serif-purple)](https://vellum.delivery/#/package/quicksettings-clock-serif/)

Adds a clock to the quick settings menu. 24h/12h format and font style can be adjusted via `Settings > Help > System time`

<img src="assets/quicksettingsClockSerif.png" height="150"/>

### quickSettingsScreenshot
[![vellum](https://img.shields.io/badge/vellum-quicksettings--screenshot-purple)](https://vellum.delivery/#/package/quicksettings-screenshot/)

Adds a screenshot button to the quick settings menu. 
- normal press: closes the menu and takes a screenshot.
- long-press: closes the menu and takes a screenshot with a 5 second delay.

Screenshots will be placed in `/home/root/screenshots`.  
_See required repos for supported devices._

Requires:
- [rm-shot](https://github.com/rmitchellscott/rm-shot)
- [framebuffer-spy](https://github.com/asivery/rm-xovi-extensions)
- [xovi-message-broker](https://github.com/asivery/rm-xovi-extensions)

<img src="assets/quickSettingsScreenshot.png" height="300"/>

### quicksheetUseTemplate
[![vellum](https://img.shields.io/badge/vellum-quicksheet--use--template-purple)](https://vellum.delivery/#/package/quicksheet-use-template/)

Use the last page's template when adding a quicksheet page.  

### settingsRmSyncRestart
[![vellum](https://img.shields.io/badge/vellum-settings--rmsync--restart-purple)](https://vellum.delivery/#/package/settings-rmsync-restart/)

Adds a button to the Settings > Cloud page to restart the sync service.  
Requires qt-command-executor.

<img src="assets/settingsRmsyncRestart.png" height="200"/>

### settings-sidebar-scroller
[![vellum](https://img.shields.io/badge/vellum-settings--sidebar--scroller-purple)](https://vellum.delivery/#/package/settings-sidebar-scroller/)

Makes the settings sidebar scrollable.

### share-button-to-menu
[![vellum](https://img.shields.io/badge/vellum-share--button--to--menu-purple)](https://vellum.delivery/#/package/share-button-to-menu/)

Moves the Share button from the document toolbar into the ⋮ menu, where it was before 3.28.

### sortTemplatesRecent
[![vellum](https://img.shields.io/badge/vellum-sort--templates--recent-purple)](https://vellum.delivery/#/package/sort-templates-recent/)

Sorts the template selector by most recently used.

<img src="assets/sortTemplatesRecent.png" height="400"/>

### stylusButtonEraser
[![vellum](https://img.shields.io/badge/vellum-stylus--button--eraser-purple)](https://vellum.delivery/#/package/stylus-button-eraser/)

Erases when stylus side button is held on rM1 and rM2.  
Requires [rm-stylus](https://github.com/rmitchellscott/rm-stylus)

### tags-button-to-menu
[![vellum](https://img.shields.io/badge/vellum-tags--button--to--menu-purple)](https://vellum.delivery/#/package/tags-button-to-menu/)

Moves the Tags button from the document toolbar into the ⋮ menu.

### tocFromSelection
[![vellum](https://img.shields.io/badge/vellum-toc--from--selection-purple)](https://vellum.delivery/#/package/toc-from-selection/)

Adds a button to the selection context menu to add the selected text as a ToC entry.  
Requires betterToc and Connect or rmfakecloud for handwriting-to-text conversion.

<img src="assets/toc-from-selection.png" height="150"/>

### touchLock
[![vellum](https://img.shields.io/badge/vellum-touch--lock-purple)](https://vellum.delivery/#/package/touch-lock/)

Adds a button to the toolbar to lock out touch input in documents. Toolbar remains touch-aware and pen input is unaffected.

<img src="assets/touchLock.png" height="150"/>

### unlockMethodsContent
[![vellum](https://img.shields.io/badge/vellum-unlock--methods--content-purple)](https://vellum.delivery/#/package/unlock-methods-content/)

Bypasses subscription check for using on-device Methods templates and documents.

### white-ebook-margins
[![vellum](https://img.shields.io/badge/vellum-white--ebook--margins-purple)](https://vellum.delivery/#/package/white-ebook-margins/)

Removes the dithered margin overlays when reading ebooks, leaving plain white margins.

## Deprecated Extensions

### enableTypingOnDocuments
Enables the text typing feature on PDF and ePUB pages.  
Broken in 3.27.

### extendListTitleWidth
Removes extra right margin for titles in list view to fill more of the available space.  
Fixed in 3.28.

### fixPageNumberOnSlider
Restores the z-index for the pageLabel element so it appears on top of the page slider like in previous versions.  
Fixed in 3.28.

### fixQuickSettingsTempSeparator
Removes the duplicate horizontal separator in quick settings when high temp warnings are present on Paper Pro family devices.  
Fixed in 3.24.

### Gesture Extensions

* gestureContrastToggle
* gestureTapToPage
* gestureToolbarHide
* gestureToolbarShow

Superseded by https://github.com/ingatellent/xovi-qmd-extensions

## License
Copyright (C) 2025 Mitchell Scott

Licensed under the GNU General Public License v3.0.
