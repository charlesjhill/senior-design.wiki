# Distance Between Samples and Distributions

The project hinges on quantifying how similar a training/sample distribution is to a reference test distribution. Statisticians have produced numerous distance measures.

## Kullback-Leibler Divergence

KL Divergence is one of the most popular. It is _asymmetric_, and it measures "divergence", a kind of "squared distance". It is strictly non-negative, where a value of 0 means the two distribution are equal "almost everywhere" (a technical term), with no upper bound.

Usually, the two distributions are $P$ and $Q$, where $P$ is measured data, and $Q$ an approximation/theory/model of $P$. ($P$ is test, $Q$ is synthetic?). For discrete distributions, it is defined as

$$ 
D_{KL}(P \parallel Q) = \sum_{x \in X} P(x) \log\left(\frac{P(x)}{Q(x)}\right)
$$

For continuous distributions, it is an integral instead:

$$
D_{KL}(P \parallel Q) = \int_{-\infty}^{\infty} p(x) \log \left( \frac{p(x)}{q(x)} \right)
$$

##  Bhattacharyya Distance

A symmetric result, it is also strictly non-negative. For two distributions $P$ and $Q$ over the same domain, it is defined as

$$
D_{B}(p, q) = - \log (BC(p, q))
$$

where 

$$
BC(p, q) = \sum_{x \in X} \sqrt{p(x) q(x)}
$$

is the Bhattacharyya coefficient for discrete distributions. For continuous distributions it is instead

$$
BC(p, q) = \int \sqrt{p(x)q(x)} dx
$$

When samples are all that is available, $BC$ can be computed by doing a summation over _partitions_ of the domain:

$$
BC(\bold{p}, \bold{q}) = \sum_{i=1}^{n} \sqrt{p_i \space q_i}
$$

where $\bold{p, q}$ are the samples, $n$ is the number of partitions, and $p_i, q_i$ are the number of items in each sample in the $i$-th partition. 

$BC$ is always in the interval [0, 1], and captures the amount of overlap between two statistical samples, with a value 0 resulting if there is no overlap at all. Therefore, the coefficient is not helpful for determining the _degree_ of difference between disjoint samples.

> The Hellinger Distance can also be computed via $BC$, and is defined as $\sqrt{1 - BC(P, Q)}$. It has a maximum of 1 when P gives probability 0 to everything which Q assigns non-zero probability, and vice versa.

## Applications to Our Problem

So, how do we measure the overlap of two datasets which exist in the SAR domain? How do you a quantify a distribution when all we have are samples? 

The synthetic data is an image, of course, but each training example can be characterized by a finite number of features (operating characteristics, or OCs): azimuth, sweep angle, elevation, type of vehicle, degree of articulation, and so on. Each feature is either discrete (like type of vehicle, or weather condition) or can be discretized into bins such that $D_B$ or $D_{KL}$ can be computed between the two datasets with respect to a given feature or set of features. For instance, we can construct the distributions of vehicle articulations between the training and test sets, then compute either distance metric for that particularly feature of the data. 

Trying to apply one of these similarity measures to the raw image data would likely be catastrophic. Even if each image is a modest 60x60 pixels, that would still represent more 3600 dimensions or features per sample (assuming only the magnitude information of the SAR imagery is utilized). In such a high-dimensional space, each sample would lie on boundary of the hyper-sphere in the embedding space, and consequently, the distances between samples would likely have little to no informational value. Treating each image instead as a basket of higher-level features embeds each image in a much lower dimensional space where analysis can be more useful. 

Of course, we can also determine distance between distributions constructed from combinations of features (e.g., degree of articulation _and_ type of vehicle). If we interested in $d$ features and each feature has a domain of size $k$, this results in $k^d$ different joint-partitions which need to be computed, and this can cause an explosion in the number of partitions we need to populate from the sample. If the sample is not comprehensive enough, some of these partitions will likely be empty. If the features themselves are independent, we can assume that the distance between the two multi-dimensional distributions is a function of the distances for each one-dimensional slice. However, it is definitionally the case with the given basket of operating characteristics that some features are dependently related to others. The easiest way around this issue to generate a generously sized synthetic distribution which contains ample amounts of samples for each partition of interest.

Another challenge is inferring from conclusions about our _sample_ to conclusions about their underlying _distributions_. "Distribution" has been used for brevity throughout this article, but we need to remember that there will error in our measurements since we are indeed using samples. Using [bootstrapping](https://en.wikipedia.org/wiki/Bootstrapping_(statistics)), can alleviate this.

### On Bootstrapping

Bootstrapping is typically useful for estimating the distribution of a statistic (e.g., mean, variance) without relying on existing theory like z- or t- scores. The primary method for doing so is the Monte Carlo technique for resampling. This involves sampling-with-replacement from the original dataset until we have a "resample" which is the same size as the original dataset. Then, the statistic of interest can be computed from the resample and the process repeated to get a more precise picture of the distribution on the statistic of interest. 

In our case, we could bootstrap the synthetic dataset to create resamples, then compute distance measures between the resamples and our target/test dataset. This gives us the ability to estimate the error on our measurement of distance between two datasets. 

