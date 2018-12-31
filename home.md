


#### 1 hashMap的在并发环境下引发的死循环

```
我们先来理解出现死循环的情景
* 基于jdk7的代码来分析
* jdk8后面改成红黑树的形式--需要进一步了解
* 上源码：jdk7
* 扩容部分的源码：
```

##### 先去深入 扩容机制：

​    当向容器添加元素的时候，会判断当前容器的元素个数，如果大于等于阈值—即当前数组的长度乘以加载 因子      的值的时候，就要自动扩容。

##### 具体扩容的步骤：

​     就是把以前的节点循环操作，把新的node插入到新的table中，作为链表的操作来说。数据的插入效率是最高的

```java
void resize(int newCapacity) {
         Entry[] oldTable = table;
         int oldCapacity = oldTable.length;
         ...

         Entry[] newTable = new Entry[newCapacity];  //初始化一个新的Entry数组
         ...
         transfer(newTable, rehash);  //！！将数据转移到新的Entry数组里
         table = newTable;   //HashMap的table属性引用新的Entry数组
         threshold = (int)Math.min(newCapacity * loadFactor, MAXIMUM_CAPACITY + 1); //修改阈值
         }
       即会将 table = newTable; 就是新扩容的数组赋值给 申明的hashMap 对象中的 table实现扩容的操作

******************************************************************************************
  void transfer(Entry[] newTable) {
                 Entry[] src = table;
                 int newCapacity = newTable.length;
                 for (int j = 0; j < src.length; j++) {
                    Entry<K,V> e = src[j];
                       if (e != null) {
                         src[j] = null;
                            do {
                                 Entry<K,V> next = e.next;    ------》【1】
                                 int i = indexFor(e.hash, newCapacity);  ------》【2】
                                 e.next = newTable[i];   ------》【3】
                                 newTable[i] = e;   ------》【4】
                                 e = next;   ------》【5】
                             } while (e != null);
                        }
                 }
         }

         步骤：
         1：先确定e 和 next node的指向
         2：确定好  e 通过hash&（n-1）算出具体的 i 即table[i]
         3：然后把这个table[i] 放在 e.next 即e的后继节点。即e的后继节点指向table[i],这个table[i]存 的就是表头地址
         4：然后在把table[i]指向e，即把e 完成了插入。

```

##### 并发情况下出现的问题：

在并发的情况下 通过 new Entry[newCapacity] **每个线程会创建一个新的数组** *****这个很重要我前面一直漏了*****
线程一： 执行完了第【1】步 被挂起
线程二：全部执行完



![img](http://static.oschina.net/uploads/space/2016/0511/150544_UYcT_2243330.jpg)

然后线程一 的  e 和 next就会在 线程二扩容完成后的数据结构上操作，然后继续循环 e.next(即e的后继节点)指向线程一的table[i]即为null（因为每一个线程 执行 Entry[] newTable = new Entry[newCapacity] 都会创建一个数组）。后面就自己画图理解。

到最后执行完结束之后的。key=7的node的后继节点指向key=3的node，然后key=3的node的后继节点也指向key=7的node。行成这样的：

![image-20181231143225498](/Users/yuxiaoqi/Library/Application Support/typora-user-images/image-20181231143225498.png)