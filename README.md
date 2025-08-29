---
title: "Asymptotic Theory in Regression"
author: "Ananyo Dey <br> Kaustav Paul <br> Shreya Chatterjee"
institute: Indian Statistical Institute, Delhi Center
Date: "2024.04.18"

format: 
    revealjs:
        transition: slide
        theme: serif
        fontsize: 150%
        scrollable: true
        incremental: true
        footer: Indian Statistical Institute, Delhi
editor: visual
---

## Multiple Linear Regression

### The Set-Up:

-   Suppose $(Y_1, \mathbf{x_1}^T), (Y_2, \mathbf{x_2}^T) , \cdots , (Y_n, \mathbf{x_n}^T)$ be n tuples of observations.

-   For $n \geq 1,$ the model for multiple linear regression is, $$Y_i = \mathbf{x_i}^T\mathbf{\beta} + \epsilon_i, \hspace{5mm} i = 1, 2, \cdots, n$$ Where $\mathbf{x_1}, \mathbf{x_2}, \cdots, \mathbf{x_n} \in \mathbb{R}^p$ are vectors of dimension $p \leq n$.

-   In vector-matrix notation it is, $$\mathbf{Y_n} = \mathbf{X_n}\mathbf{\beta} + \mathbf{\epsilon_n}$$ where $\mathbf{\beta}$ is the vector of unknown p parameters in the model.

-   The Ordinary Least Square (OLS) estimator of $\mathbf{\beta}$ is $$\mathbf{\hat{\beta}_n} = (\mathbf{X_n}^T\mathbf{X_n})^{-1}\mathbf{X_n}^T\mathbf{Y_n}$$

-   It depends on sample size $n$. So,

    -   We want to check its consistency for $\mathbf{\beta}$ for large n.
    -   If it is consistent, then we want to find its asymptotic distribution.

# Case 1 : Fixed Effect Model

## Consistency of OLS Estimator

-   $\mathbf{\hat{\beta}_n}$ is weakly consistent for $\mathbf{\beta}$ (i.e., $\mathbf{\hat{\beta}_n} \xrightarrow{\mathbb{P}} \mathbf{\beta}$, as $n \rightarrow \infty$), if $\hat{\beta}_{ni} \xrightarrow{\mathbb{P}} \beta_i$

    -   $\mathbb{E}(\hat{\beta}_{ni}) = \beta_i$, i.e., $\mathbb{E}(\mathbf{\hat{\beta}_n}) = \mathbf{\beta}$
    -   $Var(\hat{\beta}_{ni}) \rightarrow 0,$ as $n \rightarrow \infty$, i.e., diagonal elements of $Var(\mathbf{\hat{\beta}_n}) \rightarrow 0$

-   Now, we have \begin{align} \mathbf{\hat{\beta}_n}
      &= (\mathbf{X_n}^T\mathbf{X_n})^{-1}\mathbf{X_n}^T\mathbf{Y_n}\\
      &= (\mathbf{X_n}^T\mathbf{X_n})^{-1}\mathbf{X_n}^T(\mathbf{X_n}\mathbf{\beta} + \mathbf{\epsilon_n}) \\
      &= \mathbf{\beta} + (\mathbf{X_n}^T\mathbf{X_n})^{-1}\mathbf{X_n}^T\mathbf{\epsilon_n}
    \end{align}

-   Therefore,

    -   $\mathbb{E}(\mathbf{\hat{\beta}_n}) = \mathbf{\beta} + (\mathbf{X_n}^T\mathbf{X_n})^{-1}\mathbf{X_n}^T \mathbb{E}(\mathbf{\epsilon_n})$
    -   $Var(\mathbf{\hat{\beta}_n}) = (\mathbf{X_n}^T\mathbf{X_n})^{-1}\mathbf{X_n}^T Var(\mathbf{\epsilon_n})\mathbf{X_n}(\mathbf{X_n}^T\mathbf{X_n})^{-1}$

## Checking the Criteria:

-   We assume that $\epsilon_i$'s are i.i.d with mean 0 and variance $\sigma^2 \lt \infty$.

-   Then, $\mathbb{E}(\mathbf{\epsilon_n}) = \mathbf{0} \iff \mathbb{E}(\mathbf{\hat{\beta}_n}) = \mathbf{\beta}$ holds.

