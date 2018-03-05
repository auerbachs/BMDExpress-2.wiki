> **Note:** The following screenshots were taken in Microsoft Windows, however the process should be similar in any operating system.

Working with .bmd files from the original version of BMDExpress
------------------

[A video tutorial demonstrating how to import .bmd files can be found at this link.](https://www.youtube.com/watch?v=I2cvHMwuuKI&list=PLX2Rd5DjtiTezKzk9Inf5nn5GWZ8TRBzd&index=14)

In order to import project files (.bmd) from old version of BMDExpress go the `File > Import BMD File` and then select your .bmd file. Note: when importing the file, probe set-to-gene, GO and KEGG annotations from the original analysis are retained. In order to update the analysis the Expression Data should re-imported, associated with the updated annotations and a complete re-analysis performed.

Update Annotations
------------------

[A video tutorial demonstrating how to update annotations can be found at this link.](https://www.youtube.com/watch?v=JgmLz1kq1cg&list=PLX2Rd5DjtiTezKzk9Inf5nn5GWZ8TRBzd&index=2)

Before beginning an analysis, it is recommended to update any annotation files needed for the analysis. Click `File > Update Annotations` to select annotations to be updated.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/select-update-annotations.png)

You can use the checkboxes on the left side of the popup to choose which annotation(s) you would like to update. When finished, click `Update`.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/popup-update-annotations.png)

Import Dose-Response Data
-------------------------

[A video tutorial that describes the format of data to be loaded into BMDExpress 2 can be found at this link.](https://www.youtube.com/watch?v=8gbWComV61I&list=PLX2Rd5DjtiTezKzk9Inf5nn5GWZ8TRBzd&index=3)

[A video tutorial demonstrating how to import data into BMD Express 2 can be found at this link.](https://www.youtube.com/watch?v=wQE42xXm_WY&index=4&list=PLX2Rd5DjtiTezKzk9Inf5nn5GWZ8TRBzd)

The first step in the workflow is to import gene expression data from a tab-delimited plain text file. We recommend using log-transformed data although this is not necessary. Each column in the data matrix must correspond to an individual expression experiment, and the first row must contain the doses at which the corresponding sample was treated. Each other row contains the data for one probe/gene. An optional header row may also be included, in which case it must be the first row and the doses must be in the second row. You will be prompted when loading the data to indicate if the first row contains sample labels. [Example data files are provided in the BMDExpress 2 installation folder](#example-dataset).


Click `File > Import Expression Data`.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/select-import-data.png)

Navigate to the folder containing your file(s), and select your data. You may import multiple files at once on this screen. Then click `Open`.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/popup-import-data.png)

After the file is read by the program, an array platform will be suggested. If the default platform is incorrect, select the correct platform from the dropdown list. Then click `OK`.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/popup-platform-selection.png)

Once the file(s) are loaded into the program, they will be viewable in the main window. You can switch between expression data files using the data tree on the left side of the main window.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/main-expression-data-loaded.png)