![Provincial-level Administrative boundaries and Hydrography of the Mid-Lower Yangtze Plains (MLYP) and surrounding areas. MLYP provinces with a solid fill are those from which the study's data will be obtained.](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/f28663c9-964b-424a-9906-6e253a47c3d1)

Shanghai (CN031) is left out of the study not only because its jurisdictional area is a mega-city (larger than municipal-level cities but significantly smaller than provinces) but also due to its apparent inclination toward a financial-centric, non-agricultural economy.

# Model Training and Hyperparameter Tuning {#sect:tuning}

Before training, `hw_freq` and `cw_freq` data of each case are downscaled to a 50\*50 spatial grid with an annual temporal resolution.
`tas` and `pr` data are downscaled to a 52\*52 spatial grid on a monthly temporal resolution. Results of 1-to-1 Pearson Correlation performed for each pair of two variables in the input set are collected here

![Pearson Correlation between Input Variables in the Dataset Used for Training & Testing of the RF Regressor. Each value in the code of a meteorological variable is listed in a distinct column (order-aware) and applied Pearson correlation accordingly.](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/6493c5e0-1a1a-46a4-8b2f-a0325949a129)

In this study, grid search is used to optimize hyperparameters of the sAE, the stAE, and the RF regression. It is implemented by designating a set of candidate values $S_{j}$, listed in Table [\[tab:hypsearch\]](#tab:hypsearch){reference-type="ref" reference="tab:hypsearch"}, for the $j$-th hyperparameter. With these sets, the search grid $G_{M}$ for model $M$ is defined as the Cartesian product of the respective sets of all $n$ parameters tuned, i.e.,

$$
G_{M} = S_{1,M} \times S_{2,M} \times \cdots \times S_{n-1,M} \times S_{n,M}
$$


## Convolutional Autoencoder {#sect:AEtrain}

The ConvAE training/validation set is divided at a 9:1 ratio, and minimum validation loss is computed at each $\mathbf{G}_{\text{sAE}}$ and $\mathbf{G}_\text{stAE}$, for the respective climate variable. The hyperparameter combination with which the minimum of validation loss is minimized is selected as the final hyperparameters for stAE:pr, sAE:hwave and sAE:cwave. Due to a different behavior of stAE:tas, the combination at which stAE:tas starts stable and gradually becomes volatile is selected for this model. Training losses over epochs at the optimum learning rate of each ConvAE are plotted here.

![AEloss](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/96695ce2-6666-4ab1-80cb-0176cf3b4b52)


sAE and stAE architectures are implemented with PyTorch and trained separately for each meteorological variable of interest. Each ConvAE is trained with 32-sample batches. Various learning rates are experimented with an excessively large number of epochs that guarantees overfitting with the current sample to observe the behavior of the training and validation sets. The optimal result of this experiment is recorded. Since the resolution of the grid data is not immensely high, 1000 epochs are trained for each ConvAE. For stAE:pr, sAE:hwave and sAE:cwave, the loss is relatively stable across epochs, and the `n_epochs` at which the certain ConvAE's testing Loss is minimized is in the discrete search space $\{x: x \leq 1000, 10|x, x \in \mathbb{N}\}$. As of stAE:tas, whilst the training losses of both the training and testing datasets decline over time, the loss becomes highly volatile after approximately
400 epochs trained. Final training loop hyperparameters used for each ConvAE are listed in Table [\[tab:aehype\]](#tab:aehype){reference-type="ref"
reference="tab:aehype"}.

## Random Forest

$\text{MAPE}$ is a measure of the quality of an estimator. It is
comparable across different scales as it quantifies error by percentage
rather than absolute value. $\text{MAPE}$ assesses prediction error and
model accuracy. Mathematically, the $\text{MAPE}$ for a particular
observation $y_i$ is defined as:

$$\text{MAPE} = ( \frac{1}{n} \sum_{j=1}^{n} \text{abs}( \frac{y_i - \hat{y}_i}{y_i} )) \times 100\%$$
where $n$ is the number of observations, $y_i$ the true response for the
$i$-th observation and $\hat{y}_i$ the model response for the $i$-th
observation. Similar to other types of mean error, a lower MAPE
indicates better model accuracy.

$\text{EVar}$ is used to quantify data spread. Generally, the explained
variance score can be written with the terms $y_i$ and $\hat{y}_i$ as
follows,

$$\text{EVar} = 1 - \frac{\text{Var}(y_i - \hat{y}_i)}{\text{Var}(y_i)}$$
where $\text{Var}()$ indicates variance. The explained variance score
ranges from 0 to 1, where 1 indicates perfect prediction. $\text{EVar}$
is also interpreted as the proportion of variance in the dependent
variable that is predictable from the independent variables.

Consider a set of independent observations $Y_1, Y_2, ..., Y_n$ which
are modeled as Poisson distributed with respective means
$\mu_1, \mu_2, ..., \mu_n$. In this context, the Poisson deviance is
defined as twice the difference between the log-likelihood of the
saturated model (a model with as many parameters as data points,
perfectly predicting the observed data) and the log-likelihood of the
proposed model. Mathematically, it is expressed as:

$$D = 2 \sum_{i=1}^{n} \left[ y_i \log\left(\frac{y_i}{\mu_i}\right) - (y_i - \mu_i) \right]$$

Here, $y_i$ denotes the observed count and $\mu_i$ the expected count
under the model for the $i$-th observation. The term
$y_i \log(y_i/\mu_i)$ arises from the log-likelihood of the saturated
model, and $(y_i - \mu_i)$ represents the contribution of each
observation to the log-likelihood of the proposed Poisson model.

For each combination of hyperparameter values in $\mathbf{G}_\text{RF}$,
model performance is evaluated using $k$-fold cross-validation. In this
study, Mean Absolute Percentage Error ($\text{MAPE}$) will be used as
the performance metric. This $k$-fold cross-validation would seek to
minimize mean $\text{MAPE}$ of the \"folds\", i.e., finding a certain
$\mathbf{A}^*\in\mathbf{G}_{\text{RF}}$ such that:
$$\mathbf{A}^* = \underset{\mathbf{A}}{\arg\min} \ (\ \text{mean}( \text{MAPE}(E_{n,m})) \ )$$
where $\mathbf{A}^*$ is a combination of hyperparameter values,
$E_{n,m}$ the set of predicted values with forest size $n$ at the $m$-th
fold, and $\text{MAPE}$ on the set of predicted values $E_{n,m}$, values
across the $k$ folds. Therefore, the objective would be to find the
value of $n$ that minimizes $\text{mean}( \text{MAPE}(E_{n,m}))$, the
mean $\text{MAPE}$ of all training-validation set combinations tried in
the process.



![ConvAE Training Loss at Various Epochs. Each panel of the grid is
labeled \[architecture\]:\[varname\] @ LR \[learning rate\], and present
training loss (not standardized) on a logarithmic Scale. Selected number
of epochs training is indicated by the dotted
line.](figs/AEloss.png){#fig:AEloss width="\\linewidth"}

::: subtable
0.5

::: {#tab:rfhype}
  Variable   Batch Size   `n_epochs`   Learning Rate   Code Size      

---------- ------------ ------------ --------------- ----------- -- --

  tas        32           380          8e-5            8              
  pr         32           390          1e-4            8              
  hwave      32           210          1.5e-4          8              
  cwave      32           230          1.5e-4          8              

  : RF Regression
:::
:::

::: subtable
0.8

::: {#tab:rfhype}
  `n_estimators`   `max_depth`   `min_samples_split`   `min_samples_leaf`   `ccp_alpha`

---------------- ------------- --------------------- -------------------- -------------

  500              20            2                     1                    0.0

  : RF Regression
:::
:::

![RF Expected and Observed Grain Yield for Each MLYP Province. In the
observation scatter, the darker dots are members of the training dataset
while the lighter are in the testing set. The line represents the
expected grain yield predicted by the RF
regressor.](figs/rf.png){#fig:e-o width="0.95\\linewidth"}

![sAE Model Architecture](figs/2dfrmwork.png){#fig:sAEarch
width="0.8\\linewidth"}

![stAE Model Architecture](figs/3dfrmwork.png){#fig:stAEarch
width="\\linewidth"}

![Taylor Diagram of CMIP6 Historical Model Reconstructions of
Meteorological Variables in MLYP through
1980-2014.](figs/taylorNew.png){#fig:taylor width="\\linewidth"}

# Information on CMIP6 GCM Used

[]{#sect:gcm label="sect:gcm"}

The Shared Socioeconomic Pathways outline several different pathways
based on varying degrees of socio-economic challenges to mitigation and
adaptation. These scenarios range from sustainable development to
regional rivalry and fragmentation [@Bond2022]. SSPs are integral to the
ScenarioMIP activity of CMIP6, providing narratives that guide the
projection of future emissions and land use in the models. The list of
SSPs included in this study can be found in
[\[tab:SSP\]](#tab:SSP){reference-type="ref" reference="tab:SSP"}. The
NEX-GDDP-CMIP6 dataset is obtained from NASA's NCCS THREDDS Data Server
[@tdsnexcmip62024]. More information about these GCMs can be found in
Table [\[tab:gcm\]](#tab:gcm){reference-type="ref" reference="tab:gcm"}.

A full list of the 25 GCMs selected and their information is included in
Table [\[tab:gcm\]](#tab:gcm){reference-type="ref" reference="tab:gcm"}.
[@Taylor2001] proposed a diagram that statistically summarizes how well
geospatial data match each other's patterns in terms of their
correlation (such as Pearson correlation) and the ratio of their
variances (therefore standard deviations). In this study, to evaluate
the performance of downscaled GCMs, standard deviation of each variable
and the data's Pearson correlation with the original datasets are
plotted onto a polar grid in Fig. [[7](https://github.com/zjmagou/MLYPGrain2024/wiki/Home/_edit#fig:taylor)](#fig:taylor){reference-type="ref"
reference="fig:taylor"}. Overall, the 25-model ensemble excels at
reconstructing historical mean, minimum and maximum temperatures while
demonstrating a degree of deviation from the precipitation dataset used,
with the ensemble uniformly having a correlation over 0.8 with the
observation datasets. However, the models are systemically biased. The
standard deviation of monthly mean of historical tas and daily
historical tasmax falls uniformly below the observation standard
deviation of the respective variable. The daily historical tasmin
ensemble has an average (excluding 1 outlier) of approximately 8.6,
which is, then, approximately 0.2degC more than the observation standard
deviation.