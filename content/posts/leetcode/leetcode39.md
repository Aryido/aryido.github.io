---
title: "39. Combination Sum"

author: Aryido

date: 2023-10-10T11:46:49+08:00

thumbnailImage: /images/leetcode/logo.jpg

categories:
  - leetcode

tags:
  - dfs
  - backtrack
  - java
  - python

comment: false

reward: false
---

<!--BODY-->

> 這題給了一個 array of **distinct integer(元素都不相同)** 以及目標總和 target ，求用此 array 來組成目標數字的所有組合。像這種要求返回所有符合要求解的題目，基本都是要利用到遞迴，類似的題目有 Subset 、 Permutation 、 Combination 等等，解題套路都是使用 DFS 和 Backtrack 來求得答案。難度給為 Medium，很適合用來練習 Backtrack，可以多看多練習。

<!--more-->

---

# 思路

是蠻典型的 backtracking 題目，有些值得注意的題目說明和隱含意義:

- `The same number may be chosen from candidates an unlimited number of times`

  這表示**不限制使用 candidates 內 element 的使用次數**

- `return a list of unique combinations`

  此題要求的答案是數字組合，並非排列。用範例 `[2,3,6,7]；target=7` 舉例，意思代表說 `[2,3,2]` 是其中一個解，而 `[[3,2,2],[2,2,3]` 為重複的組，只算一次。

一樣推薦把 Recursion Tree 畫出來幫助思考。
{{< image classes="fancybox fig-100" src="/images/leetcode/39.jpg" >}}

接下來寫出 dfs 遞歸函數，並說明 function 的一些狀態變量:

- inner: 用 inner 來裝，<到目前為止，所選的所有數字>
- target: 每次調用新的 dfs 遞歸函數時，此時的 target 要減去目前選到的數字，所以它代表的是「**還差多少**」
- level: 記錄當前的遞歸到的 for loop 下標。代表只能挑當前 level 和其之後的數字，避免回頭找數字

遞迴函數的三個要素:

- **終止條件 (base case)**: `target == 0` 代表剛好湊滿，把 inner 複製一份放進答案
- **選擇清單**: 從 `level` 開始到陣列尾端的所有元素
- **剪枝**: 如果 `candidates[i] > target`，選它一定會超過，不用往下走

{{< alert warning >}}
一開始解題時，我並沒有寫 level 這個參數，故 dfs function:

```
public void dfs( int[] candidates, Deque<Integer> inner, int target ) {
	if ( target == 0 ) {
		ans.add( new ArrayList<>( inner ) );
		return;
	}
	for ( int num : candidates ) {
		if ( num > target ) {
			return;
		}
		inner.push( num );
		dfs( candidates, inner, target - num );
		inner.pop();
	}
}
```

但這會導致出現重複組合，例如`[2,3,6,7]；target=7`，答案會變成 `[[3,2,2],[2,3,2],[2,2,3],[7]]`，其中`[[3,2,2],[2,3,2],[2,2,3]`為重複的組合，它們視為同個 combination，只是順序不一樣。

原因是每一層 for loop 都從 index 0 開始，等於允許「回頭挑」，實際上是在列舉**排列 (permutation)**，而不是組合。
{{< /alert >}}

規定一個固定的挑選順序，例如已經選了 `candidates[i]`，接下來就只能從 `candidates[i]`之後的元素開始選，以 `candidates = [2,3,6,7], target = 7` 為例，括號內為 `(level, target, inner)`:

```
dfs(0, 7, [])
├─ 選 2 → dfs(0, 5, [2])
│   ├─ 選 2 → dfs(0, 3, [2,2])
│   │   ├─ 選 2 → dfs(0, 1, [2,2,2])   → 2 > 1，return
│   │   ├─ 選 3 → dfs(1, 0, [2,2,3])   → target == 0 ✅ 收集
│   │   └─ 6 > 3，return
│   ├─ 選 3 → dfs(1, 2, [2,3])         → 3 > 2，return
│   └─ 6 > 5，return
├─ 選 3 → dfs(1, 4, [3])
│   ├─ 選 3 → dfs(1, 1, [3,3])         → 3 > 1，return
│   └─ 6 > 4，return
├─ 選 6 → dfs(2, 1, [6])               → 6 > 1，return
└─ 選 7 → dfs(3, 0, [7])               → target == 0 ✅ 收集
```

level 要傳 `i` 還是 `i + 1` ?

- 傳 `i`: 下一層還可以選到 `candidates[i]` 自己 → **可以重複使用**（本題）
- 傳 `i + 1`: 下一層只能選 `candidates[i]` 之後的元素 → **每個元素只能用一次**（leetcode 40. Combination Sum II）

---

# 解答