-   Then, $Var(\mathbf{\epsilon_n}) = \sigma^2\mathbf{I_n}$. So,$$Var(\mathbf{\hat{\beta}_n}) = \sigma^2 (\mathbf{X_n}^T\mathbf{X_n})^{-1}$$

-   Therefore, diagonal elements of $Var(\mathbf{\hat{\beta}_n}) \rightarrow 0$, if diagonal elements of $(\mathbf{X_n}^T\mathbf{X_n})^{-1} \rightarrow 0,$ as $n \rightarrow \infty$

-   Alternatively, let us consider $\mathbf{\hat{\beta}_n}$ in some other way: \begin{align} \mathbf{\hat{\beta}_n} &= \mathbf{\beta} + (\mathbf{X_n}^T\mathbf{X_n})^{-1}\mathbf{X_n}^T \mathbf{\epsilon_n}\\
      &= \mathbf{\beta} + n(\mathbf{X_n}^T\mathbf{X_n})^{-1}\frac{1}{n}\mathbf{X_n}^T \mathbf{\epsilon_n}\\
    \end{align}

-   In order to show, $\mathbf{\hat{\beta}_n} \xrightarrow{\mathbb{P}} \mathbf{\beta}$, as $n \rightarrow \infty$ we need to show the following under some assumptions: $$n(\mathbf{X_n}^T\mathbf{X_n})^{-1}\frac{1}{n}\mathbf{X_n}^T \mathbf{\epsilon_n} \xrightarrow{\mathbb{P}} 0$$

-   Here we need,

    -   $\frac{1}{n}\mathbf{X_n}^T\mathbf{X_n} \rightarrow \mathbf{W}$ where $\mathbf{W}$ is an invertible matrix
    -   $\frac{1}{n}\mathbf{X_n}^T \mathbf{\epsilon_n} \xrightarrow{\mathbb{P}} 0$

## Checking the Criteria: (Contd.)

Now, if we want to show $\frac{1}{n}\mathbf{X_n}^T \mathbf{\epsilon_n} \xrightarrow{\mathbb{P}} \mathbf{0}$, then we have to show the element wise convergence, i.e., $\frac{1}{n}\mathbf{x_{(i)}}^T \mathbf{\epsilon_n} \xrightarrow{\mathbb{P}} 0$, where $\mathbf{x_{(i)}}$ is the $i^{th}$ column of $X_n$.

To show this we have the following result :

### Result:

-   Suppose $Z_1, Z_2, \cdots$ are INDEPENDENT random variables satisfying,

    -   $\sum_{i=1}^{n}\mathbb{P}(|Z_i|>n) \rightarrow 0$
    -   $\frac{1}{n^2}\sum_{i=1}^{n}\mathbb{E}[Z_i^2 \mathbf{1}_{\{|Z_i| \leq n\}}] \rightarrow 0$

-   Then, $\bar{Z}_n - \mu_n \xrightarrow{\mathbb{P}} 0$, as $n \rightarrow \infty$, where $\mu_n = \frac{1}{n}\sum_{i=1}^{n}\mathbb{E}(Z_i \mathbf{1}_{\{|Z_i|\leq n\}})$

## Checking the Criteria: (Contd.)

-   We have $\frac{1}{n}\mathbf{x_{(i)}}^T \mathbf{\epsilon_n} = \frac{1}{n}\sum_{j=1}^{n}x_{ji} \epsilon_j$

-   Now consider $x_{ji} \epsilon_j$ in place of $Z_i$.

-   Now we will check the conditions: \begin{align}\sum_{j=1}^{n}\mathbb{P}(|x_{ji} \epsilon_j|>n)
      &\leq \sum_{j=1}^{n}\frac{Var(x_{ji} \epsilon_j)}{n^2}\\
      &= \frac{1}{n^2} \sum_{j=1}^{n} \sigma^2x_{ji}^2\\
      &= \sigma^2\frac{1}{n^2} \sum_{j=1}^{n}x_{ji}^2
    \end{align}

-   Therefore, we will have $\sum_{j=1}^{n}\mathbb{P}(|x_{ji} \epsilon_j|>n)\rightarrow 0$, as $n \rightarrow \infty$, if

    -   $\frac{1}{n^2} \sum_{j=1}^{n}x_{ji}^2 \rightarrow 0$

