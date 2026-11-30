# Image caption generation: fine-tuning BLIP on Flickr8k

NLP course final project. Given an image only, the model generates one English sentence that describes it.

The notebook [`image_captioning.ipynb`](image_captioning.ipynb):

1. analyses the dataset (Flickr8k: 8,091 images, 5 reference captions each) and cleans it;
2. evaluates the pre-trained [`Salesforce/blip-image-captioning-base`](https://huggingface.co/Salesforce/blip-image-captioning-base) model;
3. fine-tunes its text decoder on CPU, with the vision encoder frozen;
4. compares both models on the same test images with BLEU-1 to 4, METEOR and CIDEr, plus a paired bootstrap on CIDEr.

## Setup

1. **Python packages.** The first cell of the notebook installs them:
   ```
   pip install torch transformers pillow numpy pandas matplotlib pycocoevalcap ipywidgets
   ```
   Restart the kernel afterwards if anything was installed.
2. **Java.** METEOR and the PTB tokenizer of `pycocoevalcap` run in Java. Install a 64-bit JDK (for example [Eclipse Adoptium](https://adoptium.net/)).
3. **Data.** Download Flickr8k from [Kaggle](https://www.kaggle.com/datasets/adityajn105/flickr8k) and place it as follows. It is not stored in the repository (about 1.1 GB).
   ```
   data/
   ├── captions.txt   # columns: image, caption
   └── Images/        # the .jpg files
   ```

## Running

Open `image_captioning.ipynb` and run all cells. The full run takes about 2 hours on CPU.

To check that the code works end to end on a handful of images, set the environment variable `SMOKE=1` before starting Jupyter.

Outputs are written to `models/blip-flickr8k/` (fine-tuned model, `results.csv`, `predictions.csv`). This folder is not tracked by Git.

## Repository

| Path | Content |
|---|---|
| `image_captioning.ipynb` | the whole project |
| `CONTEXT.md` | project vocabulary |
| `ressources/` | project guidelines |
