// time 形式は該当ファイルの date 形式に合わせて発行したもの

```
select count(1) from ${TB_NAME} where TD_TIME_RANGE(time, '2018-06-12 JST');
```
