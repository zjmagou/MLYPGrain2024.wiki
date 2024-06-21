The model pipeline is reproduced here:

![pipenew](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/2dc05a44-fff2-4dba-9576-f3b157ca3464)

Two ConvAE architectures are proposed, with the spatial convolutional autoencoder (hereafter referred as the sAE) specialized in encoding 2d annual `hw_freq` and `cw_freq` datasets, and the spatio-temporal convolutional autoencoder (hereafter referred as the stAE) specialized in encoding 3d monthly `tas` and `pr` datasets.

![Artboard 1](https://github.com/zjmagou/MLYPGrain2024/assets/165925089/65278eec-64ec-4175-9c64-23a5da80d252)

ConvAEs are trained in batches with an unsupervised algorithm based on how well the decoder can reconstruct the sample from the code encoded by the encoder. Mean Squared Error (MSE) is used to quantify the reconstruction error (i.e., act as the model performance criterion); a higher total MSE loss of the batch penalizes the current weights. Backpropagation computes the gradients. The Adaptive Moment Estimation (Adam) optimizer then uses the computed gradients to update model parameters. For more information on ConvAE training, please reference page [Training & Tuning](https://github.com/zjmagou/MLYPGrain2024/wiki/Model-Training-and-Hyperparameter-Tuning).