redis和mc的区别：
redis 关注列表：uid---longset （用于判断关注关系）
mc 全量关注列表：uid -- uids byte
mc 关注列表去除屏蔽（给feed）：uid --- 全量关注-filtered
粉丝列表

为何有的放redis，有的放mc？
----redis 对于判断关注关系的性能非常好。
qps在6w左右
mc对key-value结构的性能更好，qps能达到10w+

redis有两种：存储型和缓存型。存储型不会丢，缓存型会定期清除。
mc： 只有一种key-value结构，拿到value byte数组后得程序进行处理。 而redis中value可以是一种复杂的数据结构，并且redis已经提供一些方法操作该value结构，例如value是longset结构，可以用于判断一个uid在不在这个longset里面，用于关系判断

关注库和粉丝库：
关注库是mysql，粉丝库是hbase
粉丝库的数据量比