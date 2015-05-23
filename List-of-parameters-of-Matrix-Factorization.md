This article explains list of parameters of [Matrix Factorization](
https://github.com/myui/hivemall/blob/master/src/main/java/hivemall/mf/OnlineMatrixFactorizationUDTF.java) in Hivemall.

For the usage of Matrix Factorization, we provide [an example to run Matrix Factorization on Movielens Dataset](https://github.com/myui/hivemall/wiki/MovieLens-Matrix-Factorization).

## List of parameters of Matrix Factorization

First of all, **"factor"**, **"mu"**, and **"iterations"** are most important parameters you SHOULD specify in the train\_mf\_sgd.
 
It MIGHT be better to specify the **"eta"** option to use a small fixed learning rate where training examples are large enough.

**1. "-factor 10"**

The number of latent factor [default: 10]
 
**2. "-lambda 0.03"**

The regularization factor [default: 0.03]

Regularization will help avoiding overfitting to training data.
Usually, the default value works well.
 
**3. "-mu 0.0"**

The mean rating [default: 0.0]

Compute avg(rating) on a training dataset and specify it in "-mu".
No need to be an exact value.
 
**4. "-update_mu"**　(no parameter)

Whether to update/learn the mean rating or not. It means "mu" is being learned from training data.

It's okey to use a rough "mu" value and thus not need to provide this option when you specify the "mu" option. Note then that returning values of train_mf_sgd changes when specifying "-update_mu" options as follows:

```
train_mf_sgd(userid, movieid, rating, "-update_mu") as (idx, u_rank, m_rank, u_bias, m_bias, mu)
```

**5. "-rankinit random"**

Initialization strategy of rank matrix [gaussian, random (default)]

With guassian option, matrix are initialized based on a standard distribution.
Usually, random initialization works well but try if possible.
 
**6. "-max\_init\_value 1.0"**

The maximum initial value in the rank matrix [default: 1.0]

This option is only used for "random" initialization.
Usually, no need to change the default value.
 
**7. "-min\_init\_stddev 0.1"**

The minimum standard deviation of initial rank matrix [default: 0.1]

This option is used for "guassian" initialization, specifying the standard deviation of rank matrix.
 
**8. "-iterations 1"**

The number of iterations [default: 1]

I recommend to specify 50 for most cases but it depends on your dataset.

Training will finish without doing a specified number of iterations when algorithm converges.
 
**9. "-disable_cv"** (no parameter）

Whether to disable convergence check [default: enabled]

Normally, no need to use this option.
 
**10. "-convergence_rate 0.005"**

Threshold to determine convergence [default: 0.005]

By the default, training will stop when changes in the empirical error between iterations are less than or equals to 0.5%.

Normally, no need to use this option.
 
**11. "-eta 0.005"**

The fixed learning rate [default: 0.001]

This option may be useful where training data is large enough. Use a small eta then.

Without specifying this option, learning rates starts from 0.2 and decreases over time as training progresses.
