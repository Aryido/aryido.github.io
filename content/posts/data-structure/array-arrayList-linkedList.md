---
title: "Java 和 Python : List & Array & ArrayList & LinkedList"

author: Aryido

date: 2022-09-17T12:49:55+08:00

thumbnailImage: "/images/java/java-bean-logo3.jpg"

categories:
  - data-structure
  

tags:
  - array
  - linked-list
  - java
  - python

comment: false

reward: false
---

<!--BODY-->

> **列陣**這個資料結構，Java 和 Python 的設計思路不太一樣。Java 把概念分得很細：基本功能的 Array ; 有定義 interface 的 List 介面（add、get、remove、size...）其 Implement 有 ArrayList、LinkedList 這兩種 ; Python 則是一個 list 就涵蓋大部分需求，且沒有內建的 LinkedList，若需要兩端快速增刪時通常用 `collections.deque`。整理基本特徵簡單如下 :
>
> - Java Array 每次創建都需要設定固定大小再更改，可直接存 primitive（int、double 等），記憶體連續，效率最高。
是語言內建型別，不屬於 Collection 體系。
> - Java ArrayList ，是一個有浮動大小的 Array，且適用於需要快速訪問集合中的元素的場景。
> - Java LinkedList 適用於頻繁插入和刪除元素的場景。
> - Python list 相當於 Java ArrayList
> - Python 用 deque 表示雙端 linkedList

<!--more-->

---

# Java

### Array 是在一組 memory 中連續的 data :

- 能用 index 直接搜尋 >> `O(1)` access
- **加入 data 時要注意擴容問題**
- 刪除 data 會需要後面所有 data 的 index
- 是語言內建的資料結構

```java
int[] arr = new int[5];          // 長度固定為 5，預設值每格子的值都是 0
int[] arr2 = {1, 2, 3};          // 注意是用中括號
arr[0] = 10;
int len = arr.length;            // 注意：是屬性，不是方法
```

### LinkedList 每個節點存「值 + 前後指標」，記憶體不連續，額外負擔大 ：

- 不能用 index 直接搜尋，只能遍歷 >> `O(n)` access
- 刪除 data 要先遍歷找到目標 >> `O(n)` access

```java
LinkedList<Integer> ll = new LinkedList<>();
ll.addFirst(1);
ll.addLast(2);
ll.removeFirst();
```
{{< alert warning >}}
實務上 LinkedList 很少用。需要 queue 或 stack 時，通常 ArrayDeque 更快。
{{< /alert >}}


### ArrayList 動態陣列

- index 存取快，但在中間插入或刪除慢，因為後面的元素都要搬移
- 底層是 array，容量不夠時自動擴容（約 1.5 倍），再把舊資料複製過去

```java
List<Integer> list = new ArrayList<>();

// ArrayList 只能存物件，但例如說 int 等等基本型別可直接加入，因為會自動裝箱成 Integer。
list.add(1);            // 加到尾端

list.add(0, 99);        // 插入到 index 0
list.get(1);            // 取值
list.set(1, 5);         // 改值
list.remove(0);         // 依 index 刪除
list.size();            // 長度（方法）
```

Array 和 ArrayList 還有一個可以注意的部分，是資料結構(Data type)的類別有所限制 :

- Array 可以包含 primitive data types 和 object entities
- ArrayList 只可以包含 object entries ，**但不支持 primitive data types**

```java
// array 允許 primitive data types 和 object entities
int[] array = new int[10];
Integer[] array1 = new Integer[10];

// ArrayList 允許 object entities
ArrayList<Integer> arrL1 = new ArrayList<>();
```

{{< alert danger >}}

```java
// ArrayList 不允許 primitive data types
// 當運行以下一句的code時，會出現error
ArrayList<int> arrL = new ArrayList<int>();
```

{{< /alert >}}

{{< alert warning >}}

Primitive data types : **byte**, **short**, **int**, **long**, **float**, **double**, **boolean**, **char**

{{< /alert >}}

ArrayList 和 LinkedList 的使用時機，可以參考在 [**leetcode 332. Reconstruct Itinerary**](https://leetcode.com/problems/reconstruct-itinerary/) ，答案須回傳的類型是 **List**。題目的解題架構，歸類到圖論題的 **Post-order traversal on Edges** ，所以添加答案要往第一個元素插入。 這裡就是一個可以使用 **LinkedList** 而非 **ArrayList** 的好情境 !

### Interface List<E> 方法

##### set(int index, E element)

- **set(int index, E element)**: 替換 array 中指定位置的元素。
- **返回值**: 是在指定位置**過去舊的**元素

```java

ArrayList<Integer> list = new ArrayList<>();
list.add(15);
list.add(20);
list.add(25);
list.add(22);
// list = [15, 20, 25, 22]
Integer int = list.set( 1, 55 ); // int = 20
// list = [15, 55, 25, 22]

```

##### add(int index, E element)

- **add(int index, E element)**: 插入到指定位置，然後*其他指定位置之後所有元素，向後移一個位置*。
- 返回值: 沒有返回值

```java
ArrayList<Integer> list = new ArrayList<>();
list.add(15);
list.add(20);
list.add(25);
list.add(22);
// list = [15, 20, 25, 22]

list.add( 1, 1 ); // void
// list = [15, 1, 20, 25, 22]
```

{{< alert info >}}
使用 **LinkedList** 的 add 插入效率會比 ArrayList 的 add 插入效率還要好。
{{< /alert >}}

因為 ArrayList 的 add 底層實作，首先考慮擴容，故可能要複製一個新的 array ，且指定位置之後的元素要往後一個位置。
而 **LinkedList** 直接把 node 的 reference 更改就達成插入了。


# Python

### list（動態陣列，相當於 Java 的 ArrayList）

```python
lst = [1, 2, 3]
lst.append(4)          # 加到尾端，特別注意是 append 不是 add
lst.insert(0, 99)      # 插入到 index 0
```

### 沒有內建 LinkedList，常用 deque 代替
```python
from collections import deque
dq = deque([1, 2, 3])
dq.appendleft(0)     # 頭部加入，O(1)
dq.append(4)         # 尾部加入，O(1)
dq.popleft()         # 頭部刪除，O(1)
dq.pop()             # 尾部刪除，O(1)
```

# Take way
- Python 的 `lst.pop(0)` 是 O(n)：BFS 用 list 當 queue 很容易超時，要改用 `deque.popleft()`
- Java 的 `LinkedList.get(i)` 是 O(n)：在迴圈裡用 `for (int i...) ll.get(i)` 會變成 `O(n²)`，要改用 `for-each` 或 `iterator`
- Java 的 `Arrays.asList(...)` 長度固定：可以 set，但 add、remove 會丟 UnsupportedOperationException；`List.of(...)` 則是完全不可變
- 長度寫法不同：Java array 用 arr.length、ArrayList 用 `list.size()`、String 才用 `s.length()`；Python 一律用 `len(x)`。



---

### 參考資料

- [Java - Array 與 ArrayList 的分別](https://ithelp.ithome.com.tw/articles/10229699)

- [Linked List 链表题型解题套路和模板](https://www.youtube.com/watch?v=0czlvlqg5xw&list=PLV5qT67glKSErHD66rKTfqerMYz9OaTOs&index=4)
