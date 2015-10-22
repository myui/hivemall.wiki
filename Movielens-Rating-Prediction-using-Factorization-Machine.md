_Caution: Factorization Machine is supported from Hivemall v0.4 or later._

# Data preparation

First of all, please create `ratings` table described in the following page: 
https://github.com/myui/hivemall/wiki/MovieLens-Dataset

```sql
use movielens;

SET hivevar:seed=31;

DROP TABLE ratings_fm;
CREATE TABLE ratings_fm
as
select
	rowid() as rowid,
	categorical_features(array("userid","movieid"), userid, movieid) 
	  as features,
	rating,
	rand(${seed}) as rnd
from
	ratings
CLUSTER BY rand(43); -- shuffle training input

select * from ratings_fm limit 2;
```

| rowid | features | rating | rnd |
|:-----:|:--------:|:------:|:---:|
| 1-383970 | ["userid#2244","movieid#1272"] | 5 | 0.33947035987020546 |
| 1-557913 | ["userid#3425","movieid#2791"] | 4 | 0.12344886396954391 |

```sql
-- use 80% for training
DROP TABLE training_fm;
CREATE TABLE training_fm
as
select * from ratings_fm
order by rnd DESC
limit 800000;

-- use 20% for testing
DROP TABLE testing_fm;
CREATE TABLE testing_fm
as
select * from ratings_fm
order by rnd ASC
limit 200209;

-- testing table for prediction
CREATE OR REPLACE VIEW testing_fm_exploded
as 
select 
  rowid,
  extract_feature(fv) as feature,
  extract_weight(fv) as Xi,
  rating
from
  testing_fm t1 LATERAL VIEW explode(addBias(features)) t2 as fv;
```
_Caution: Don't forget to call `addBias` in the above query._

# Training

## Hyperparamters for Training
```sql
-- number of factors
set hivevar:factor=10;
-- maximum number of training iterations
set hivevar:iters=50;
```

## Build a prediction mdoel by Factorization Machine

```sql
drop table fm_model;
create table fm_model
as
select
  feature,
  avg(Wi) as Wi,
  array_avg(Vif) as Vif
from (
  select 
    train_fm(features, rating, "-factor ${factor} -iters ${iters} -eta 0.01") 
    	as (feature, Wi, Vif)
  from 
    training_fm
) t
group by feature;
```

_Note: setting eta option is optional. However, setting `-eta 0.01` usually works well._

# Prediction

```sql
-- workaround for a bug 
-- https://github.com/myui/hivemall/wiki/Map-side-Join-causes-ClassCastException-on-Tez:-LazyBinaryArray-cannot-be-cast-to-%5BLjava.lang.Object;
set hive.mapjoin.optimized.hashtable=false;

drop table fm_predict;
create table fm_predict
as
select
  t1.rowid,
  fm_predict(p1.Wi, p1.Vif, t1.Xi) as predicted
from 
  testing_fm_exploded t1
  LEFT OUTER JOIN fm_model p1 ON (t1.feature = p1.feature)
group by
  t1.rowid;
```

# Evaluation

```sql
select
  mae(p.predicted, rating) as mae,
  rmse(p.predicted, rating) as rmse
from
  testing_fm as t
  JOIN fm_predict as p on (t.rowid = p.rowid);
```

> 0.6736798239047873 (mae)     0.858938110314545 (rmse)