# RetinaGraph (Diabetic Retinopathy Classifier)

RetinaGraph is a Java desktop project for exploring fundus images. It converts retinal vessel skeletons into graphs, measures vessel structure, and uses Weka to predict a diabetic retinopathy grade from 0 to 4.

## Build and launch

Install a JDK with Java 17 support or newer. Download the [Weka 3.8.7 distribution](https://waikato.github.io/weka-wiki/downloading_weka/) and place its `weka.jar` in the project root. From that directory, run the commands for your shell.

**Windows PowerShell**

```powershell
$sources = (Get-ChildItem src -Recurse -Filter *.java).FullName
javac --release 17 -encoding UTF-8 -sourcepath src -cp weka.jar -d out $sources
java -cp "out;weka.jar" gui.MainFrame
```

**macOS or Linux**

```sh
javac --release 17 -encoding UTF-8 -sourcepath src -cp weka.jar -d out src/*/*.java
java -cp "out:weka.jar" gui.MainFrame
```

Use the numbered controls to upload a scan, identify vessels and lesions, and compute vascular metrics. **Compare Images** opens a side-by-side view. **Execute ML Classification** requires a trained model in the working directory.

## Train a model

1. Download `train_images/` and `train.csv` from [APTOS 2019 Blindness Detection](https://www.kaggle.com/c/aptos2019-blindness-detection/data).
2. Run `java -cp "out;weka.jar" pipeline.BatchProcessor`. Select the image folder, then the label CSV. The processor writes `training_features.csv` in the working directory.
3. Run `java -cp "out;weka.jar" pipeline.ModelTrainer` from the same directory. It evaluates a 600-tree random forest with stratified 10-fold cross-validation, prints the evaluation summary, then trains on all rows and saves `retina_model.model`.
4. Launch the GUI from that directory to use the model.

On macOS and Linux, use `out:weka.jar` as the classpath in both training commands.

## Model inputs

Each training row pairs an image ID and its labeled grade with nine features. The features describe vessel structure (node count, cycle count, tortuosity, endpoints, branch points, largest connected component, and vessel density) and candidate lesions (hemorrhage area and exudate area). The trainer removes the image ID before fitting the model.
