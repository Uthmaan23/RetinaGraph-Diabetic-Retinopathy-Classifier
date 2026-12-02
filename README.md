# RetinaGraph (Diabetic Retinopathy Classifier)

RetinaGraph is a Java Swing application for exploring retinal fundus photographs. It overlays an estimated vessel network on a scan, flags blocks with unusual brightness or color, and compares measurements from two images. With a locally trained Weka model, it can also predict an APTOS diabetic retinopathy grade from 0 to 4. This is an educational project. Clinical performance has not been established.

## Build and run

Use JDK 17 or newer and a graphical desktop. Download the [Weka 3.8.7 distribution](https://waikato.github.io/weka-wiki/downloading_weka/) and copy its `weka.jar` into the project root. Run these commands from that directory.

**Windows PowerShell**

```powershell
$sources = (Get-ChildItem src -Recurse -Filter *.java).FullName
javac --release 17 -encoding UTF-8 -sourcepath src -cp weka.jar -d out $sources
$classPath = "out;weka.jar"
java -cp $classPath gui.MainFrame
```

**macOS or Linux**

```sh
javac --release 17 -encoding UTF-8 -sourcepath src -cp weka.jar -d out src/*/*.java
classPath="out:weka.jar"
java -cp "$classPath" gui.MainFrame
```

To explore one scan, follow **Upload Retinal Scan**, **Identify Vascular Nodes**, **Identify Lesions (k-NN)**, and **Compute Vascular Metrics** in order. Use **Clear Workspace** between scans. **Compare Images** analyzes two scans and charts their nine features side by side. Both views support feature exploration before training. To see grades, train a model and restart the application from the directory containing `retina_model.model`. Only load model files from a trusted source, since Weka uses Java deserialization.

## What the features measure

The extractor applies adaptive thresholding to the green channel, dilates the vessel mask, reduces it to a grid of 4-by-4-pixel blocks, and thins the grid to a skeleton. Each retained skeleton cell becomes a vertex in a weighted, undirected graph. A separate three-nearest-neighbors detector uses hand-coded prototypes to flag red and bright blocks.

| CSV column | Measurement |
| --- | --- |
| `VascularNodes` | Number of skeleton cells represented in the graph, including cells along a vessel. |
| `HemorrhageArea`, `ExudateArea` | Counts of blocks flagged as red or bright lesion candidates, respectively. Several blocks can belong to one region. |
| `PDRCycles` | Independent graph cycles, calculated from edge, vertex, and connected-component counts. |
| `TortuosityIndex` | Sum of selected vessel path lengths divided by the sum of their straight-line distances. Defaults to 1 when no path qualifies. |
| `Endpoints`, `BranchPoints` | Counts of vertices with one neighbor or more than two neighbors, respectively. |
| `LargestComponent` | Number of vertices in the largest connected component. |
| `VesselDensity` | Fraction of pixels marked as vessels in the raw mask within a central circle of radius 45% of the shorter image dimension. |

## Train and evaluate a model

1. Download the labeled `train_images/` folder and `train.csv` from [APTOS 2019 Blindness Detection](https://www.kaggle.com/c/aptos2019-blindness-detection/data). The batch reader expects a header followed by image ID and numeric grade in the first two columns.
2. In the shell used for the build, run `java -cp "$classPath" pipeline.BatchProcessor`. Choose the image directory and then the CSV in the two file dialogs. The processor looks for `<id>.png` followed by `<id>.jpg` and writes `training_features.csv` in the working directory, replacing any existing file.
3. Review the extraction log before training. Missing images are skipped. An exception during extraction writes a row with the original label, a tortuosity of 1, and zero for the other features. These rows enter training if retained.
4. Run `java -cp "$classPath" pipeline.ModelTrainer`. Use examples of all five grades for compatibility with the GUI. The trainer drops the image ID, converts the grade to a nominal class, and evaluates a 600-tree random forest with stratified 10-fold cross-validation and seed 42. It prints the evaluation summary, fits the model on the full table, and writes `retina_model.model`.
5. Relaunch `gui.MainFrame` and select **Execute ML Classification** after computing a scan's metrics.

The dataset, feature table, and trained model are local artifacts. The repository contains the implementation and setup instructions. Accuracy on retinal images must be measured using labeled image data.
