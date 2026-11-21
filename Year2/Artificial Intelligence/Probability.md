- **Sample Space (**$\Omega$**):** The set of all possible outcomes of a random experiment. It can be finite, countably infinite, or uncountably infinite.
- **Event (**$A$**):** A subset of the sample space ($A \subseteq \Omega$). An event occurs if the outcome of the experiment belongs to $A$.
- **Event Space (**$\mathcal{F}$**):** The set of all events. For a discrete sample space with $n$ elements, the event space contains $2^n$ possible events.
- **Partition:** A collection of mutually disjoint subsets of $\Omega$ whose union forms the complete sample space.
- **Set Operations on Events:**
    - **Complement (**$A^c$**):** The event that $A$ does not occur
    - **Union (**$A \cup B$**):** The event that $A$, $B$, or both occur
    - **Intersection (**$A \cap B$**):** The event that both $A$ and $B$ occur
## Conditional Probability
$$P(A\mid B) = \frac{P(A\cap B)}{P(B)}$$
**Bayes rule:**
	If $P(A) > 0$
$$P(B \mid A) = \frac{P(A \mid B)P(B)}{P(A)} = \frac{P(A \mid B)P(B)}{P(A \mid B)P(B) + P(A \mid B^c)P(B^c)}$$ 
## Independence
- If events $A$ and $B$ are independent: $P(A\cap B) = P(A)P(B) \implies P(A\mid B) = P(A)$ 
**Conditional independence:** Means A and B are independent once C is known
	 $A\ \bot\ B\ |\ C$
	 $C$ skews information stronger to one side than A or B do to each other

## Random Variables
### Discrete
**Discrete Random Variable** $X$ maps outcome $w\in \Omega$ to a real number $X: \Omega \rightarrow \mathbb{R}$
	$\Omega$ - Total sample space of outcomes
**Probability Mass Function (PMF)**: Probability measure of event corresponding to x
	$P_X(x) = P(X = x)$ : Probability that random variable $X$ = outcome $x$
	$\sum_{x\in X(\Omega)}P_{X}(x)=1$
**Cumulative Distribution Function (CDF)**: Non decreasing function of $F_X(x) = P(X \le x)$
	$F_X(-\infty) = 0\ ,\ F_X(\infty) = 1$ 
#### Distributions
- **Bernoulli distribution ($X \sim \text{Bernoulli}(p)$):** Discrete distribution with two possible outcomes
	Success = 1 & Failure = 0
- **Binomial distribution ($X \sim \text{Binomial}(n, p)$):** Sum of $n$ independent Bernoulli trials
	$k$ heads in $n$ trials gives each trial a probability $p^k(1-p)^{n-k}$
- **Geometric distribution ($X \sim \text{Geometric}(p)$):** Number of trials needed to obtain the first success
	$\text{PMF: } P(X = k) = (1-p)^{k-1}p \quad \text{for } k \in \{1, 2, 3, \dots\} \quad$
### Continuous
- Random Variables have an uncountable range
**Probability Density Function (PDF):** $f_X(x) \ge 0$ such that $P(a \le X \le b) = \int_a^b f_X(x) dx$
	$\int_{-\infty}^\infty f_X(x) dx = 1$
	**Relation to CDF:** $f_X(x) = \frac{d}{dx} F_X(x)$
#### Distributions
- **Uniform distribution ($X \sim \text{Uniform}(a, b)$):** Flat density over $[a,b]$
	$\text{PDF: } f_X(x) = \frac{1}{b-a}, \quad \text{CDF: } F_X(x) = \frac{x-a}{b-a} \quad (a \le x \le b) \quad$
- **Normal distribution ($X \sim \mathcal{N}(\mu, \sigma^2)$):** Symmetric bell curve centred at $\mu$ with variance $\sigma^2$
	$\text{PDF: } f_X(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right) \quad$
## Likelihood
	Data fixed, parameters (probabilities) vary
**Estimator (**$\hat{\Theta}(X)$**):** A function of the random sample before data is collected (a random variable)
**Estimate (**$\hat{\theta}$**):** The specific numerical value calculated after observing concrete sample data.
**Likelihood function:** $L(\theta\mid x) = P(x \mid \theta)$ 
### Maximum Likelihood Estimation (MLE)
	Method to find best possible parameter to explain observed data
**Core principle:** Take the maximum $\hat{\theta}_{MLE}$ that makes observed data most probable
	$\hat{\theta}_{\text{MLE}} = \arg\max_\theta L(\theta \mid x)$
**Log-Likelihood:** maximising log-likelihood = maximising likelihood
	Allows for easier calculus as it becomes a derivate of sums instead of products
	$\arg\max_\theta \log L(\theta \mid x)$

## Logistic Regression as a Discriminative Model
**Discriminative model:** Models conditional distribution $P(Y\mid X)$ rather than feature distribution $P(X,Y)$
**Probabilistic setup:** Label $Y\in \{0,1\}$ on input vector $x$ follows a Bernoulli distribution
	$Y\mid x \sim \text{Bernoulli}(p_\theta(x))$ 
### Sigmoid function
**Problem:** Trying to relate $p_\theta(x)$ to $\theta^Tx$, but $p_\theta(x) \in [0,1]$ while $\theta^Tx \in (-\infty,+\infty)$ 
**Solution:** Using Log-Odds: $\log(\frac{p}{1 - p})$ 
$$\log\frac{p_\theta(x)}{1-p_\theta(x)} = \theta^Tx$$
Rearranging for $p_\theta(x)$ gives us the sigmoid function:
$$p_\theta(x) = \sigma(\theta^Tx) = \frac{1}{1+\exp(-\theta^Tx)}$$
### Cross Entropy Loss
	Error in model weights given a dataset
**Objective:** Given we know $(x_i,y_i)$, we are trying to find the parameters $\theta$ such that likelihood is maximised.
Since $Y\mid x\sim \text{Bernoulli}(p_\theta(x))$, we can derive the likelihood function which needs to be maximised:
$$P(Y_i = y_i \mid \mathbf{x}_i) = p_{\boldsymbol{\theta}}(\mathbf{x}_i)^{y_i} \bigl(1 - p_{\boldsymbol{\theta}}(\mathbf{x}_i)\bigr)^{1 - y_i}$$
To get **log-likelihood** $\ell_\theta$ across whole dataset, we multiply the probabilities together and log it:
$$\ell(\boldsymbol{\theta}) = \sum_{i=1}^{n} \Bigl[ y_i \log p_{\boldsymbol{\theta}}(\mathbf{x}_i) + (1 - y_i) \log\bigl(1 - p_{\boldsymbol{\theta}}(\mathbf{x}_i)\bigr) \Bigr]$$
Cross-Entropy Loss $\mathcal{L}_\text{BCE} = -\ell(\theta)$
