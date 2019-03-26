## HashSet
判断两个key是否相等需要equals和hashCode两个函数返回均相等。
使用hashCode作为元素定位因子，同时HashSet因为是Hash，所以是无序的。LinkedHashSet比HashSet慢点，这是因为维护额外的列表带来的损耗。

## TreeSet
这个是保序的，要求key的类型必须一致，并且实现了Comparator接口。而且顺序是用红黑树来维护，所以性能不如HashSet。
默认是升序，如果需要降序，那么在初始化TreeSet时传入自定义的Lambda 比较函数即可。如下所示
```java
TreeSet sets = new TreeSet(((o1, o2) ->
        {
            int m1 = (int)o1;
            int m2 = (int)o2;
            return m1 > m2 ? -1 : m1  < m2 ? 1:0;
        }));
```