# Min-Max Normalization
http://en.wikipedia.org/wiki/Feature_scaling#Rescaling
```sql
select min(target), max(target)
from (
select target from e2006tfidf_train 
-- union all
-- select target from e2006tfidf_test 
) t;
```

> -7.899578       -0.51940954

```sql
set hivevar:min_target=-7.899578;
set hivevar:max_target=-0.51940954;

create or replace view e2006tfidf_train_scaled 
as
select 
  rowid,
  rescale(target, ${min_target}, ${max_target}) as target, 
  features
from 
  e2006tfidf_train;
```

# Feature scaling by zscore
http://en.wikipedia.org/wiki/Standard_score

```sql
select avg(target), stddev_pop(target)
from (
select target from e2006tfidf_train 
-- union all
-- select target from e2006tfidf_test 
) t;
```
> -3.566241460963296      0.6278076335455348

```sql
set hivevar:mean_target=-3.566241460963296;
set hivevar:stddev_target=0.6278076335455348;

create or replace view e2006tfidf_train_scaled 
as
select 
  rowid,
  zscore(target, ${mean_target}, ${stddev_target}) as target, 
  features
from 
  e2006tfidf_train;
```

# Apply Normalization to more complex feature vector

Apply normalization to the following data.

```sql
select rowid, features from train limit 3;
```

```
1       ["weight:69.613","specific_heat:129.07","reflectance:52.111"]
2       ["weight:70.67","specific_heat:128.161","reflectance:52.446"]
3       ["weight:72.303","specific_heat:128.45","reflectance:52.853"]
```

First, we need to calculate min/max or mean/stddev for min-max or zscore normalization, respectively.

```sql
WITH t1 as (
select 
  extract_weight(feature) as weight
from 
  train 
  LATERAL VIEW explode(features) exploded AS feature
)
select
  min(weight) as min, max(weight) as max,
  avg(weight) as mean, stddev_pop(weight) as stddev
from
  t1;
```

> 49.588  135.88  87.95426648457845       32.78308383508533

Then, apply normalization using the above values as follows:

```sql
set hivevar:min_v=49.588;
set hivevar:max_v=135.88;
set hivevar:mean_v=87.95426648457845;
set hivevar:stddev_v=32.78308383508533;

WITH t1 as (
select 
  rowid, 
  extract_feature(feature) as feature, 
  rescale(extract_weight(feature), ${min_v}, ${max_v}) as minmax, 
  zscore(extract_weight(feature), ${min_v}, ${max_v}) as zscore
from 
  train 
  LATERAL VIEW explode(features) exploded AS feature
),
t2 as (
select
  rowid, 
  concat(feature, ":", minmax) as feature
from
  t1
)
select 
  rowid, 
  collect_list(feature) as features
from
  t2
group by
  rowid
```