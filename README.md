# THA_Object Detection Comparison

This project compares **YOLO26n** and **Faster R-CNN with a ResNet-50 FPN backbone** on the same ten Pexels photos. It follows the two-model structure of the course notebooks *Object Detection (YOLO)* and *Object Detection (Faster RCNN)* to record CPU time, detected labels, confidence scores, and bounding-box coordinates. It also measures brightness and edge density with grayscale image processing.

## View the results

- [Executed notebook](object_detection_comparison.ipynb) contains commented code and printed results and annotated YOLO previews for all ten images.
- [Comparison CSV](results/comparison.csv) has one row per image and model, with median latency, detection count, and the label and score for each retained box.
- [Detection CSV](results/detections.csv) reports each box's full-precision score and `x1, y1, x2, y2` pixel coordinates measured from the upper-left corner.
- [Feature CSV](results/image_features.csv) records the mean grayscale intensity (0–255) and the share of edge pixels after resizing to a 512-pixel longest side.

## Run the notebook

1. Clone or download this repository and open a terminal in its root folder.
2. With Python 3.12, create and activate a virtual environment. On macOS/Linux, run `python -m venv .venv` and `source .venv/bin/activate`. On Windows PowerShell, run `py -3.12 -m venv .venv` and `.venv\Scripts\Activate.ps1`.
3. Install the dependencies and launch JupyterLab.

   ```bash
   python -m pip install -r requirements.txt
   python -m jupyter lab
   ```

4. Open `object_detection_comparison.ipynb`, select the environment's Python kernel, and choose **Run All Cells**. Internet access is needed on the first run to retrieve images and pretrained weights. The notebook saves the three CSVs in `results/`.

## Image selection

The [image manifest](image_sources.csv) has two photos for each topic: a person playing soccer, a cat in bed, a cat at a window, a cat with flowers, and a person in a flower field. Each row has a Pexels photo page and a direct download URL. The notebook downloads the photos into `images/` at a requested width of 960 pixels.

For a new comparison, use at least **10 JPG or PNG photos**. Include a mix of recognizable COCO objects and scenes with different lighting, poses, occlusion, and object sizes. Add a unique name and filename for each photo in `image_sources.csv`. Supply its direct download URL and source page, or place the corresponding file in `images/` before running. Both models use the same photos.

## Benchmark method

Both models use pretrained COCO weights and a 50% confidence cutoff. Each model first runs one warm-up prediction and then makes three timed predictions per image on CPU. The per-image median includes each detector's own input preparation, forward pass, and native postprocessing. Image downloads, file decoding, model loading, output formatting, and CSV writing are outside the timed section. The experiment compares these specific model variants at their configured input sizes, so timing varies by hardware and software.

Confidence scores are model estimates. The images have no ground-truth labels in this project, so the results do not establish detection accuracy or whether one model's scores are better calibrated.