## Checking the Criteria: (Contd.)

\begin{align}
  \frac{1}{n^2}\sum_{j=1}^{n}\mathbb{E}[x_{ji}^2 \epsilon_j^2 \mathbf{1}_{\{|x_{ji} \epsilon_j| \leq n\}}]
  &= \frac{1}{n^2}\sum_{j=1}^{n}x_{ji}^2 \mathbb{E}[\epsilon_j^2 \mathbf{1}_{\{|x_{ji} \epsilon_j| \leq n\}}]\\
  &\leq \frac{1}{n^2}\sum_{j=1}^{n}x_{ji}^2 \mathbb{E}[\epsilon_j^2]\\
  &= \frac{1}{n^2}\sum_{j=1}^{n}x_{ji}^2 \sigma^2\\
  &= \sigma^2\frac{1}{n^2}\sum_{j=1}^{n}x_{ji}^2
\end{align}

-   Therefore, we will have $\frac{1}{n^2}\sum_{j=1}^{n}\mathbb{E}[x_{ji}^2 \epsilon_j^2 \mathbf{1}_{\{|x_{ji} \epsilon_j| \leq n\}}]\rightarrow 0$, as $n \rightarrow \infty$, if
    -   $\frac{1}{n^2} \sum_{j=1}^{n}x_{ji}^2 \rightarrow 0$
-   Therefore, $\frac{1}{n}\sum_{j=1}^{n}x_{ji} \epsilon_j - \mu_n \xrightarrow{\mathbb{P}} 0$, as $n \rightarrow \infty$, where $\mu_n = \frac{1}{n}\sum_{j=1}^{n}\mathbb{E}(x_{ji} \epsilon_j \mathbf{1}_{\{|x_{ji} \epsilon_j|\leq n\}})$, if
    -   $\frac{1}{n^2} \sum_{j=1}^{n}x_{ji}^2 \rightarrow 0$

## Checking the Criteria: (Contd.)

-   We have, $\mu_n = \frac{1}{n}\sum_{j=1}^{n}\mathbb{E}(x_{ji} \epsilon_j \mathbf{1}_{\{|x_{ji} \epsilon_j|\leq n\}})$

-   Also, $\mathbb{E}(x_{ji} \epsilon_j) = 0$, as $\mathbb{E}(\epsilon_j) = 0$

-   So, \begin{align}
    \frac{1}{n}|\sum_{j=1}^{n}\mathbb{E}(x_{ji} \epsilon_j) - \mu_n| &= \frac{1}{n}|\sum_{j=1}^{n}\mathbb{E}(x_{ji} \epsilon_j \mathbf{1}_{\{|x_{ji} \epsilon_j|\gt n\}})|\\
    &\leq \frac{1}{n}|\sum_{j=1}^{n}\sqrt{\mathbb{E}(x_{ji}^2 \epsilon_j^2) \mathbb{P}(|x_{ji} \epsilon_j|\gt n)}|\\
    &\leq \frac{1}{n}|\sum_{j=1}^{n}\sqrt{x_{ji}^2 \sigma^2}|\\
    &\leq \sigma\frac{1}{n}\sum_{j=1}^{n}|x_{ji}|
    \end{align}

-   Therefore, $\mu_n \rightarrow \frac{1}{n}\sum_{j=1}^{n}\mathbb{E}(x_{ji} \epsilon_j)=0$, as $n \rightarrow \infty$, if

    -   $\frac{1}{n} \sum_{j=1}^{n}|x_{ji}| \rightarrow 0$

## Conditions Obtained for Consistency of OLS Estimator:

-   Therefore, we got $\frac{1}{n}\sum_{j=1}^{n}x_{ji} \epsilon_j \xrightarrow{\mathbb{P}} 0, \forall i, i = 1, 2, \cdots, p$, as $n \rightarrow \infty$, if

    -   $\frac{1}{n^2} \sum_{j=1}^{n}x_{ji}^2 \rightarrow 0, \forall i$
    -   $\frac{1}{n} \sum_{j=1}^{n}|x_{ji}| \rightarrow 0, \forall i$

-   This leads us to, $\frac{1}{n}\mathbf{X_n}^T \mathbf{\epsilon_n} \xrightarrow{\mathbb{P}} \mathbf{0}$, as $n \rightarrow \infty$

