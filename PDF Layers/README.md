# ASP.NET MVC PDF Layer Management Demo

## Files
- `Index_MVC.cshtml`: replace the MVC view currently containing your PDF Viewer.
- `wwwroot/layered-document.pdf`: add a PDF with real optional content groups (OCGs). The PDF is not supplied.

## Setup
1. Keep the Syncfusion ASP.NET MVC EJS helper registration, scripts, styles, and script manager from your working application.
2. Replace your view with `Index_MVC.cshtml`.
3. Place `layered-document.pdf` in `wwwroot` (ASP.NET Core MVC). For classic ASP.NET MVC, use an equivalent static-file location and adjust `pdfPath`.
4. Use compatible Syncfusion server and EJ2 client versions. The resource URL in the sample is version `35.2.17`.
5. Run the app and load the layered PDF.

## Event registration
Only `.Created("onViewerCreated")` is declared on the MVC PDF Viewer helper. The `onViewerCreated` function retrieves `document.getElementById('pdfviewer').ej2_instances[0]` and assigns `documentLoad`, `layerAdded`, `layerRemoved`, `layerMoved`, `layerVisibilityChanging`, `layerVisibilityChanged`, and `layerPropertyChanged` as JavaScript callbacks.

## Ported functionality
- List/select layers and groups, change visibility.
- Add layer or group under selected node.
- Edit name, visibility, locked state, and print state (`AlwaysPrint`, `NeverPrint`, `PrintWhenVisible`) via `layerViewModule.edit`.
- Move, remove, remove with content, clear.
- Add FreeText to a selected layer and download PDF.
- Display up to 30 layer event messages.

## Validation limitations
This code follows the provided React API surface, but **has not been compiled or runtime-tested against the installed MVC helper or EJ2 version**. In particular, verify that `.Created()` and `.Height()` are available on your MVC helper, and that setting `enableLayerView` at `created` time activates the feature in the installed client version. If the feature requires initialization-time configuration, enable it through the supported wrapper property or initialization options. Also verify event firing, actual print behavior, and FreeText layer association using the exported PDF.

## Sign-off checklist
- [ ] MVC view compiles and the viewer loads.
- [ ] Layers populate from the PDF.
- [ ] Each layer event appears in the log.
- [ ] Visibility, add, group, edit, move, remove, and clear work.
- [ ] Print state survives edit and behaves as expected when printing/exporting.
- [ ] FreeText belongs to the intended layer.
- [ ] Download retains changes.

**Razor note:** The CSS media query is written `@@media` to escape Razor's `@` syntax.
