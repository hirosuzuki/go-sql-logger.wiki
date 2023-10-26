# MySQL バイナリログ無効化

my.cnf

```
[mysqld]
disable-log-bin
```

確認方法

```
SHOW GLOBAL VARIABLES LIKE 'log_bin';
```