```java
class Solution {
	List<List<Integer>> ans = new ArrayList<>();

	public List<List<Integer>> combinationSum( int[] candidates, int target ) {
		Arrays.sort( candidates );
		dfs( candidates, new ArrayDeque<>(), target, 0 );
		return ans;
	}

	public void dfs( int[] candidates, Deque<Integer> inner, int target, int level ) {
		if ( target == 0 ) {
			ans.add( new ArrayList<>( inner ) );
			return;
		}
		for ( int i = level; i < candidates.length; i++ ) {
			if ( candidates[i] > target ) {
				return;
			}
			inner.push( candidates[i] );
			dfs( candidates, inner, target - candidates[i], i );
			inner.pop();
		}
	}
}
```

```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        candidates.sort()
        ans = []
        inner = []

        def dfs(level: int, remain: int) -> None:
            if remain == 0:
                ans.append(inner[:])
                return
            for i in range(level, len(candidates)):
                if candidates[i] > remain:
                    break
                inner.append(candidates[i])
                dfs(i, remain - candidates[i])
                inner.pop()

        dfs(0, target)
        return ans
```

### 程式細節

##### 1. 為什麼要先排序 ?

排序過後，只要遇到 `candidates[i] > target`，**後面的元素只會更大**，可以直接結束整個 for loop，這是很有效的剪枝 ; 沒有排序的話只能繼續檢查。

也注意題目有 `candidates[i] >= 2` 的設定，代表每個數字都是**正數**。這點很關鍵：因為每選一個數字 target 就一定會變小，所以遞迴**一定會結束**。如果允許 0 或負數，同一個數字可以無限重複選，遞迴就停不下來了。

##### 2. 為什麼 Java 要 `new ArrayList<>( inner )` 或者 Python 要 `inner[:]` ?

`inner` 在整個遞迴過程中**只有一份**，會被不斷 push / pop。如果直接 `ans.add( inner )`，加進去的是同一個物件的參考，所以必須在收集的當下**複製一份快照**。Python 的 `inner[:]` 也是同樣的道理，`inner[:]` 是一種切片（Slicing）語法，用來複製整個 list（淺拷貝）。

```python
path = [1, 2, 3]
copy_path = path[:]  # 複製一份新的串列

path.append(4)  # 修改原本的 path

print(path)  # 輸出: [1, 2, 3, 4]
print(copy_path)  # 輸出: [1, 2, 3] (不受影響)

```

##### 3. Java Deque 的 push 順序

`ArrayDeque.push()` 等同 `addFirst()`，是把元素放在**最前面**，所以 `new ArrayList<>( inner )` 得到的順序會是反過來的，例如 `[3,2,2]` 而不是 `[2,2,3]`。因為題目不要求順序，所以不影響答案；如果想要由小到大的順序，可以改用 `addLast()` / `removeLast()`。

##### 4. 回溯 (backtrack) 的本質

`push → dfs → pop` 這三行就是 backtrack 的核心：**做選擇 → 往下探索 → 撤銷選擇**。撤銷之後 inner 恢復成「進入這輪 for loop 前的狀態」，才能繼續嘗試下一個候選數字。

---

# 時間空間複雜度

假設 candidates **有 m 個元素小於等於 target** :

### 時間複雜度 : `O(d*m^d)；d = target/min[candidates]`

Backtrack 時間複雜度，會由 Recursion tree 的 **Node 個數**和 **Node 行為**決定。

##### {{< hl-text red >}}

Node 個數 :
{{< /hl-text >}}

