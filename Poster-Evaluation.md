This wiki page is to present a tutorial to reproduce the experiment results used in the poster paper "DeepVGI: Deep Learning with Volunteered Geographic Information".


**1.  System Requirements**

*  Ubuntu 16.04 or Mac OS 10.10.5 

*  JDK 1.8.0

*  DeepLearning4j 0.7.1

*  Apache Maven 3.3.9

*  IntelliJ

(The code has NOT been tested on other platforms but can mostly work as it runs on JVM)

**2. Preparation**

*  Download codes and data:  `git clone https://github.com/ChenJiaoyan/DeepVGI-0.1.git`. MapSwipe images are saved in *resources/imagery*. OSM buildings data are saved in *resources/OSM_buildings*, MapSwipe labels are saved in *resources/labels*. The project can also be directly imported into IntelliJ as a maven project.

*  clean: `mvn clean`

*  compile: `mvn compile`

--- The following 3 and 4 can be skipped as their output have already been generated. **To get the results in the paper, you can direct jump to 5** ---


**3. Sampling from OSM/MapSwipe, training ANN-S1**

*  Randomly split images into training part and testing part: `mvn exec:java -Dexec.mainClass=org.deepvgi.evaluation.Image_Split`. Output: *resources/train_images* and *resources/test_images*.

*  Get the ground truths (building pixels) for testing images: `mvn exec:java -Dexec.mainClass=org.deepvgi.evaluation.GroundTruth`. Output: *resources/ground_truths*.

*  Get positive tiles from OSM and negative tiles from MapSwipe: `mvn exec:java -Dexec.mainClass=org.deepvgi.model.Sampling`. Output: *resources/vgi_tiles/positive* and *resources/vgi_tile/negative*.

*  Train ANN-S1: `mvn exec:java -Dexec.mainClass=org.deepvgi.model.Training -Dexec.args="model.zip 30 45"`. Output: *resources/model.zip*


**4. Actively Sampling and Labeling**

*  MapSwipe-based active sampling: `mvn exec:java -Dexec.mainClass=org.deepvgi.active_learning.MapSwipe_Active -Dexec.args="model.zip"`. Output: *resources/error_I_images* and *resources/error_II_images*. With manual labeling, we get pixels (i.e., tiles) in *resources/error_I_images_pixels* and *resources/error_II_images*. To manually label pixels, labeling.java provides a simple tool which output licked pixel's x and y, but needs to be run with GUI on your laptop or desktop.

*  Uncertainty-based active learning: `mvn exec:java -Dexec.mainClass=org.deepvgi.active_learning.Uncertainty_Active -Dexec.args="model.zip"`. Output: *resources/uncertainty_active_samples*.

*  Cut the actively sampled tiles: `mvn exec:java -Dexec.mainClass=org.deepvgi.active_learning.MapSwipe_Cut_Tiles` and `mvn exec:java -Dexec.mainClass=org.deepvgi.active_learning.Uncertainty_Cut_Tiles`. Output: *resources/mapswipe_active_tiles/* and *resources/uncertainty_active_tiles*.


**5. Evaluation**

*  Execute run_active.sh: `./run_active.sh`. The script:
1.  evaluates ANN_S1 (Deep-OSM); 
2) evaluates ANN_S2 (DeepVGI) with one batch (5) of MapSwipe-based actively sampled tiles; 
3) evaluates ANN_S2 (DeepVGI) with two batches (10) of MapSwipe-based actively sampled tiles; 
4) evaluates ANN_S2 (DeepVGI) with one batch (5) of Uncertainty-based actively sampled tiles; 
5) evaluates ANN_S2 (DeepVGI) with one batches (10) of Uncertainty-based actively sampled tiles;

*  Evaluate MapSwipe's volunteers: `mvn exec:java -Dexec.mainClass=org.deepvgi.evaluation.MapSwipe_Eva`.



