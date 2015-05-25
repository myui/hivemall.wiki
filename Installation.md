Prerequisites
============

* Hive v0.11 or later
* [hivemall-with-dependencies.jar](https://github.com/myui/hivemall/raw/master/target/hivemall-with-dependencies.jar)
* [define-all.hive](https://github.com/myui/hivemall/tree/master/scripts/ddl/define-all.hive)

Installation
============

Add the following two lines to your `$HOME/.hiverc` file.

```
add jar /home/myui/tmp/hivemall-with-dependencies.jar;
source /home/myui/tmp/define-all.hive;
```

This automatically loads all Hivemall functions every time you start a Hive session. Alternatively, you can run the following command each time.

```sql
$ hive
add jar /tmp/hivemall-with-dependencies.jar; -- hivemall v0.3 or later
source /tmp/define-all.hive;
```