-   Thus, we got $\mathbf{\hat{\beta}_n} \xrightarrow{\mathbb{P}} \mathbf{\beta}$, as $n \rightarrow \infty$ if,

    -   $\epsilon_i$'s are i.i.d with mean 0 and variance $\sigma^2$
    -   $\frac{1}{n^2} \sum_{j=1}^{n}x_{ji}^2 \rightarrow 0, \forall i, i = 1, 2, \cdots, p$
    -   $\frac{1}{n} \sum_{j=1}^{n}|x_{ji}| \rightarrow 0, \forall i, i = 1, 2, \cdots, p$
    -   $\frac{1}{n}\mathbf{X_n}^T\mathbf{X_n} \rightarrow \mathbf{W}$, where $\mathbf{W}$ is an invertible matrix.

-   These four conditions make the OLS estimator consistent.

# Asymptotic Distribution

## Asymptotic Distribution of OLS Estimator

-   Recall the setup
    -   For the $$Y_i = \mathbf{x_i}^{T} \beta + \epsilon_i$$ $i=1, 2, \cdots, n$. where $\epsilon_1, \epsilon_2, \cdots, \epsilon_n$ are independently $\mathbb{E}(\epsilon_i) = 0$ and $Var(\epsilon_i)$ = $\sigma^2 < \infty$ and $\mathbf{x_1}, \mathbf{x_2}, \cdots, \mathbf{x_n} \in \mathbb{R}^p$ are fixed vectors of dimension $p \leq n$
-   Recall the multivariate setup of **Lindeberg-Feller CLT**
    -   Let $\mathbf{X_1}, \mathbf{X_2}, \cdots$ be independent random variables with $\mathbb{E}(\mathbf{X_j}) = \mathbf{0}$ and $Var(\mathbf{X_j}) = \mathbf{\Sigma_j}$. Suppose that $\frac{1}{n} (\mathbf{\Sigma_1} + \mathbf{\Sigma_2} + \cdots + \mathbf{\Sigma_n}) \rightarrow \mathbf{\Sigma}$, as $n \rightarrow 0$ and $$\forall \epsilon > 0, \hspace{2mm} \frac{1}{n} \sum_{j=1}^n \mathbb{E}(||\mathbf{X_j}||^2 \mathbf{1}_{\{||\mathbf{X_j}|| > \epsilon \sqrt{n}\}}) \rightarrow 0$$ as $n \rightarrow \infty$
    -   Then $\frac{1}{\sqrt{n}} \sum_{i=1}^n \mathbf{X_i} \xrightarrow[]{\mathcal{D}} N(\mathbf{0}, \mathbf{\Sigma})$ as $n \rightarrow \infty$
-   But here we use much general version of this theorem,
    -   Let $\mathbf{U_1}, \mathbf{U_2}, \cdots$ be independent random variables with $\mathbb{E}(\mathbf{U_j}) = \mathbf{0}$ and cov$(\mathbf{U_j}) < \infty$ for $i = 1,2, \cdots, n$
    -   Suppose that $\mathbf{\tilde{U_i}} = (\sum_{j=1}^n \text{cov}(\mathbf{U_j}))^{-\frac{1}{2}} \mathbf{U_i}$ $i = 1,2, \cdots, n$ and $$\forall \epsilon > 0, \hspace{2mm} \sum_{j=1}^n \mathbb{E}(||\mathbf{\tilde{U_j}}||^2 \mathbf{1}_{\{||\mathbf{\tilde{U_j}}|| > \epsilon\}}) \rightarrow 0$$ as $n \rightarrow \infty$ then,
    -   $\sum_{i=1}^n \tilde{U_i} \xrightarrow[]{\mathcal{D}} N(\mathbf{0}, I_p)$ as $n \rightarrow \infty$

## Distribution {.scrollable}

-   Consider the estimate of $\mathbf{\beta}$ as \begin{align} \mathbf{\hat\beta_n} &= (\mathbf{X_n}^T \mathbf{X_n})^{-1} \mathbf{X_n}^T\mathbf{Y_n} \\ &= \beta + (\mathbf{X_n}^T\mathbf{X_n})^{-1} \mathbf{X_n}^T\mathbf{\epsilon_n} \end{align} where $\mathbf{X_n} = (\mathbf{x_1}, \cdots, \mathbf{x_n})^T$ and $\mathbf{Y_n} = (Y_1, \cdots, Y_n)^T$

