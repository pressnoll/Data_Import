# Proctoring Dataset Builder from Open Images V7

A Jupyter notebook that automatically downloads, organizes, and splits a computer vision dataset for model training using the Open Images V7 dataset and FiftyOne.

The notebook builds a ready-to-use dataset for training image classification or object detection models by collecting images and organizing them into training, validation, and testing sets.
This particular one was used in the training of a proctoring model. 

---

## Features

- Downloads images directly from **Open Images V7**
- Uses **FiftyOne Dataset Zoo** for reliable dataset management
- Automatically creates class folders
- Downloads a configurable number of images per class
- Generates a **clean desk (negative)** class
- Splits data into:
  - Train (70%)
  - Validation (15%)
  - Test (15%)
- Creates a ZIP archive containing the final dataset
- Reproducible train/validation/test split

---

## Dataset Structure

After running the notebook, the dataset will look like:

```text
proctoring_dataset/
│
├── train/
│   ├── class_1/
│   ├── class_2/
│   └── ...
│
├── val/
│   ├── class_1/
│   ├── class_2/
│   └── ...
│
├── test/
│   ├── class_1/
│   ├── class_2/
│   └── ...
│
└── raw/
    ├── class_1/
    ├── class_2/
    └── ...
```

---

## Requirements

The notebook installs the required dependencies automatically.

Main packages:

- Python 3
- FiftyOne
- FiftyOne Dataset Zoo
- Pillow
- pathlib

---

## Running the Notebook

1. Open the notebook in Kaggle.
2. Run all cells sequentially.
3. The notebook will:
   - Install dependencies.
   - Download the selected Open Images classes.
   - Organize images into folders.
   - Create train, validation, and test splits.
   - Generate a ZIP file containing the processed dataset.

---

## Configuration

The following parameters can be modified before downloading:

```python
DATASET_DIR = "./proctoring_dataset"
SAMPLES_PER_CLASS = 500

SPLIT_RATIOS = {
    "train": 0.70,
    "val": 0.15,
    "test": 0.15,
}
```

Adjust these values depending on the desired dataset size.

---

## Output

The notebook produces:

- Structured image dataset
- Train/Validation/Test splits
- Dataset statistics
- `proctoring_dataset.zip` ready for download or model training

---

## Possible Use Cases

- Online examination proctoring
- Student activity recognition
- Classroom monitoring
- Computer vision research
- Image classification projects
- Object detection experiments

---

## Notes

- Images are downloaded from **Open Images V7** using the FiftyOne Dataset Zoo.
- Download time depends on the number of requested samples and internet speed.
- Some classes may contain fewer images than requested if the source dataset has limited examples.

---

## Future Improvements

- Data augmentation
- Automatic duplicate removal
- Image quality filtering
- Bounding box export (YOLO/COCO/Pascal VOC)
- Multi-label dataset support
- Parallel downloading for faster execution

---

## License

Please refer to the licensing terms of the **Open Images V7** dataset before redistributing downloaded images.

---

## Acknowledgements

- Open Images Dataset
- FiftyOne
- Kaggle
