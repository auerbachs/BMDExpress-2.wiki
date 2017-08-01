![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/main-view-complete.png)

Once data has been analyzed either via [One-way ANOVA](One-way-ANOVA), [Benchmark Dose Analysis](Benchmark-Dose-Analysis), or [Functional Classification](Functional-Classifications), the layout of the main viewing window will change when an analysis is selected from any of those sections in the *Data Tree*.

Main Toolbar
------------

### File

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/select-file-menu.png)

-   **Open Project:** Opens a dialog that allows you to choose an existing `.bm2` file.
    -   The project file format for BMDExpress 2 is `.bm2` which is different than the original version of BMDExpress which used `.bmd` files. `.bmd` files can be loaded into BMDExpress 2 by using the “*Import BMD file function*” described below.
-   **Import Expression Data:** [Opens a dialog that allows you to select data to be imported into the current project.](How-to-Use-the-Application#import-dose-response-data)
-   **Import BMD File:** Imports a `.bmd` file (project file format from the previous version of BMDExpress).
-   **Save Project:** Saves the current project in `.bm2` format. If you wish to export data to be viewed in other software, [please see the section on exporting data.](Overview-of-the-Main-View/_edit#exporting-analyses)
-   **Save Project As:** Saves the current project under a different name.
-   **Close Project:** Closes the current project without exiting the program completely.
-   **Update Annotations:** Opens a dialog that allows you to [update the annotation files](How-to-Use-the-Application#update-annotations) used to parse raw data into Entrez Gene IDs.

### Tools

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/select-tool-menu.png)

-   [**One-way Anova**](One-way-ANOVA)
-   [**Benchmark Dose Analysis**](Benchmark-Dose-Analysis)
-   [**Gene Ontology Analysis**](Functional-Classifications)
-   [**Signaling Pathway Analysis**](Functional-Classifications)
-   [**Defined Category Analysis**](Functional-Classifications#defined-category-analysis)

### Help

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/select-help-menu.png)

-   **Tutorial:** [A link to this documentation.](Home)
-   **Credits:** [A popup containing all contributors to the software.](https://github.com/auerbachs/BMDExpress-2.0)
-   **About:** [A popup containing general information about the software.](https://github.com/auerbachs/BMDExpress-2.0)
-   **License:** [A popup containing all license information regarding this software.](https://github.com/auerbachs/BMDExpress-2.0)

Data Tree
---------

The *Data Tree* is used to navigate between the various analyses that have been performed in the current project. As you select different analyses, the main view of the window will update to display the selected data.

### Data Tree Additional Functions

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/select-export.png)

By right-clicking on an individual analysis, you can choose to `Rename` or `Remove` the analysis.

### Exporting Analyses

[A video tutorial that covers the export functions in more detail can be found at this link.](https://www.youtube.com/watch?v=6-BpK1uBhvw&list=PLX2Rd5DjtiTezKzk9Inf5nn5GWZ8TRBzd&index=5)

Right-click on an individual data set, then click `Export` to export the analysis.

You may also batch-export multiple analyses by `Ctrl + Left Click`ing individual analyses to select more than one, or `Shift + Left Click` the first and last analyses to be exported to select all analyses between those two, then `Right-click` and choose `Export`.

This will open up a new dialog where you can rename the tab-delimited .txt file before it is saved in your desired location.

### Spreadsheet View

Right-click on an individual data set in either [One-way ANOVA](One-way-ANOVA), [Benchmark Dose Analysis](Benchmark-Dose-Analysis), or [Functional Classification](Functional-Classifications) sections, and select `Spreadsheet View`.

A new window will popup with the selected data and the Toggle, Visualization, Filter, Chart and Table panels displayed for that data. From this view you can click the `+ <-- Add/Remove dataset in visualizations` button and select additional data sets to view in that same popup. This is useful when you want to dig down into a subset of data from your analysis and/or compare different datasets. Any filters, selected rows, and charts viewed should not be affected by any other actions in the main window.

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/popup-spreadsheet-view.png)

Metadata Panel
--------------

This panel contains information about the currently selected analysis.

Toggles Panel
-------------

-   **Total Items:** The total number of rows in the currently selected analysis. When filters are applied, this will update to show *visible rows*/*total rows*.
-   **Selected Items:** Displays the current number of highlighted rows in the [results table](Overview-of-the-Main-View#results-table).
-   **Apply Filter:** Turns filters on or off that are controlled with the [filter panel to the right](#filters-panel). If the panel is not visible, then click the `Show Filter` button.
-   **Draw Selected Items:** When box is checked, only data from the highlighted rows in the [results table](#results-table) will be shown in the charts.
-   **Hide/Show Filter:** Hides and shows the [filter panel](#filters-panel) on the right side of the window.
-   **Hide/Show Table:** Hides and shows the [results table](#results-table) at the bottom of the window.
-   **Hide/Show Charts:** Hides and shows the [charts](#charts) in the center of the window.

Visualizations Panel
--------------------

-   **+ or - &lt;– Add/Remove dataset in visualizations:** Brings up a dialog where you can select additional datasets to display simultaneously in the [charts panel](#charts).

    ![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/popup-visualizations.png)

-   **Select Graph View:** Shows [additional visualizations](#charts) based on analysis type.

Filters Panel
-------------

Allows the user to select and apply specific data filters. The options available in the filters panel differ based on the selected analysis type/result (i.e. [One-way ANOVA](One-way-ANOVA), [Benchmark Dose Analysis](Benchmark-Dose-Analysis), and [Functional Classification](Functional-Classifications)).

Filters update the data viewed in the charts and results table section as soon as they are entered. There is no need to click an *apply* button to render any changes to the filters. You do need to make sure that the `Apply Filter` button is checked in the [toggles](#toggles-panel) section though.

Results Table
-------------

The columns of the results table differ based on the current analysis.

-   [One-way ANOVA Results](One-way-ANOVA#one-way-anova-results)
-   [Benchmark Dose Results](Benchmark-Dose-Analysis#benchmark-dose-results)
-   [Functional Classification Results](Functional-Classifications#functional-classification-results)

You can sort columns by left-clicking on them, as well as resize and reorder the columns.

You can limit information shown in the [charts](#charts) by highlighting specific rows using `Shift + Left Click` and `Ctrl + Left Click`. The `Draw Selected Items` box must also be checked in the [toggles](#toggles-panel) panel.

It is not possible to export selected rows from the results table at this time, however it is possible to [export an entire analysis into a tab-delimited file](#exporting-analyses).

Charts
------

The central panel containing all visualizations for selected analyses.

The available visualizations differ for each analysis type.

-   [One-way ANOVA Visualizations](One-way-ANOVA#one-way-anova-visualizations)
-   [Benchmark Dose Visualizations](Benchmark-Dose-Analysis#benchmark-dose-visualizations)
-   [Functional Classification Visualizations](Functional-Classifications#functional-classification-visualizations)

Depending on your screen size, you may need to adjust some of the panels and/or use the vertical and horizontal scrollbars in the charts panel in order to see all of the available charts.

Charts may be enlarged by clicking on the arrow icon in the upper right of the chart.

Some charts have adjustable features that are found under the sprocket icon in the upper right of the chart.

**NOTE: In certain cases where there are a large number of data points not all of them are automatically rendered. In such cases the user has the option of selecting the radial button "Show all graph nodes" to visual all data points**

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/popup-individual-chart.png)