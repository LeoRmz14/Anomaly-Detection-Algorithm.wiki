## Functions

### *estimate_gaussian()*
- **Function**: Calculates the parameters of the Gaussian Distribution (*mean and variance*) of all features in the dataset.

> [!NOTE]
> It uses the mathematical description for calculating those parameters. More specifically, it uses the np.sum method to sum each element along a specified axis of the array. The axis=0 sums along the columns (which is okay because we want to calculate mu and var for each feature, which is a column)

- **Arguments**: X (ndarray) of dimensions (m,n) where m is the total observations and n the features.

- **Returns**: Vectors for both mu (ndarray) and var (ndarray) containing the values of the parameters for each feature.

### *multivariate_gaussian()*
- **Function**: Calculates the PDF for each example X under the multivariate gaussian distribution with parameters mu and var. The PDF for the multivariate Gaussian distribution is given by:

	$$p(X) = \frac{1}{(2\pi)^{k/2} \sqrt{\det(\Sigma)}} \exp \left( -\frac{1}{2} (X - \mu)^T \Sigma^{-1} (X - \mu) \right) \$$

- **Arguments**: X (ndarray) of dimensions (m,n) of data, mu (ndarray) of dimensions (n,) it has means for all features, var (ndarray) of dimensions (n,) it has variances of all features. 

- **Result**: Vector p (ndarray) containing the probability density of the multivariate gaussian distribution at each data point (each row).

> [!NOTE]
> - Regardless if var is a vector or a matrix, in this approach, it is treated as a matrix (covariance diagonal matrix if var is a vector). This accounts for generality in statistical modeling, making the function to handle complex scenarios when the full covariance matrix is given. 
> - The data X is mean normalized to ensure the data to be centered around the origin (this is necessary for computing the PDF, which assumes that the distribution is centered at the mean). 
> - *np.linalg.det()* is used for calculating the determinant of the covariance matrix. This is used to scale the distribution. This is part of the normalization factor that ensures the integral of the probability to be 1.
> - *np.matmul()* carries out matrix multiplication to compute the Mahalanobis distance, which is a measure of the distance between a point and the mean scaled by the covariance.
> - *np.linalg.pinv()* computes the pseudo-inverse of a matrix. In this context, it is used to ensure the computation of the Mahalanobis distance to be stable.

**The normalization factor**:
- $(2\pi)^{\frac{-k}{2}}$ and $\text{det}(var)^{\frac{1}{2}}$ are used to scale the distribution based on the spread (covariance) of the data. 

**Mahalanobis distance**
- $(X - \mu)^T \Sigma^{-1} (X - \mu)$ The use of the Mahalanobis distance is useful for having a standardized measure of distance taking into account the spread and correlations of the data. This allows for computing the elliptical contours (points that have the same probability density that form ellipses in 2D space, which have equal Mahalanobis distance around the mean).

### *visualize_fit()*:
- **Function**: Visualize the contour plots for the PDF of the Gaussian Distribution.
- **Arguments**: X (ndarray) of dimensions (m,n) of data, mu (ndarray) of dimensions (n,) it has means for all features, var (ndarray) of dimensions (n,) it has variances of all features. 
- **Result**: Contour plots for the PDF.

> [!NOTE]
> Stacking the grid points converts the grid into a suitable format for PDF evaluation (Simulating X type data, but for grid evaluation)


### *select_threshold()*:
- **Function**: Find the best threshold $varepsilon$ to use as a parameter for detecting anomalous behaviors on data points based on the probabilities (PDF) of a validation set and the corresponding ground truth.
- **Arguments**:  $y_{val}$ (ndarray) is the ground truth on the validation set, and $p_{val}$ (ndarray) probabilities on the validation set.

- **Results**: epsilon (float) and F1 (float), which represent the threshold chosen and the corresponding F1 score for that threshold respectively.

> [!NOTE]
> The way we get the value for $varepsilon$ is by trying different values in a loop and evaluate which is the best based on the $F_1$ score result. **Remember that High $F_1$ score indicates a good balance between precision and recall**.