> - 第一次調用遞迴，因為我們有`candidates[i] > target 返回`這個條件，所以第一層只會有 m 個 Node
> - 第二次調用遞迴，我們 target 會變小，且還是有`candidates[i] > target 返回`這個條件，所以小於 target 的元素個數，會比上一層 m 還要再少一些，假設 m_1，所以第二層會有 m\*m_1 個 Node
> - ...
>
> 承上可知總數為:`m + m*m_1 + m*m_1*m_2 + ... + m*m_1*...*m_(d-1)  ; d 為最大深度`。但由於每一層的 target 都在變小，故 m series 也都遞減，故簡化一下，假設每層都是最大值 m 個 Node ，這邊是取最大值就變成: ``m + m² + ... + m^d`
>
> 再來 Recursion tree 的深度也很難估計，故用最大深度 `target / min[candidates] = d` 來表示整個 Recursion tree 的深度，這邊也是取最大值。最深的情況就是一直選最小的那個數字，例如 `[2,3,6,7], target = 7` 時最多選 3 個 2。
>
> 承上分析，Node 個數有 :
>
> - 第一層: `m = m^1`
> - 第二層: `m*m = m^2`
> - ...
> - 第 d 層: `m*....*m = m^d`
>
> 使用等比級數和公式，總共 `m(m^d-1)/(m-1) ~ m^d` 個。

##### {{< hl-text red >}}

Node 行為 :
{{< /hl-text >}}

> - 非葉子節點: 只有插入和移除元素的操作，都是常數級的。
> - 葉子節點: 會有複製 List 的操作，因為最大深度為 d，故所有 List 內最多`d` 個元素，複製需要 `O(d)`時間。
>
> 這邊就假設所有 Node 行為都需要花 `O(d)` 時間來做事，這邊也是取最大值。

承上所有分析，時間複雜度為:
`O(Node個數*Node行為) = O(d*m^d)`，其中`d = target / min[candidates]`

排序的 `O(nlogn)` 相對於指數級的遞迴可以忽略。另外這是一個很寬鬆的上界，實際上因為「只能往後挑」加上剪枝，每一層可選的元素會越來越少，真正走訪的 Node 數遠小於 `m^d`。以題目限制來說 `target <= 40`、`candidates[i] >= 2`，所以 `d <= 20`。

### 空間複雜度 : `O(d) ；d = target/min[candidates]`

Recursion tree 深度優先搜索（DFS）會產生一個 recursion stack ，而 Recursion tree 的深度很難估計，故用最大深度 `target / min[candidates] = d`來表示吧。再來 code 有一個 for 迴圈，沒有創建額外的存儲空間，故每個 Node 還是常數空間複雜度。另外 `inner` 最多同時裝 `d` 個數字，也是 `O(d)`。

總結以上，故空間複雜度為(深度 * 常數空間): ```O(d*1)=O(d)```

{{< alert info >}}
這裡的空間複雜度**不包含輸出答案 `ans` 本身**所佔的空間，這是分析這類「回傳所有解」題目的慣例。
{{< /alert >}}

{{< alert info >}}
題目保證答案的組合數少於 150 個，這邊其實也算題目對遞迴深度做了個限制
{{< /alert >}}

---

## 補充

### 用 leetcode 40. 的角度來分析

其實<**假設 candidates 有 m 個元素小於 target**> 還蠻巧妙的...。這邊可以參考 **leetcode 40.** 的時間複雜度分析。**我們把 array 補到<如果重複使用，最多可以用幾次>的個數，再假設數字也不能重複使用**，以上思想在排列組合上，會等同於原本題目可以重複使用的情況 !

例如實際範例 :

- `int[] candidates = {2, 3, 4, 5, 6}, target = 12`

每個數字最多能用 `target / candidates[i]` 次（2 最多 6 次、3 最多 4 次、4 最多 3 次、5 和 6 最多 2 次），把它轉變成 **leetcode 40. combination sum II** 要求的條件，就變成 :

- ` int[] new_candidates ={2, 2, 2, 2, 2, 2, 3, 3, 3, 3, 4, 4, 4, 5, 5, 6, 6}`，再加上每個元素只能用一次

這樣就可以使用 **leetcode 40.** 方式來分析時間複雜度: 每個元素都是「選 / 不選」，然後每個 Node 裡面的行為都是複製一份最大 N 個元素的 list，故時間複雜度為 `O(2^N * N); N = length(new_candidates) = Σ (target / candidates[i])`。特別注意 N 是代表延長過後的 array 長度。

## 組合題家族比較

這幾題的程式碼骨架幾乎一模一樣，差別只在**下一層從哪裡開始**以及**要不要跳過重複元素**:

| 題目                   | 元素是否重複 | 可否重複使用 | 下一層起點             | 去重處理                |
| ---------------------- | ------------ | ------------ | ---------------------- | ----------------------- |
| 39. Combination Sum    | 否           | 可以         | `i`                    | 不需要                  |
| 40. Combination Sum II | 是           | 不行         | `i + 1`                | 排序 + 跳過同層相同元素 |
| 78. Subsets            | 否           | 不行         | `i + 1`                | 不需要                  |
| 90. Subsets II         | 是           | 不行         | `i + 1`                | 排序 + 跳過同層相同元素 |
| 46. Permutations       | 否           | 不行         | `0`（用 visited 標記） | 不需要                  |

---

### 參考資料

- [LeetCode 39. Combination Sum](https://leetcode.com/problems/combination-sum/)

- [[LeetCode] 39. Combination Sum 组合之和](https://www.cnblogs.com/grandyang/p/4419259.html)

- [Leetcode — 39. Combination Sum (中文)](https://anj910.medium.com/leetcode-39-combination-sum-%E4%B8%AD%E6%96%87-c8577ed9a00b)

- [39. Combination Sum](https://www.cnblogs.com/yrbbest/p/4436332.html)