-   $(\mathbf{X_n}^T\mathbf{X_n})^{\frac{1}{2}} (\mathbf{\hat\beta_n} - \mathbf{\beta}) = (\mathbf{X_n}^T\mathbf{X_n})^{-\frac{1}{2}} \mathbf{X_n}^T\mathbf{ \epsilon_n} = (\mathbf{X_n}^T\mathbf{X_n})^{-\frac{1}{2}} \sum_{i=1}^n \mathbf{x_i \epsilon_i}$

-   Take $U_i = \mathbf{x_i \epsilon_i}$ then cov($U_i$) = $\sigma^2 \mathbf{x_i x_i}^T$

-   Then $\tilde{U_i} = (\sigma^2 \sum_{i=1}^n \mathbf{x_i x_i}^T)^{-\frac{1}{2}} \mathbf{x_i \epsilon_i} = (\sigma^2 \mathbf{X_n}^T\mathbf{X_n})^{-\frac{1}{2}} \mathbf{x_i \epsilon_i}, \hspace{3mm} i = 1, 2, \cdots, n$

-   Enough to show that $$\sum_{j=1}^n \mathbb{E}||\mathbf{\tilde{U_i}}||^2\mathbf{1}_{\{||\mathbf{\tilde{U_i}}|| > \delta\}} \rightarrow 0$$ as $n \rightarrow \infty$ under some suitable condition.

## Distribution (Contd.)

-   we have each $\delta > 0$, \begin{align} \sum_{j=1}^n \mathbb{E}[||\mathbf{\tilde{U_i}}||^2\mathbf{1}_{\{||\mathbf{\tilde{U_i}}|| > \delta\}}]
    &= \sum_{i=1}^n \mathbb{E}[||(\sigma^2 \mathbf{X_n}^T\mathbf{X_n})^{-\frac{1}{2}} \mathbf{x_i \epsilon_i}||^2 \mathbf{1}_{\{||(\sigma^2 \mathbf{X_n}^T\mathbf{X_n})^{-\frac{1}{2}} \mathbf{x_i \epsilon_i}|| > \delta \}}]\\ 
    &= \frac{1}{\sigma^2} \sum_{i=1}^n \mathbf{x_i}^T \mathbf{(X_n}^T\mathbf{X_n)}^{-1} \mathbf{x_i} \mathbb{E}[(\epsilon_i^2) \mathbf{1}_{\{\mathbf{x_i}^T \mathbf{(X_n}^T\mathbf{X_n)}^{-1}\mathbf{x_i}\epsilon_i^2 > \delta^2 \sigma^2\}}]\\ 
    &\leq \frac{p}{\sigma^2} \mathbb{E}[(\epsilon_1^2)\mathbf{1}_{\{(max_{1\leq i \leq n} h_{ii})\epsilon_1^2 > \delta^2 \sigma^2\}}]\\ 
    &= \frac{p}{\sigma^2} \mathbb{E}[(\epsilon_1^2)\mathbf{1}_{\{|\epsilon_1|>\delta \sigma/\sqrt{\max_{1\leq i \leq n}h_{ii}}\}}] \rightarrow 0 \end{align} if $\text{max}_{1 \leq i \leq n}h_{ii} \rightarrow 0$

## Asymptotic Distribution

-   Thus we have,
    -   $\sqrt{n}\sigma^{-1} (n^{-1}\mathbf{X_n^T X_n})^{\frac{1}{2}}(\hat\beta_n - \beta) \xrightarrow[]{\mathcal{D}} N(0,I_p)$ as $n \rightarrow \infty$ if $\max_{1\leq i \leq n}h_{ii} \rightarrow 0$
    -   Additionally if we assume that $\frac{1}{n}\mathbf{X_n^T X_n}\xrightarrow{\mathbb{P}} \mathbf{W}$ where $\mathbf{W}$ is invertible matrix, then we have $$\sqrt{n}(\hat\beta_n - \beta) \xrightarrow[]{\mathcal{D}} N(0,\sigma^2 \mathbf{W}^{-1})$$

# Random Covariates

