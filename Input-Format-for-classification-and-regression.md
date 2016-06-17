This page explains the input format of training data in Hivemall. 
Here, we use [EBNF](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form)-like notation for describing the format.

# Input Format for Classification 

The classifiers of Hivemall takes 2 (or 3) arguments: *features*, *label*, and *options* (a.k.a. [hyperparameters](http://en.wikipedia.org/wiki/Hyperparameter)). The first two arguments of training functions (e.g., [logress](https://github.com/myui/hivemall/wiki/a9a-binary-classification-(logistic-regression)) and [train_scw](https://github.com/myui/hivemall/wiki/news20-binary-classification-%232-(CW,-AROW,-SCW))) represents training examples. 

In Statistics, *features* and *label* are called [Explanatory variable and Response Variable](http://www.oswego.edu/~srp/stats/variable_types.htm), respectively.

# Features format (for classification and regression)

The format of *features* is common between (binary and multi-class) classification and regression.
Hivemall accepts ARRAY&lt;INT|BIGINT|TEXT> for the type of *features* column.

Hivemall uses a *sparse* data format (cf. [Compressed Row Storage](http://netlib.org/linalg/html_templates/node91.html)) which is similar to [LIBSVM](http://stackoverflow.com/questions/12112558/read-write-data-in-libsvm-format) and [Vowpal Wabbit](https://github.com/JohnLangford/vowpal_wabbit/wiki/Input-format).

The format of each feature in an array is as follows:
```
feature ::= <index>:<weight> or <index>
```

Each element of *index* or *weight* then accepts the following format:
```
index ::= <INT | BIGINT | TEXT>
weight ::= <FLOAT>
```

The *index* are usually a number (INT or BIGINT) starting from 1. 
Here is an instance of a features.
```
10:3.4  123:0.5  34567:0.231
```

*Note:* As mentioned later, *index* "0" is reserved for a [Bias/Dummy variable](https://github.com/myui/hivemall/wiki/Using-explicit-addBias()-for-a-better-prediction).

In addition to numbers, you can use a TEXT value for an index. For example, you can use array("height:1.5", "length:2.0") for the features.
```
"height:1.5" "length:2.0"
```

## Quantitative and Categorical variables

A [quantitative variable](http://www.oswego.edu/~srp/stats/variable_types.htm) must have an *index* entry.

Hivemall (v0.3.1 or later) provides *add_feature_index* function which is useful for adding indexes to quantitative variables. 

```sql
select add_feature_index(array(3,4.0,5)) from dual;
```
> ["1:3.0","2:4.0","3:5.0"]

You can omit specifying *weight* for each feature e.g. for [Categorical variables](http://www.oswego.edu/~srp/stats/variable_types.htm) as follows:
```
feature ::= <index>
```
Note 1.0 is used for the weight when omitting *weight*. 

## Bias/Dummy Variable in features

Note that "0" is reserved for a Bias variable (called dummy variable in Statistics). 

The [addBias](https://github.com/myui/hivemall/wiki/Using-explicit-addBias()-for-a-better-prediction) function is Hivemall appends "0:1.0" as an element of array in *features*.

## Feature hashing

Hivemall supports [feature hashing/hashing trick](http://en.wikipedia.org/wiki/Feature_hashing) through [mhash function](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset#converting-feature-representation-by-feature-hashing).

The mhash function takes a feature (i.e., *index*) of TEXT format and generates a hash number of a range from 1 to 2^24 (=16777216) by the default setting.

Feature hashing is useful where the dimension of feature vector (i.e., the number of elements in *features*) is so large. Consider applying [mhash function]((https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset#converting-feature-representation-by-feature-hashing)) when a prediction model does not fit in memory and OutOfMemory exception happens.

In general, you don't need to use mhash when the dimension of feature vector is less than 16777216.
If feature *index* is very long TEXT (e.g., "xxxxxxx-yyyyyy-weight:55.3") and uses huge memory spaces, consider using mhash as follows:
```sql
-- feature is v0.3.2 or before
concat(mhash(extract_feature("xxxxxxx-yyyyyy-weight:55.3")), ":", extract_weight("xxxxxxx-yyyyyy-weight:55.3"))

-- feature is v0.3.2-1 or later
feature(mhash(extract_feature("xxxxxxx-yyyyyy-weight:55.3")), extract_weight("xxxxxxx-yyyyyy-weight:55.3"))
```
> 43352:55.3

## Feature Normalization

Feature (weight) normalization is important in machine learning. Please refer [https://github.com/myui/hivemall/wiki/Feature-scaling](https://github.com/myui/hivemall/wiki/Feature-scaling) for detail.

***

# Label format in Binary Classification

The *label* must be an *INT* typed column and the values are positive (+1) or negative (-1) as follows:
```
<label> ::= 1 | -1
```

Alternatively, you can use the following format that represents 1 for a positive example and 0 for a negative example: 
```
<label> ::= 0 | 1
```

# Label format in Multi-class Classification

You can used any PRIMITIVE type in the multi-class *label*.  

```
<label> ::= <primitive type>
```

Typically, the type of label column will be INT, BIGINT, or TEXT.

***

# Input format in Regression

In regression, response/predictor variable (we denote it as *target*) is a real number.

Before Hivemall v0.3, we accepts only FLOAT type for *target*.
```
<target> ::= <FLOAT> 
```

You need to explicitly cast a double value of *target* to float as follows:
```sql
CAST(target as FLOAT) 
```

On the other hand, Hivemall v0.3 or later accepts double compatible numbers in *target*.
```
<target> ::= <FLOAT | DOUBLE | INT | TINYINT | SMALLINT| BIGINT > 
```

## Target in Logistic Regression

Logistic regression is actually a binary classification scheme while it can produce probabilities of positive of a training example. 

A *target* value of a training input must be in range 0.0 to 1.0, specifically 0.0 or 1.0.

***

# Helper functions

```sql
-- hivemall v0.3.2 and before
select concat("weight",":",55.0);

-- hivemall v0.3.2-1 and later
select feature("weight", 55.0);
```
> weight:55.0

```sql
select extract_feature("weight:55.0"), extract_weight("weight:55.0");
```
> weight | 55.0

```sql
-- hivemall v0.4.0 and later
select feature_index(array("10:0.2","7:0.3","9"));
```
> [10,7,9]

```sql
select 
  convert_label(-1), convert_label(1), convert_label(0.0f), convert_label(1.0f)
from 
  dual;
```
> 0.0f | 1.0f | -1 | 1

## Feature Vectorizer

`array<string> vectorize_feature(array<string> featureNames, ...)` is useful to generate a feature vector for each row, from a table.

```sql
select vectorize_features(array("a","b"),"0.2","0.3") from dual;
>["a:0.2","b:0.3"]

-- avoid zero weight
select vectorize_features(array("a","b"),"0.2",0) from dual;
> ["a:0.2"]

-- true boolean value is treated as 1.0 (a categorical value w/ its column name)
select vectorize_features(array("a","b","bool"),0.2,0.3,true) from dual;
> ["a:0.2","b:0.3","bool:1.0"]

-- an example to generate feature vectors from table
select * from dual;
> 1                                         
select vectorize_features(array("a"),*) from dual;
> ["a:1.0"]

-- has categorical feature
select vectorize_features(array("a","b","wheather"),"0.2","0.3","sunny") from dual;
> ["a:0.2","b:0.3","whether#sunny"]
```

```sql
select
  id,
  vectorize_features(
    array("age","job","marital","education","default","balance","housing","loan","contact","day","month","duration","campaign","pdays","previous","poutcome"), 
    age,job,marital,education,default,balance,housing,loan,contact,day,month,duration,campaign,pdays,previous,poutcome
  ) as features,
  y
from
  train
limit 2;

> 1       ["age:39.0","job#blue-collar","marital#married","education#secondary","default#no","balance:1756.0","housing#yes","loan#no","contact#cellular","day:3.0","month#apr","duration:939.0","campaign:1.0","pdays:-1.0","poutcome#unknown"]   1
> 2       ["age:51.0","job#entrepreneur","marital#married","education#primary","default#no","balance:1443.0","housing#no","loan#no","contact#cellular","day:18.0","month#feb","duration:172.0","campaign:10.0","pdays:-1.0","poutcome#unknown"]   1
```

## Quantitative Features

`array<string> quantitative_features(array<string> featureNames, ...)` is a helper function to create sparse quantitative features from a table.

```sql
select quantitative_features(array("apple","value"),1,120.3);
```
> ["apple:1.0","value:120.3"]

## Categorical Features

`array<string> categorical_features(array<string> featureNames, ...)` is a helper function to create sparse categorical features from a table.

```sql
select categorical_features(
  array("is_cat","is_dog","is_lion","is_pengin","species"),
  1, 0, 1.0, true, "dog"
);
```
> ["is_cat#1","is_dog#0","is_lion#1.0","is_pengin#true","species#dog"]

## Preparing training data table 

You can create a training data table as follows:

```sql
select 
  rowid() as rowid,
  concat_array(
    array("bias:1.0"),
    categorical_features( 
      array("id", "name"),
      id, name
    ),
    quantitative_features(
      array("height", "weight"),
      height, weight
    )
  ) as features, 
  click_or_not as label
from
  table;
```