Welcome to Hivemall, the scalable machine learning library for Hive.

![logo](https://raw.github.com/myui/hivemall/master/resources/hivemall-logo_s.png "Hivemall's cute(!?) logo")

# Getting Started

* [Installation](https://github.com/myui/hivemall/wiki/Installation)
* [Installing Hivemall UDFs as permanent functions](https://github.com/myui/hivemall/wiki/Create-Hivemall-UDFs-as-permanent-functions)
* [Input formats for training](https://github.com/myui/hivemall/wiki/Input-Format-for-classification-and-regression) (_Please read this!_)

# Tips for Effective Hivemall

* [Using explicit addBias() for better prediction](https://github.com/myui/hivemall/wiki/Using-explicit-addBias()-for-a-better-prediction)
* [Use rand_amplify() to better prediction results](https://github.com/myui/hivemall/wiki/Tips-%231-use-rand_amplify()-instead-of-iterations)
* [Building a Real-time Prediction by Integrating with RDBMS](https://github.com/myui/hivemall/wiki/Real-time-prediction-on-MySQL-and-batch-model-construction-on-Hivemall)
* [List of Supported Algorithms for each Hivemall Version](https://github.com/myui/hivemall/wiki/List-of-Supported-Algorithms)

## Advanced topics

* [List of generic Hivemall functions](https://github.com/myui/hivemall/wiki/List-of-Hivemall's-generic-functions)
* [Ensemble learning for stable prediction](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%233-Ensemble-learning)
* [Iterative training using distributed cache (#1 Logistic Regression on a9a dataset)](https://github.com/myui/hivemall/wiki/Iterative-training-using-distributed-cache)
([#2 Classification using Confidence Weight on news20 binary/multiclass dataset](https://github.com/myui/hivemall/wiki/Iteration-training-of-new20-binary-multiclass-classification-with-CW-multiclass-CW))
* [Mixing models for a better prediction convergence (MIX server)](https://github.com/myui/hivemall/wiki/How-to-use-Model-Mixing) \[experimental\]
* [Run Hivemall on Amazon Elastic MapReduce](https://github.com/myui/hivemall/wiki/news20-binary-classification-on-Amazon-Elastic-MapReduce)
* [Hivemall on Pig](https://github.com/daijyc/hivemall/wiki/PigHome) \[experimental\]
* [Hivemall on Spark](https://github.com/maropu/hivemall-spark) \[experimental\]

## General Hive/Hadoop tips

* [Adding rowid for each row](https://github.com/myui/hivemall/wiki/Adding-rowid-for-each-row)
* [Hadoop tuning for Hivemall](https://github.com/myui/hivemall/wiki/Hadoop-tuning-for-Hivemall)
* [Compressing a large training table](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset#compressing-large-training-tables)
* [Efficient Top-K query processing on Hive using Hivemall](https://github.com/myui/hivemall/wiki/Efficient-Top-k-computation-on-Apache-Hive-using-Hivemall-UDTF)

# Troubleshooting
* [OutOfMemoryError in training](https://github.com/myui/hivemall/wiki/OutOfMemoryError-in-training)
* [SemanticException Generate Map Join Task Error: Cannot serialize object](https://github.com/myui/hivemall/wiki/SemanticException-Generate-Map-Join-Task-Error:-Cannot-serialize-object)
* [Asterisk argument for UDTF does not work](https://github.com/myui/hivemall/wiki/Asterisk-argument-for-UDTF-does-not-work)
* [The number of mappers is less than input splits in Hadoop 2.x](https://github.com/myui/hivemall/wiki/The-number-of-mappers-is-less-than-splits-in-Hadoop-2.x)
* [Map-side Join causes ClassCastException (LazyBinaryArray cannot be cast to \[Ljava.lang.Object) on Tez](https://github.com/myui/hivemall/wiki/Map-side-Join-causes-ClassCastException-on-Tez:-LazyBinaryArray-cannot-be-cast-to-%5BLjava.lang.Object;)

***

# Feature Engineering

* [Feature Scaling/Feature Normalization](https://github.com/myui/hivemall/wiki/Feature-scaling)
* [Feature Hashing](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset#converting-feature-representation-by-feature-hashing)
* [TF-IDF calculation](https://github.com/myui/hivemall/wiki/TFIDF-calculation)

## Feature Transformation

* [Vectorize Features](https://github.com/myui/hivemall/wiki/Input-Format-for-classification-and-regression#feature-vectorizer)
* [Quantify non-number features](https://github.com/myui/hivemall/wiki/Quantify-values-of-non-number-columns)
* [Polynomial Feature for Non-Linear Regression/Classification (a.k.a. Feature Pairing)](https://github.com/myui/hivemall/wiki/Polynomial-Features)
* [Binarize Labels for Positive/Negative instances](https://github.com/myui/hivemall/wiki/Binarize-labels-for-Positive-Negative-instances)

# Evaluation

1. [Statistical evaluation of a prediction model](https://github.com/myui/hivemall/wiki/Statistical-evaluation-of-a-prediction-model)

# Dataset generation

1. [classification/logistic regression](https://github.com/myui/hivemall/wiki/Logistic-regression-dataset-generation)

# Binary Classification

## a9a binary classification
* [Data preparation](https://github.com/myui/hivemall/wiki/a9a-binary-dataset)

1. [Logistic Regression](https://github.com/myui/hivemall/wiki/a9a-binary-classification-(logistic-regression))
2. [Logistic Regression w/ Mini-batch Gradient Descent](https://github.com/myui/hivemall/wiki/a9a-binary-classification-(Mini-Batch-Gradient-Descent))
3. [Iterative training using distributed cache](https://github.com/myui/hivemall/wiki/Iterative-training-using-distributed-cache)

## news20 binary classification
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-binary-dataset)

1. [Perceptron, Passive Aggressive](https://github.com/myui/hivemall/wiki/news20-binary-classification-%231-(Perceptron-PA))
2. [CW, AROW, SCW](https://github.com/myui/hivemall/wiki/news20-binary-classification-%232-(CW,-AROW,-SCW))
3. [AdaGradRDA, AdaGrad, AdaDelta](https://github.com/myui/hivemall/wiki/news20-binary-classification-AdaGradRDA-AdaGrad-AdaDelta)

## KDD2010a/b binary classification
* [Data preparation for KDD10a](https://github.com/myui/hivemall/wiki/KDD2010a-binary-classification-dataset)

1. [PA/CW/AROW/SCW](https://github.com/myui/hivemall/wiki/KDD2010a-classification)

* [Data preparation for KDD10b](https://github.com/myui/hivemall/wiki/KDD2010b-binary-classification-dataset)

1. [AROW](https://github.com/myui/hivemall/wiki/KDD2010b-arow-classification)

## Webspam binary classification
* [Data pareparation](https://github.com/myui/hivemall/wiki/webspam-dataset)

1. [PA1,AROW,SCW](https://github.com/myui/hivemall/wiki/webspam-binary-classification)

### Titanic survivor binary classification

1. [RandomForest](https://github.com/myui/hivemall/wiki/Kaggle-Titanic-binary-classification-using-Random-Forest)

# Multiclass Classification

## news20 multiclass classification
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset)
* [Data preparation for one vs the rest classifiers](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset-(preparation-for-one-vs-the-rest-classifiers))

1. [PA](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%231-(PA))
2. [CW, AROW, SCW](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%232-(CW,-AROW,-SCW))
3. [Ensemble learning](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%233-Ensemble-learning)
4. [one vs the rest classifier](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%234-one-vs-the-rest-classifier)

## Iris dataset multiclass classification
* [Dataset preparation](https://github.com/myui/hivemall/wiki/Iris-dataset-multi-class-classification#dataset-prepration)

1. [SCW](https://github.com/myui/hivemall/wiki/Iris-dataset-multi-class-classification)
2. [RandomForest](https://github.com/myui/hivemall/wiki/Iris-multi-class-classification-using-RandomForest)

# Regression

## E2006 tfidf regression 
* [Data preparation](https://github.com/myui/hivemall/wiki/E2006-tfidf-regression-dataset)

1. [Passive Aggressive, AROW](https://github.com/myui/hivemall/wiki/E2006-tfidf-regression-evaluation-(PA,-AROW))

## KDDCup 2012 track 2 CTR prediction
* [Data preparation](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset)

1. [Logistic Regression, Passive Aggressive](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-(regression))
2. [Logistic Regression with Amplifier](https://github.com/myui/hivemall/wiki/Tips-%231-use-rand_amplify()-instead-of-iterations)
3. [AdaGrad, AdaDelta](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-AdaGrad-AdaDelta)

# Recommendation

## News20 multiclass related article recommendation
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset)

1. [LSH/Minhash](https://github.com/myui/hivemall/wiki/Recommendation-using-Min-wise-LSH-(minhash))

## MovieLens movie recommendation
* [Data preparation](https://github.com/myui/hivemall/wiki/MovieLens-Dataset)

1. [Matrix Factorization](https://github.com/myui/hivemall/wiki/MovieLens-Matrix-Factorization)
2. [10-fold Cross Validation (Matrix Factorization)](https://github.com/myui/hivemall/wiki/MovieLens-10-folds-Cross-Validation)
3. [Factorization Machine](https://github.com/myui/hivemall/wiki/Movielens-Rating-Prediction-using-Factorization-Machine)

# Nearest Neighbor

## News20 multiclass similar article search
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset)

1. [LSH/Minhash and Brute-Force Search](https://github.com/myui/hivemall/wiki/news20-Nearest-Neighbor-(kNN)-Search)
2. [kNN search using b-Bits Minhash](https://github.com/myui/hivemall/wiki/news20-k-NN-search-using-b-Bits-minhash)

# Anomaly Detection

1. [Outlier Detection using Local Outlier Factor (LOF)](https://github.com/myui/hivemall/wiki/Outlier-Detection-using-Local-Outlier-Factor)

# Natural Language Processing

1. [English/Japanese Text Tokenizer](https://github.com/myui/hivemall/wiki/Tokenizer)