Before training, `hw_freq` and `cw_freq` data of each case are downscaled to a 50\*50 spatial grid with an annual temporal resolution.
`tas` and `pr` data are downscaled to a 52\*52 spatial grid on a monthly temporal resolution. Results of 1-to-1 Pearson Correlation performed for each pair of two variables in the input set are collected here


![Pearson Correlation](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/6493c5e0-1a1a-46a4-8b2f-a0325949a129)
_Pearson Correlation between Input Variables in the Dataset Used for Training & Testing of the RF Regressor. Each value in the code of a meteorological variable is listed in a distinct column (order-aware) and applied Pearson correlation accordingly._

In this study, grid search is used to optimize hyperparameters of the sAE, the stAE, and the RF regression. It is implemented by designating a set of candidate values $S_{j}$, listed in Table below, for the $j$-th hyperparameter. With these sets, the search grid $G_{M}$ for model $M$ is defined as the Cartesian product of the respective sets of all $n$ parameters tuned, i.e.,

$$
G_{M} = S_{1,M} \times S_{2,M} \times \cdots \times S_{n-1,M} \times S_{n,M}
$$

#### sAE Grid
        
| `n_epochs`                              | Learning Rate                                  |
|-------------|-----------------------------------------|
| \{ $x: x ≤ 1000, 10\|x, x \in ℕ$ \}            | {1e-5, 5e-5, 1e-4, 1.5e-4, 2e-4, 5e-4}     |

#### stAE Grid

| `n_epochs`                              | Learning Rate                                  |
|-----------------------------------------|------------------------------------------------|
| \{ $x: x ≤ 1000, 10\|x, x \in ℕ$ \}           | {1e-5, 2e-5, 4e-5, 8e-5, 1e-4, 1.5e-4, 2e-4} |

#### RF Grid

| `n_estimators`                          | `max_depth`                | `min_samples_split`    | `min_samples_leaf`  | `ccp_alpha` |
|-------------|-----------------------------------------|--------------------------|----------------------|---|
| \{ $x: 200 ≤ x ≤ 750, 25\|x, x ∈ ℕ$ \}       | {None, 10, 20, 30, 40, 50}     | {2, 4, 6, 8, 10}           | {1, 2, 4}  | {0.0, 0.001, 0.01, 0.1, 0.2} |


# Convolutional Autoencoder Tuning Results

The ConvAE cross-validation training/validation set is divided at a 9:1 ratio, and minimum validation loss is computed at each $G_{\text{sAE}}$ and $G_\text{stAE}$, for the respective climate variable. The hyperparameter combination with which the minimum of validation loss is minimized is selected as the final hyperparameters for stAE:pr, sAE:hwave and sAE:cwave. Due to a different behavior of stAE:tas, the combination at which stAE:tas starts stable and gradually becomes volatile is selected for this model. Training losses over epochs at the optimum learning rate of each ConvAE are plotted here.

![AEloss](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/2f61c289-46c2-4807-9995-01cc491f181d)

sAE and stAE architectures are implemented with PyTorch and trained separately for each meteorological variable of interest. Each ConvAE is trained with 32-sample batches. Various learning rates are experimented with an excessively large number of epochs that guarantees overfitting with the current sample to observe the behavior of the training and validation sets. The optimal result of this experiment is recorded. Since the resolution of the grid data is not immensely high, 1000 epochs are trained for each ConvAE.

For stAE:pr, sAE:hwave and sAE:cwave, the loss is relatively stable across epochs, and the `n_epochs` at which the certain ConvAE's testing Loss is minimized is in the discrete search space \{ $x : x \in \mathbb{N}, x \leq 1000, 10|x$ \}. As of stAE:tas, whilst the training losses of both the training and testing datasets decline over time, the loss becomes highly volatile after approximately 400 epochs trained.

Final training loop hyperparameters used for each ConvAE are listed in this table below.

#### Autoencoder Training Hyperparameters

| Variable | Batch Size | `n_epochs` | Learning Rate | Code Size |
|----------|------------|------------|---------------|-----------|
| tas      | 32         | 380        | 8e-5          | 8         |
| pr       | 32         | 390        | 1e-4          | 8         |
| hwave    | 32         | 210        | 1.5e-4        | 8         |
| cwave    | 32         | 230        | 1.5e-4        | 8         |

# Random Forest Tuning Results

For each combination of hyperparameter values in $G_\text{RF}$, model performance is evaluated using $k$-fold cross-validation. In this study, Mean Absolute Percentage Error ($\text{MAPE}$) will be used as the performance metric. This $k$-fold cross-validation would seek to minimize mean $\text{MAPE}$ of the \"folds\", i.e., finding a certain $A^* \in G_{\text{RF}}$ such that: $${A}^* = \underset{A}{\arg\min} \ (\ \text{mean}( \text{MAPE}(E_{n,m})) \ )$$ where ${A}^*$ is a combination of hyperparameter values, $E_{n,m}$ the set of predicted values with forest size $n$ at the $m$-th fold, and $\text{MAPE}$ on the set of predicted values $E_{n,m}$, values across the $k$ folds. Therefore, the objective would be to find the value of $n$ that minimizes $\text{mean}( \text{MAPE}(E_{n,m}))$, the mean $\text{MAPE}$ of all training-validation set combinations tried in the process.

#### RF Regression Hyperparameters

| `n_estimators` | `max_depth` | `min_samples_split` | `min_samples_leaf` | `ccp_alpha` |
|----------------|-------------|---------------------|--------------------|-------------|
| 500            | 20          | 2                   | 1                  | 0.0         |

#### Grid Search Visualization

![rf3d](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/02ea8631-9eaf-4f9f-8739-c6c85709bf32)

RF regression (a) $k$-fold cross-validation criterion (MAPE) and (b) model performance criterion ($D$) over combinations of `n_estimators` (Total Number of Trees) and `max_depth` (Maximum Tree Depth) searched in the hyperparameter optimization process. Other hyperparameters have been optimized. The vertical line denotes selected `n_estimators` and `max_depth`.