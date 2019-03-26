# Set List Queue
## HashSet
判断两个ele是否相等需要equals和hashCode两个函数返回均相等。
使用hashCode作为元素定位因子，同时HashSet因为是Hash，所以是无序的。LinkedHashSet比HashSet慢点，这是因为维护额外的列表带来的损耗。

## TreeSet
这个是保序的，要求ele的类型必须一致，并且实现了Comparator接口。而且顺序是用红黑树来维护，所以性能不如HashSet。
默认是升序，如果需要降序，那么在初始化TreeSet时传入自定义的Lambda 比较函数即可。如下所示
```java
TreeSet sets = new TreeSet(((o1, o2) ->
        {
            int m1 = (int)o1;
            int m2 = (int)o2;
            return m1 > m2 ? -1 : m1  < m2 ? 1:0;
        }));
```

## Vector
是古老的一种数据结构, 是List接口的实现之一。
可以动态的扩充容量，如果没有指定容量，则默认是10。另外也支持把容量扩充到x，把容量缩小到当前真实占用空间。
有个Stack的子类，来模拟栈。
线程安全的，所以性能不及ArrayList。

## ArrayList
也是List的接口实现之一，大体功能与Vector类似。
线程不安全。

## PriorityQueue
如其名，这是一个比较标准的队列，按照优先级的大小来存储的，不是按照入队顺序。
也是支持自然排序和定制排序，与TreeSet要求类似。

## ArrayDeque
基于数组实现的双端队列，可以用作栈。性能优于Stack

## LinkedList
内部以链表来实现的，所以随机访问性能低。但是插入删除操作性能高。

# Map
与Set类似，但是多了个value。
## HashMap
线程不安全。
不可以使用null做key、value

## HashTable
古老的实现类。
线程安全。
可以使用null做key、value

## LinkedHashMap 
使用双向链表来维护key的次序。迭代顺序与key的插入顺序一致。

## TreeMap
红黑树来实现，保证有序。

**Java内部是先实现Map，然后封装null kv的操作来实现Set**