## The Model {.scrollable}

::: incremental
-   We have a response variable $y$ and $p$ covariates $X_1, X_2, ..., X_p$.
-   We have $n$ observations of the set up $(y, \mathbf{x})$.
-   We consider the model $$y = \beta_0 + \beta_1x_1 + ... + \beta_px_p + \epsilon$$
-   We assume that $(\mathbf{x_1}, \epsilon_1), (\mathbf{x_2}, \epsilon_2), ..., (\mathbf{x_n}, \epsilon_n)$ identical and independently distributed.
-   The model in vector-matrix form is thus $$\mathbf{y} = X\mathbf{\beta} + \mathbf{\epsilon}$$
-   The rows of $X$ are identically and independently distributed.
-   The elements of $\epsilon$ are identically and independently distributed.
:::

## Estimates of the Parameters

Given the linear regression model $$\mathbf{y} = X\mathbf{\beta} + \mathbf{\epsilon}$$ the least sum of squares estimate of $\mathbf{\beta}$ at sample size $n$ is given by $$\mathbf{\hat{\beta_n}} = (X_n'X_n)^{-1}X_n'\mathbf{y}$$

## Is $\mathbf{\hat{\beta_n}}$ consistent for $\mathbf{\beta}$? {.scrollable}

**To check:** $\mathbf{\hat{\beta_n}} \xrightarrow{\mathbb{P}} \mathbf{\beta}$

We have

::: fragment
$\mathbf{\hat{\beta_n}} = (X_n'X_n)^{-1}X_n'\mathbf{y}$
:::

::: fragment
$\implies \mathbf{\hat{\beta_n}} = (X_n'X_n)^{-1}X_n'\mathbf{y}$
:::

::: fragment
$\implies \mathbf{\hat{\beta_n}} = (X_n'X_n)^{-1}X_n'(X_n\mathbf{\beta} + \mathbf{\epsilon})$
:::

::: fragment
$\implies \mathbf{\hat{\beta_n}} = \mathbf{\beta} + (X_n'X_n)^{-1}X_n'\mathbf{\epsilon}$
:::

::: fragment
$\implies \mathbf{\hat{\beta_n}} - \mathbf{\beta} = (X_n'X_n)^{-1}X_n'\mathbf{\epsilon}$
:::

::: fragment
Need to check if $(X_n'X_n)^{-1}X'_n\mathbf{\epsilon} \xrightarrow{\mathbb{P}} 0$.
:::

## Is $\mathbf{\hat{\beta_n}}$ consistent for $\mathbf{\beta}$? (Contd.) {.scrollable}

::: fragment
We have seen:
:::

::: fragment
$\mathbf{\hat{\beta_n}} - \mathbf{\beta}$
:::

::: fragment
$= (X_n'X_n)^{-1}X_n'\mathbf{\epsilon}$
:::

::: fragment
$= \sum_{i=1}^n(X_n'X_n)^{-1}\mathbf{x_{(i)}}\epsilon_i$, where $\mathbf{x_{(i)}'}$ is the $i^{th}$ row in $X_n$
:::

::: fragment
$= n(X_n'X_n)^{-1}\frac{1}{n}\sum_{i=1}^n\mathbf{x_{(i)}}\epsilon_i$
:::

## Assumptions

::: fragment
**Assumption 1:** $\mathbb{E}(\epsilon_1|\mathbf{x_{(1)}}) = 0$
:::

::: fragment
**Assumption 2:** $\mathbb{E}|X_{1i}\epsilon_1| < \infty$ for all $i = 1,...,p$.
:::

::: fragment
Under Assumption 1 & 2:
:::

::: fragment
$\mathbb{E}(\mathbf{x_{(1)}}\epsilon_1)$
:::

::: fragment
$= \mathbb{E}_{\mathbf{x_{(1)}}}\mathbb{E}(\mathbf{x_{(1)}}\epsilon_1|\mathbf{x_{(1)}})$
:::

::: fragment
$= \mathbf{0}$
:::

::: fragment
If Assumption 1 & 2 holds true, by SLLN,$$\frac{1}{n}\sum_{i=1}^n\mathbf{x_{(i)}}\epsilon_i \xrightarrow{as} \mathbf{0}$$
:::

## Some More Assumptions

::: fragment
**Assumption 3:** $\mathbb{E}|X_{1i}X_{1j}| < \infty$ for all $i,j \in \{1,2,...p\}$
:::

::: fragment
Under Assumption 3,
:::

::: fragment
$\frac{1}{n}(X'_nX_n)$
:::

::: fragment
$= \frac{1}{n}\sum_{i=1}^n\mathbf{x_{(i)}}\mathbf{x'_{(i)}}$
:::

::: fragment
$\xrightarrow{as} \mathbb{\Sigma}$, where $\Sigma = \mathbb{E}(\mathbf{x_{(1)}x'_{(1)}})$
:::

::: fragment
Then, $n(X_n'X_n)^{-1}\xrightarrow{as} \mathbb{\Sigma}^{-1}$
:::

::: fragment
Then under assumptions 1, 2 & 3, $$\mathbf{\hat{\beta}_n - \beta} \xrightarrow{as} \mathbf{0}$$
:::

## Asymptotic Distribution of $\mathbf{\hat{\beta}_n}$

::: fragment
To find the right scaling sequence $\{a_n\}$ such that $$a_n(\mathbf{\hat{\beta}_n} - \mathbf{\beta}) \xrightarrow{d} \text{a non-degenerate distribution}$$
:::

::: fragment
We have already seen,
:::

::: fragment
$\mathbf{\hat{\beta}_n - \beta}$ $= n(X'X)^{-1}\frac{1}{n}\sum_{i=1}^n\mathbf{x_{(i)}}\epsilon_i$
:::

::: fragment
**Assumption 4:** $\mathbb{E}|\epsilon_1^2X_{1i}x_{1j}| < \infty$, for all $i,j \in \{1,2,...p\}$
:::

::: fragment
Under all previous assumptions, $$\mathbf{x_{(1)}}\epsilon_1, \mathbf{x_{(2)}}\epsilon_2,... \sim (\mathbf{0}, var(\mathbf{x_{(1)}}\epsilon_1))$$
:::

## Asymptotic Distribution (Contd.)

::: fragment
Using multivariate CLT, $$\sqrt{n}(\frac{1}{n}\sum_{i=1}^n\mathbf{x_{(i)}}\epsilon_i) \xrightarrow{d} N(\mathbf{0}, var(\mathbf{x_{(1)}}\epsilon_1))$$
:::

::: fragment
We have already seen that $$n(X_n'X_n)^{-1}\xrightarrow{as} \mathbb{\Sigma}^{-1}$$
:::

::: fragment
Then by Slutsky's Theorem $$\sqrt {n}(\mathbf{\hat{\beta}_n} - \mathbf{\beta}) \xrightarrow{d} N(0, \mathbb{\Sigma}^{-1}var(\mathbf{x_{(1)}}\epsilon_1)\mathbb{\Sigma}^{-1})$$
:::

## Asymptotic Distribution (Contd.)

::: fragment
$var(\mathbf{x_{(1)}}\epsilon_1)$
:::

::: fragment
$= var(\mathbb{E}(\mathbf{x_{(1)}}\epsilon_1|\mathbf{x_{(1)}})) + \mathbb{E}(var(\mathbf{x_{(1)}}\epsilon_1|\mathbf{x_{(1)}}))$
:::

::: fragment
$= var(\mathbf{x_{(1)}}\mathbb{E}(\epsilon_1|\mathbf{x_{(1)}})) + \mathbb{E}(\mathbf{x_{(1)}}\mathbf{x'_{(1)}}var(\epsilon_1|\mathbf{x_{(1)}}))$
:::

::: fragment
**Assumption 5:** $var(\epsilon_1|\mathbf{x_{(1)}}) = \sigma^2 < \infty$
:::

::: fragment
Under assumption 5, $$var(\mathbf{x_{(1)}}\epsilon_1) = \sigma^2\Sigma$$
:::

::: fragment
Under Assumptions 1, 2, 3, 4, 5 we get $$\sqrt {n}(\mathbf{\hat{\beta}_n} - \mathbf{\beta}) \xrightarrow{d} N(0, \sigma^2\mathbb{\Sigma}^{-1})$$
:::

## References :

-   STAT 824 Lec 11 supplement (Some results based on the Lindeberg central limit theorem) - Karl B. Gregory

# Thank You!
