# Evaluation Statistics

Mean absolute percentage error ($\text{MAPE}$), coefficient of
determination, explained variance score ($\text{EVar}$), and the Poisson
deviance ($D$) scores are used for RF performance evaluation. MAPE and
$D$ are used in the assessment of RF hyperparameter optimization
success. All three metrics are used for comparison with the benchmark
model.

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

# Benchmark Models

(B1-FGLS, B2-RF, to be completed)

# Reconstruction of Historical Grain Yield with Model

![rf](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/1325fd20-3a74-4ac5-a031-563b0648278b)

ConvAE-RF Expected and Observed Grain Yield for Each MLYP Province. In the
observation scatter, the darker dots are members of the training dataset
while the lighter are in the testing set. The line represents the
expected grain yield predicted by the ConvAE-RF
regressor.

![rf_b2](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/034f3cbd-d5f5-457f-a238-8c946a2c2cc3)

B2-RF Expected and Observed Grain Yield for Each MLYP Province.