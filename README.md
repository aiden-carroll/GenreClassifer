# GenreClassifer

## Setup (Linux)

```bash
git clone "https://github.com/aiden-carroll/GenreClassifer"
cd GenreClassifier
pip install virtualenv
virtualenv .venv
source .venv/bin/activate
.venv/bin/pip install -r requirements.txt
```

## Setup (Windows)

```bash
git clone "https://github.com/aiden-carroll/GenreClassifer"
cd GenreClassifier
pip install virtualenv
virtualenv .venv
./.venv/Scripts/activate
pip install -r requirements.txt
```

## Setup Training Data

1. Download the [fma_metadata.zip](https://os.unil.cloud.switch.ch/fma/fma_metadata.zip)
2. Unzip the folder to get the .csv files
3. Create a **data** subfolder inside the repo root
4. Create a **fma** subfolder inside the **data** folder
5. Move **features.csv** from the download to **data/fma** folder
6. Move **genres.csv** from the download to **data/fma** folder
7. Move **tracks.csv** from the download to **data/fma** folder

## Setup Caching

Create a cache folder inside the repo root

## Resources

### Training Pipeline Diagram

```mermaid
flowchart LR
    FMADB(FMA Data Files) --> GenreMatching(Match Genre Labels)

    GenreMatching --> ShuffleSplit("Shuffle and Split 80 / 20")

    subgraph TrainingLoop [Training Loop]
        Batch --> Neural(Neural Network)
        Neural --> CrossEntropy(Cross Entropy Loss)
        CrossEntropy --> Backprop(Backpropagation)
        Backprop --> Batch
    end

    ShuffleSplit ==> Batch(Batch of 64 Tracks)
```

### Testing Library

<https://www.geeksforgeeks.org/python/unit-testing-python-unittest/>

## Specifics

### Loss Function

#### Symbol meanings

| Symbol        | Meaning                                       |
|---------------|-----------------------------------------------|
|    N          | Number of tracks                              |
|   i           | Which track from 1 to N                       |
| $y_i$         | True genre of track given as id               |
| $p_{i,\,y_i}$ | Probability of model to give matching true id |

#### Functions

We are using standard cross-entropy given from the following function:

$$L = \frac{1}{N}\sum_i -\log p_{i,\,y_i}$$

### Optimization

The optimization follows the Adam's algorithm

This uses a running count of squared gradients, dividing it by the square root. This lessens the gradient count to fit within a
32 bit float, while keeping or improving the accuracy

#### One varible example

In the function: $f(x) = (x-3)^2$

the gradient is: $f'(x) = 2(x-3)$

so we find the local minima: $x=3$

#### We apply this to the loss function

Using PyTorch's `loss.backwards()` function we break the function down for us and find its gradiant (internally using the chain rule).


### My stuff:
####  1 Model training configuration:
- Architecture: Fully connected Neural Network (MLP).
- Layers: 512 → 256 → 128 → Output.
- Activation: ReLU.
- Dropout: 0.30, 0.25, 0.15.
- Optimizer: AdamW.
- Initial Learning Rate: 0.001.
- Weight Decay: 0.0001.
- Loss Function: CrossEntropyLoss.
- Batch Size: 64.
- Maximum Epochs: 100.
- Dataset Split: 70% Training / 15% Validation / 15% Test.
- Preprocessing: StandardScaler normalization.

####  1 Training configuration:
- Feature normalization using StandardScaler.
- Dropout layers to reduce overfitting.
- AdamW optimizer with weight decay.
- ReduceLROnPlateau to dynamically reduce the learning rate.
- Early Stopping to prevent unnecessary training and overfitting.
- Best model checkpointing based on validation loss.
- Separate test dataset for final evaluation.

#### 1 Training results:
- Best Validation Loss: 1.0048
- Training stopped: Epoch 24 (Eraly stopping) after 10 epochs without improvement.
- Learning rate:Reduced from 0.001 to 0.0005 and subsequently to 0.00025.


#### 2 Model training configuration:
- Architecture: Fully connected Neural Network (MLP).
- Layers: 256 → 128 → 64 → Output.
- Activation: ReLU.
- Dropout: 0.35, 0.30, 0.20.
- Optimizer: AdamW.
- Initial Learning Rate: 0.001.
- Weight Decay: 0.0001.
- Loss Function: CrossEntropyLoss.
- Batch Size: 64.
- Maximum Epochs: 100.
- Dataset Split: 70% Training / 15% Validation / 15% Test.
- Preprocessing: StandardScaler normalization.
- BatchNorm1d

#### 2 Training improvements:
- Feature normalization using StandardScaler.
- Reduced network size to improve generalization and reduce overfitting.
- Dropout layers to reduce overfitting.
- AdamW optimizer with weight decay.
- ReduceLROnPlateau to dynamically reduce the learning rate.
- Early Stopping to prevent unnecessary training and overfitting.
- Best model checkpointing based on validation loss.
- Separate test dataset for final evaluation.

#### 2 Training results:
- Best Validation Loss: 0.9934.
- Training stopped: Epoch 32 (Early Stopping) after 10 epochs without sufficient improvement.
- Final Training Accuracy: 84.6%.
- Final Validation Accuracy: 69.3%.
- Learning Rate: Reduced from 0.001 to 0.0005, 0.00025 and subsequently 0.000125.
