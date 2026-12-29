# Lemon Quality Classification: Healthy vs. Unhealthy Detection

A small CNN built with Keras that looks at a photo of a lemon and decides if it's healthy or not.
This is the code for my paper "Starter Guide to Keras: Training Your First CNN" (POS, Spengergasse).

Spoiler: it's not very good at it. It finds 5 of the 11 healthy photos in the test set. The paper explains why.

## Run it

You need Python 3.12.

1. Unzip `data/lemon-dataset.zip` inside the `data` folder
2. `pip install -r requirements.txt`
3. Run the notebooks in this order:
   - `01_data_cleaning.ipynb`
   - `02_preprocessing.ipynb`
   - `03_model.ipynb`

## Paper

The text is in `paper/chapters`. To build the PDF (needs Java):

```
cd paper
./mvnw
```

It ends up in `paper/target/asciidoc/pdf/main.pdf`.

## Data

The photos are from the [lemon dataset](https://github.com/softwaremill/lemon-dataset) by SoftwareMill (MIT License).
