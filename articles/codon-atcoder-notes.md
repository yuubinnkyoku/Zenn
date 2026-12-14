---
title: AtCoder テンプレ Codon
emoji: 📝
type: tech
topics:
- atcoder
- codon
- kyopro
published: true
---

```
# https://zenn.dev/yuubinnkyoku/articles/codon-atcoder-notes より
```
# 入出力・基礎機能

## 入出力、format関数

Codonは `f-string` が非常に高速で推奨されます。
入力は `input()` で受け取れますが、Codonの標準ライブラリレベルで高速化されているため、`sys.stdin.readline` を使う必要性はPythonほど高くありません。型注釈をつけるとコンパイル時に有利です。

```python
# 基本的な入力
n = int(input())
a, b = input().split() # 空白区切りの複数文字列
l = [_ for _ in input()] # 区切りなしの複数文字列→分割して入力

# 複数数値入力
l, m = list(map(int, input().split())) 
l, m = [int(_) for _ in input().split()] #内包表記でもいける

# 複数数値入力の繰り返し
# l1,r1
# l2,r2
# ..,..
# ln,rn
__=[[int(___) for ___ in input().split()] for _ in range(n)]; l = [___[0] for ___ in __]; r = [___[1] for ___ in __]

# リスト入力
c = [int(_) for _ in input().split()] # リスト内包表記推奨

# 二次元配列入力
h = 5
s = [[int(c) for c in input()] for _ in range(h)]

# 桁数を指定して出力・f-string
val_a = 100
val_b = 0.987654321
print(f'{val_a:06d}-{val_b:6f}')  # 000100-0.987654

# リスト出力 (1次元,空白区切り)
for i in l:print(i,end=" ")
print(" ".join(map(str, l))) #これでもいける

# リスト出力 (2次元,空白区切り)
for i in l:
	for j in i:
		print(j, end=" ")
	print()

# リスト出力（2次元、区切りなし）
for i in l:print("".join(i))
```
 ちなみに1e6はfloatになるので`10**6`と書こう
 intの上限は$2^{63}-1$で、`9.22*(10**8)`ぐらい
 オーバーフローしそうな時は`i128()`で全ての整数を囲む
## 初期化、内包表記

Codonではリストのメモリ確保が効率的ですが、Python同様に参照の扱いは注意が必要です。`copy` モジュールは使えますが、内包表記で新しく作ったほうがコンパイラにとって最適化しやすい場合が多いです。

```python
# 1次元配列初期化
a = [0] * 5
b = a[:] # スライスによるコピー

# 2次元配列初期化 (内包表記を使うのが鉄則)
h, w = 5, 3
dp = [[0] * w for _ in range(h)]

# 内包表記（CodonはこれがC++並に爆速になります）
odd = [i for i in range(100) if i % 2 == 1]

f=1 if k in a else 0 # k in aがTrueの時1、Falseのとき0
```
## 床関数、天井関数
```python
floor(x)
ceil(x)
```
## 添字と中身を同時に回す
リストでも文字列でも
インデックスと中身を同時に1文字で回せる
```python
for i, x in enumerate(a):
    # i: 添字
    # x: a[i]
```

## 二次元配列の転置、90°回転
```python
# 転置 (Transpose)
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
transposed = [[row[i] for row in matrix] for i in range(w)]

# 90度回転など
rotated = [list(row)[::-1] for row in zip(*matrix)] # zip(*...)テクニックはCodonでも有効

# 8方向
hoko=[[-1,-1],[-1,0],[-1,1],[0,-1],[0,1],[1,-1],[1,0],[1,1]]

# 4方向
hoko=[[-1,0],[0,-1],[0,1],[1,0]]

# 周辺9マス
hoko=[[-1,-1],[-1,0],[-1,1],[0,-1],[0,0],[0,1],[1,-1],[1,0],[1,1]]
```
## setの削除、取り出し、リスト全部追加、包含判定、結合
```python
s.remove() #エラーになる
s.discard()  #エラーにならない TrueFalseとかは返ってこない

x = next(iter(s)) #適当に1つ取り出す
x = s.pop() #適当に1つ取り出して削除

s.update({4, 5}) #リスト/集合で追加
s.difference_update([5, 6]) #リスト/集合で消去  エラーにならない
```
Codonの場合、discardやpopした場所には **「削除済み（トゥームストーン）」の印** が書かれるので、削除しまくった後にinやadd、popしようとすると **消した分まで走査** してしまうので遅い
`set` の包含判定は `in` で1つずつ見るより、集合演算を使うと短く書けます。
```python
s1 = {1, 2}
s2 = {1, 2, 3}
print(s1 <= s2) # 部分集合
print(s1 < s2)  # 真部分集合
```
結合
```python
a = {1, 2, 3}
b = {2, 3, 4}

a | b   # {1, 2, 3, 4}        和集合
a & b   # {2, 3}              積集合
a - b   # {1}                 差集合(左にあるやつの中で右にないもの)
b - a   # {4}                 差集合(右にあるやつの中で左にあるもの)
a ^ b   # {1, 4}              対称差(どちらかだけにある要素)
```
## dictのキーの所在判定/出現回数、文字列の合成

辞書にキーがあるかは `key in d` が基本です。`key in d.keys()` や `key in set(d.keys())` はCodonで遅くなったりコンパイルに詰まったりしやすいです。

```python
d = {1: 10, 2: 20}
if 1 in d:
    print(d[1])
```


こういうの
```python
  if a in d:d[a]+=1
  else:d[a]=1
```
は
```python
d[a] = d.get(a, 0) + 1
```
と書くことができる(勝手に追加されたりもしない)
`d.get(a, 0)`はaがあるときその個数、なければ0を返すという意味


文字列を `ans += ch` のように伸ばし続けると遅い。リストに貯めて最後に `join` する

```python
res = []
for ch in "abc":
    res.append(ch)
print("".join(res))
```

ちなみにリストは`[12,59,0]>[12,58,59]`みたいな大小比較もできるしソートも出来る
## dequeの追加、削除

```python
from collections import deque

d=deque(a) #listを渡せる O(n)

d.append(x) #末尾に追加 ならしO(1)
d.appendleft(x) #最初に追加 ならしO(1)

a=d.pop() #末尾を取得して削除 O(1)
a=d.popleft() #先頭を取得して削除 O(1)

d[2] #ランダムアクセス O(1) 代入やスライスは不可
```
~~`remove`、`.index`、`.count`、~~`in`、~~`reverse`、~~`reversed`、`len`なども使える 意外とCodonだと使えなかった

## Fraction（有理数）
Codonだと使えない。分母と分子を持って頑張るか諦めてPyPyなどを使おう

```python
from fractions import Fraction

a = Fraction(2, 6)   # 自動で約分され、1/3

#和差積商、n乗などは普通にできる

bunsi=a.numerator   # 分子: 1
bunbo=a.denominator # 分母: 3
print(float(a))     # 小数へ変換

#10進数の**文字列**から作る
Fraction("0.1")       # 1/10
Fraction("1.25")      # 5/4
Fraction("3/7")       # 3/7

# floatから直接作ると浮動小数点数誤差でバグるので注意！！！
Fraction(0.1)#バグる
Fraction(str(0.1))#絶対にこうする
```
## match文
```python
match a:
	case 1:
		print(1)
	case 2:
		print(2)
	case _: #else:みたいな感じ
		print("other")
```

```python
match n:
    case x if x < 0: #x<0であるようなxと等しいか?
        print("negative")
    case 0:
        print("zero")
    case _:
        print("positive")

#これと等価

if n < 0:
    print("negative")
elif n == 0:
    print("zero")
else:
    print("positive")
```
## 浅いコピー、深いコピー
中身がint, str, float, bool, intのtuple →浅いコピーでいい
中身がlist, dict→次元に応じた深いコピーが必要
新しいものを作る場合(a=10に+=1して「11」という新たなものを作るなど)は浅くても片方しか変わらない
新しいガワは作らずに中身だけ変わる場合は浅いと同期されちゃう

- 浅いコピー
```python
ndp = dp
```
  
- 深いコピー
```python
# 1次元配列
ndp = dp[:]
# 2次元配列
ndp = [row[:] for row in dp]
# 3次元配列
ndp = [[row[:] for row in mat] for mat in dp]

# これでも良いけど重い
from copy import deepcopy
b = deepcopy(a)
```

## bit演算
Codonの int はPythonの無限桁整数ではなく、基本は64bit符号付き整数。
そのため 1 << 100 みたいな巨大bit集合はPython感覚で使わない方がよい。
競プロなら n <= 60 程度のbit集合は扱いやすい。
bit演算は`+`とか`-`より優先順位が低いので注意

```python
x & y # AND
x | y # OR
x ^ y # XOR
~x # NOT

3 << 2 # 左シフト=2^k倍
12 >> 2 # 右シフト=2^kで割った床

x.popcnt() #2進数での各位の和
x.bit_length #2進数での桁数 floor(log2(x))+1と等しい(x>0) `64 - abs(self).__ctlz__()`じゃないと動かないかも?

# 代入付き演算子もできる
a &= b # a = a & b
a |= b # a = a | b
a ^= b # a = a ^ b
a <<= 2 # a = a << 2
a >>= 1 # a = a >> 1

# i bit目が立っているか見る
# 一番右が0bit目
x = 13 # 1101
i = 2
if (x >> i) & 1:
    print("i bit目は1")
else:
    print("i bit目は0")

# i bit目を立てる
x = 0
i = 3
x |= 1 << i
print(x) # 1000 -> 8

# i bit目を消す
x = 15 # 1111
i = 2
x &= ~(1 << i)
print(x) # 1011 -> 11

# i bit目を反転する
x = 15 # 1111
i = 1
x ^= 1 << i
print(x) # 1101 -> 13

# i bit目を j にする
x = (x & ~(1 << i)) | (j << i)

# 部分集合列挙
s = 13 # 1101
sub = s
while sub:
    print(sub)
    sub = (sub - 1) & s
# 1101, 1100, 1001, 1000, 0101, 0100, 0001
# S⊂T⊂{0,1,2,...,n-1}などの列挙で使う
# ちなみにこれはある数xが出てくるのが「SとT」「Sのみ」「なし」の3パターンあり、これがn個あるので組み合わせは3^n個ある

# 空集合も含める部分集合列挙
s = 13
sub = s
while True:
    print(sub)
    if sub == 0:
        break
    sub = (sub - 1) & s

# 昇順で空集合を含めない
s = 13 # 1101  
sub = 0  
while True:  
	sub = (sub - s) & s  
	if sub == 0:  
		break  
	print(sub)
```
s=101011の部分集合の中で
sub=101000の次に小さいのは
100011だが、これはsub-1=101000-1=100111とs=101011の和集合である

一応、10進数2進数変換
```python
bin(x) # 10進数 -> 2進数文字列  0bがつく
int(s, 2) # 2進数文字列 -> 10進数
```

## 対数関数
```python
import math

math.log(x, y) # log_y x
math.log10(x)
math.log2(x)
```
# 基礎アルゴリズム

## 2重ループ脱出、二分探索

`bisect` モジュールはCodonでも標準サポートされています。
ループ処理はCodonの得意分野（C++等と同等速度）なので、無理にライブラリを使わず愚直に書いても高速です。

```python

# 2重ループ脱出
# Codonでもフラグ管理や関数化してreturnで抜けるのがきれい
def solve_loop(n, y):
    for i in range(n + 1):
        for j in range(n - i + 1):
            k = n - i - j
            if y - 10000 * i - 5000 * j == 1000 * k:
                print(f'{i} {j} {k}')
                return
    print('-1 -1 -1')

# 二分探索
import bisect
arr = [1, 2, 3, 5, 6, 7, 8, 9]
idx = bisect.bisect_left(arr, 8)
```

- ライブラリなし二分探索
```python
left = 0
right = len(array) - 1
while left <= right:
  mid = (left + right) // 2
  if array[mid] == target:
    print(mid)
  elif array[mid] < target:
    low = mid + 1
  else:
    high = mid - 1
```
leftが指すところは絶対にFalse、rightが指すところは絶対にTrueのように意識するとバグらせにくい
doubleの二分探索は浮動小数点数誤差でバグりやすいので、forで十分な回数を指定してやると良い
あとCodonの場合出力時にf-stringで
```python
print(f"{mid:.15f}")
```
のようにしないと勝手に丸められる

## アルファベット一覧

`str.maketrans` / `translate` はCodonのバージョンによっては未実装または挙動が異なる可能性があるため、辞書を使った置換が無難です。

```python
# アルファベット
# ord('a') -> 97
# chr(97) -> 'a'
al = [chr(97 + i) for i in range(26)]
```
## 尺取り法
区間の更新を $O(1)$ でできれば、全体で $O(N)$ 
単調性があることが条件
片方をforで固定して、もう片方をwhileで1ずつ増やしていく感じ

- 区間和がK以下(すべて非負)の例
```python
def shakutori(a: list[int], k: int):
    n = len(a)
    l = 0
    s = 0
    cnt = 0
    length = 0
    for r in range(n):
        s += a[r]  # 右端を伸ばす
        while s > k:  # 条件を満たすまで左端を縮める
            s -= a[l]
            l += 1
        cnt += r - l + 1
        length = max(length, r - l + 1)
    return cnt, length


a = [2, 1, 3, 2, 1]
print(shakutori(a, 4))  # (8, 2)
```
`l`：区間の左端（含む）
`r`：区間の右端（含む）
`s`：現在の区間和
`cnt`：条件を満たす区間の総数
`length`：条件を満たす区間の最大長
## 座標圧縮（座圧）

```python
def zaatu(arr: list[int]) -> list[int]:
    """
    配列を座標圧縮して、圧縮後の配列を返す
    例: [100, 20, 20, 50] -> [2, 0, 0, 1]
    """
    # 1. 重複を除去してソート (O(N log N))
    unique_sorted = sorted(list(set(arr)))
    
    # 2. 値 -> 順位 のマッピングを作成 (O(N))
    mapping = {val: i for i, val in enumerate(unique_sorted)}
    
    # 3. 元の配列を変換 (O(N))
    return [mapping[x] for x in arr]

# --- 使用例 ---
def main():
    # 入力例
    A = [8, 100, 33, 33, 100, 12, 8]
    
    # 実行
    compressed_A = zaatu(A)
    
    print(f"Original:   {A}")
    print(f"Compressed: {compressed_A}")

    # 復元用のリスト（必要であれば）
    # unique_sorted があれば、 compressed_A[i] の元の値は unique_sorted[compressed_A[i]]

if __name__ == "__main__":
    main()
```

## bit全探索
```python
for i in range(2 ** n):
	for j in range(n):
		if ((i >> j) & 1):
			#n個のうちj番目が1である
```

- n&1とn%2は等価
  例 5&1→0b101&0b001→0b001
  1を2進数にしたときの$2^1$の位以降は0なので、$2^0$の位=偶奇がそのままのこる

## 平方数判定、正確な平方根、その床

平方根を `n ** 0.5` や `pow(n, 0.5)` の小数で扱うと、巨大な整数で誤差が出てWAになりやすいです。~~平方数判定や「平方根の床」が必要なときは `math.isqrt` を使います。~~ Codon未対応

```python
import math

n = int(input())
r = math.isqrt(n) #Codonだと使えない！！！

if r * r == n:
    print("square")
else:
    print("not square")

# floor(sqrt(n)) が欲しいだけなら r を使う
print(r)
```
# グラフ
- 木の性質
連結で閉路を持たない無向グラフ
木の点の数=辺の数+1
頂点数2以上の木には必ず次数1の点が存在する
次数1の点の中で1つを根として見ると、
- すべての辺は根に近づくような向きを持てる
- すべての点は、隣接する頂点の中でより根に近いもの=「親」を持てる
- 子を持たない頂点=葉が末端にある

二分木=各頂点が高々2個の子を持つ木
隣接行列
隣接リスト

単純=同じところを結ぶ複数の辺や再帰的な辺がない

パスグラフ判定→連結成分が、辺の本数+1=点の本数かつ点に繋がる辺の数が2以下
有向グラフの場合は入る数と出る数を厳しく見る
## 入力
```python
n, m = [int(_) for _ in input().split()]
graph = [[] for _ in range(n)]

for i in range(m):
    a, b = [int(_) for _ in input().split()]
    a -= 1;b -= 1
    graph[a].append(b)
    graph[b].append(a)

# 重み付き
n, m = [int(_) for _ in input().split()]
graph = [[] for _ in range(n)]

for i in range(m):
    a, b, c = [int(_) for _ in input().split()]
    a -= 1
    b -= 1
    graph[a].append((b, c))
    graph[b].append((a, c))

# 木なら辺はn-1個
n = int(input())
graph = [[] for _ in range(n)]

for i in range(n - 1):
    a, b = [int(_) for _ in input().split()]
    a -= 1
    b -= 1
    graph[a].append(b)
    graph[b].append(a)
```
## 深さ優先探索（DFS）
Codonはクラスや辞書の扱いも高速です。`deque` は `collections` からインポートします。

- DFS (Stack)
```python
def dfs(start, n, graph):
  visited = [False] * n
  stack = [start]
  visited[start] = True
  # 訪問時の処理 

  while stack:
    u = stack.pop()
    for v in graph[u]:
      if not visited[v]:
        visited[v] = True
        stack.append(v)
        # 追加時の処理

dfs(0, n, graph)
```
- DFS(Stack)+経路復元
```python
def dfs_with_path(start_node, goal_node, n_nodes, graph):
    # 親ノードを記録する配列 (-1は未訪問/親なし)
    prev = [-1] * n_nodes
    prev[start_node] = start_node # スタート地点の親は自分自身などにしておく
    
    stack = [start_node]
    
    while stack:
        u = stack.pop()
        
        if u == goal_node:
            break
        
        for v in graph[u]:
            if prev[v] == -1: # 未訪問チェック
                prev[v] = u   # vの親はu
                stack.append(v)
    
    # 経路復元
    if prev[goal_node] == -1:
        return [] # 到達不能
        
    path = []
    curr = goal_node
    while curr != start_node:
        path.append(curr)
        curr = prev[curr]
    path.append(start_node)
    return path[::-1] # 逆順にして返す

# 使用例
path = dfs_with_path(0, 4, N, adj)
print(*path) # 出力例: 0 3 6 4 (順序は隣接リストの並び順依存)
```
- DFS(再帰)
  Codonなら動くがPyPyだと動かないみたいな場合もあるので、互換性気にするならStackの方が良い
```python
n = 7
graph = [[1, 2, 3],[0],[5, 0],[6, 0],[6],[2],[3, 4]]

visited = [False] * n

def dfs(u):
    visited[u] = True

    # 行きがけの処理
    print(f"Visit: {u}")

    for v in graph[u]:
        if not visited[v]:
            dfs(v)

    # 帰りがけの処理をするならここ

dfs(0)
```
- DFS(サイクル検出・復元) 無向グラフ
```python
# 無向グラフのサイクル検出・復元
# 戻り値: サイクルの頂点列（始点と終点が同じ）、なければ []

def find_cycle_undirected(n: int, graph: list[list[int]]) -> list[int]:
    # 0: 未訪問, 1: 探索中, 2: 探索終了
    state = [0] * n
    parent = [-1] * n

    def dfs(u: int, p: int) -> tuple[int, int]:
        state[u] = 1

        for v in graph[u]:
            if v == p:
                continue

            if state[v] == 0:
                parent[v] = u
                res = dfs(v, u)
                if res[0] != -1:
                    return res

            elif state[v] == 1:
                # 探索中の頂点に戻った -> サイクル
                return (v, u)

        state[u] = 2
        return (-1, -1)

    cycle_start = -1
    cycle_end = -1

    # 非連結グラフにも対応
    for s in range(n):
        if state[s] == 0:
            cycle_start, cycle_end = dfs(s, -1)
            if cycle_start != -1:
                break

    if cycle_start == -1:
        return []

    # cycle_start <- ... <- cycle_end を parent で復元
    res_cycle = [cycle_start]
    cur = cycle_end
    while cur != cycle_start:
        res_cycle.append(cur)
        cur = parent[cur]

    res_cycle.append(cycle_start)

    # 順方向にして返す
    return res_cycle[::-1]
```

  - DFS(サイクル検出・復元) 有向グラフ
探索中の頂点に到達したらサイクル
探索完了してるやつはOK(ただの合流点)
```python
# 有向グラフのサイクル検出・復元
# 戻り値: サイクルの頂点列（始点と終点が同じ）、なければ []

def find_cycle_directed(n: int, graph: list[list[int]]) -> list[int]:
    # 0: 未訪問, 1: 探索中, 2: 探索終了
    state = [0] * n
    parent = [-1] * n

    def dfs(u: int) -> tuple[int, int]:
        state[u] = 1

        for v in graph[u]:
            if state[v] == 0:
                parent[v] = u
                res = dfs(v)
                if res[0] != -1:
                    return res

            elif state[v] == 1:
                # u -> v で探索中の頂点に戻った
                return (v, u)

        state[u] = 2
        return (-1, -1)

    cycle_start = -1
    cycle_end = -1

    # 非連結でも全頂点を見る
    for s in range(n):
        if state[s] == 0:
            cycle_start, cycle_end = dfs(s)
            if cycle_start != -1:
                break

    if cycle_start == -1:
        return []

    res_cycle = [cycle_start]
    cur = cycle_end
    while cur != cycle_start:
        res_cycle.append(cur)
        cur = parent[cur]

    res_cycle.append(cycle_start)

    return res_cycle[::-1]
```
-  DFS(全サイクル列挙) Functional Graph
  各頂点の出次数が1
  ```python
# 引数:
#   n: 頂点数
#   nxt: nxt[u] = 頂点 u から遷移する先の頂点 (0-indexed)
# 戻り値:
#   各閉路の頂点リストのリスト（例: [[0, 3], [1, 4]]）
#   ※ 始点の重複はなく、len(cyc) がそのまま閉路の長さ（周期）になる

def find_all_cycles_functional(n: int, nxt: list[int]) -> list[list[int]]:
    # 0: 未訪問, 1以上: 何回目の探索(s + 1)で訪れたか
    visited = [0] * n
    cycles: list[list[int]] = []

    for s in range(n):
        if visited[s] != 0:
            continue

        round_id = s + 1
        cur = s
        while visited[cur] == 0:
            visited[cur] = round_id
            cur = nxt[cur]

        # 今回の探索中に訪れた頂点に戻ってきた場合のみ新しい閉路
        if visited[cur] == round_id:
            cyc = [cur]
            v = nxt[cur]
            while v != cur:
                cyc.append(v)
                v = nxt[v]
            cycles.append(cyc)

    return cycles  
  ```
- DFS(グリッド)
```python
h, w = [int(_) for _ in input().split()]
l = [input() for _ in range(h)]

dirs = [(1, 0), (-1, 0), (0, 1), (0, -1)]

def dfs(si: int, sj: int):
    visited = [[False] * w for _ in range(h)]
    stack = [(si, sj)]
    visited[si][sj] = True
    while stack:
        i, j = stack.pop()
        # (i,j) を訪問したときの処理
        for di, dj in dirs:
            ni, nj = i + di, j + dj
            if 0 <= ni < h and 0 <= nj < w and not visited[ni][nj] and l[ni][nj] != "#":
                visited[ni][nj] = True # 積むときに訪問済みにする！
                stack.append((ni, nj))

dfs(0, 0)
```
## 幅優先探索（BFS）

重みがないとき

- BFS
```python
from collections import deque

# BFS (幅優先探索)
n = 7 #頂点の数
graph = [[1, 2, 3], [0], [5, 0], [6, 0], [6], [2], [3, 4]] #ぐらふ

def bfs(start_node):
    dist = [-1] * n #各頂点までの最短距離
    dist[start_node] = 0
    q = deque([start_node])
    
    while q:
        u = q.popleft()
        for v in graph[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                q.append(v)
    return dist

print(bfs(0))
```

- グリッド多視点BFS
グリッド最短距離は `deque` でBFSします。スタートが複数ある場合は、最初に全部キューへ入れるだけです。

```python
from collections import deque

l = [input() for _ in range(h)]
dist = [[-1] * w for _ in range(h)]
q = deque()

# 多始点の場合: 条件を満たすマスを全部入れる
for i in range(h):
    for j in range(w):
        if l[i][j] == "S":
            dist[i][j] = 0
            q.append((i, j))

dirs = [(1, 0), (-1, 0), (0, 1), (0, -1)]
while q:
    i, j = q.popleft()
    for di, dj in dirs:
        ni = i + di
        nj = j + dj
        if not (0 <= ni < h and 0 <= nj < w):
            continue
        if l[ni][nj] == "#":
            continue
        if dist[ni][nj] != -1:
            continue
        dist[ni][nj] = dist[i][j] + 1
        q.append((ni, nj))
```

- 経路復元
経路復元が必要な場合は、どこから来たかを `prev` に保存します。
```python
prev = [[(-1, -1)] * W for _ in range(H)]

# 遷移時
prev[ni][nj] = (i, j)

# goal から start へ戻して反転
path = []
cur = goal
while cur != start:
    path.append(cur)
    ci, cj = cur
    cur = prev[ci][cj]
path.append(start)
path.reverse()
```
## Bellman-Ford
計算量：頂点数N,辺数MならO(NM)
求まるもの：1つの始点から全頂点への最短距離
負の辺：OK
```python
INF = 1 << 60

N, M, S = map(int, input().split())

edges: list[tuple[int, int, int]] = []
for _ in range(M):
    u, v, w = map(int, input().split())
    edges.append((u, v, w))

dist = [INF] * N
dist[S] = 0

# 「使える辺の本数」を1本ずつ増やしていくイメージ
for _ in range(N - 1):
    updated = False

    for u, v, w in edges:
        # uまで行けるなら、
        # 「uまでの最短経路 + 辺 u->v」で v を更新
        if dist[u] != INF and dist[v] > dist[u] + w:
            dist[v] = dist[u] + w
            updated = True

    if not updated:
        break
```

負閉路判定も付けるなら、その後もう1回：

```python
negative_cycle = False

for u, v, w in edges:
    if dist[u] != INF and dist[v] > dist[u] + w:
        negative_cycle = True
```

## Floyd-Warshall
計算量：頂点数NならO(N^3)
求まるもの：全頂点同士の最短距離
負の辺：OK
```python
INF = 1 << 60

n, m = [int(_) for _ in input().split()]

dist = [[INF] * n for _ in range(n)]

for i in range(n):
    dist[i][i] = 0

for _ in range(m):
    u, v, w = [int(__) for __ in input().split()]
    u-=1;v-=1
    dist[u][v] = min(dist[u][v], w)
    dist[v][u] = min(dist[v][u], w)

# 中継地点として使ってよい頂点を
# 0, 1, 2, ... と1個ずつ増やす
for k in range(n):
    for i in range(n):
        for j in range(n):
            if dist[i][k] != INF and dist[k][j] != INF:
                dist[i][j] = min(dist[i][j],dist[i][k] + dist[k][j])
```
負閉路判定
```python
for i in range(N):
    if dist[i][i] < 0:
        # 負閉路あり
```
## Dijkstra法
計算量：頂点数N,辺数MならO((N+M)logN)
求まるもの：1つの始点から全頂点への最短距離
負の辺：ダメ！
```python
import heapq

INF = 10**18

dist = [INF] * n
dist[start] = 0
pq = [(0, start)]

while pq:
	d, u = heapq.heappop(pq) #コスト、頂点
	
	if d > dist[u]:
		continue
	
	for v, weight in graph[u]:
		if dist[u] + weight < dist[v]:
			dist[v] = dist[u] + weight
			heapq.heappush(pq, (dist[v], v))
```

## Union Find（DSU）
`find(x)`：償却 $O(\alpha(N))$
`union(x, y)`：償却 $O(\alpha(N))$
`is_same(x, y)`：償却 $O(\alpha(N))$
初期化 ：$O(N)$

$\alpha(N)$ は逆アッカーマン関数。増え方が異常に遅く、$N=10^{100}$ でも4なので、ほぼ$O(1)$

大きい木の根に小さい木の根をくっつける(マージテク)・長いやつは1つずつ直接根に付け替える(経路解析)で超高速になる

集合の結合と代表値の取得、同じ集合に含まれているか判定などができる
```python
class UnionFind:
    par: list[int]
    size: list[int]

    def __init__(self, n: int):
        self.par = [i for i in range(n)] #親
        self.size = [1] * n

    def find(self, x: int) -> int:
        root = x
        while self.par[root] != root:
            root = self.par[root]
        
        curr = x
        while curr != root:
            parent = self.par[curr]
            self.par[curr] = root
            curr = parent
        return root

    def union(self, x: int, y: int) -> bool:
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        if self.size[root_x] < self.size[root_y]:
            root_x, root_y = root_y, root_x

        self.par[root_y] = root_x
        self.size[root_x] += self.size[root_y]

        return True

    def is_same(self, x: int, y: int) -> bool:
        return self.find(x) == self.find(y)

    def get_size(self, x: int) -> int:
        return self.size[self.find(x)]
    
    def groups(self) -> list[list[int]]:
	    groups = [[] for _ in range(len(self.par))]
	
	    for i in range(len(self.par)):
	        groups[self.find(i)].append(i)
	
	    return [group for group in groups if group]



uf = UnionFind(n)
uf.union(u, v)
uf.is_same(0, 4)
```

## Kruskal法（最小全域木）
頂点数N、辺数Mで
計算量 O(M log M)
コストが小さい辺から確定させ、サイクルは飛ばす
```python
class UnionFind:
    par: list[int]
    size: list[int]

    def __init__(self, n: int):
        self.par = [i for i in range(n)]
        self.size = [1] * n

    def find(self, x: int) -> int:
        root = x
        while self.par[root] != root:
            root = self.par[root]

        curr = x
        while curr != root:
            parent = self.par[curr]
            self.par[curr] = root
            curr = parent

        return root

    def union(self, x: int, y: int) -> bool:
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        if self.size[root_x] < self.size[root_y]:
            root_x, root_y = root_y, root_x

        self.par[root_y] = root_x
        self.size[root_x] += self.size[root_y]

        return True

    def is_same(self, x: int, y: int) -> bool:
        return self.find(x) == self.find(y)

    def get_size(self, x: int) -> int:
        return self.size[self.find(x)]
    
    def groups(self) -> list[list[int]]:
	    groups = [[] for _ in range(len(self.par))]
	
	    for i in range(len(self.par)):
	        groups[self.find(i)].append(i)
	
	    return [group for group in groups if group]


n, m = [int(_) for _ in input().split()]

edges = []

for _ in range(m):
    u, v, cost = [int(_) for _ in input().split()]
    edges.append((cost, u - 1, v - 1))

edges.sort()

uf = UnionFind(n)

ans = 0

for cost, u, v in edges:
    if uf.union(u, v):
        ans += cost

print(ans)
```
## LCA（最小共通祖先）
木上で、2頂点 `u, v` の最小共通祖先を高速に求めます。  
ダブリングを使う
前処理 `O(N log N)`、各クエリ `O(log N)` 
- LCA(n, graph, 0): 頂点数nで根が0の木graphをつくる
-  lca(u, v): u と v の最小共通祖先
- dist(u, v): u と v の木上距離
- kth_ancestor(v, k): v から k 個上の祖先

```python
class LCA:
    n: int
    log: int
    depth: list[int]
    parent: list[list[int]]

    def __init__(self, n: int, graph: list[list[int]], root: int):
        self.n = n

        # log = ceil(log2(n)) + 1 相当
        self.log = 1
        while (1 << self.log) <= n:
            self.log += 1

        self.depth = [-1] * n
        self.parent = [[0] * n for _ in range(self.log)]

        # 再帰DFSではなくスタックで根付き木を作る
        stack = [root]
        self.depth[root] = 0
        self.parent[0][root] = root

        while stack:
            u = stack.pop()
            for v in graph[u]:
                if self.depth[v] != -1:
                    continue
                self.depth[v] = self.depth[u] + 1
                self.parent[0][v] = u
                stack.append(v)

        # ダブリング表を作る
        for k in range(self.log - 1):
            for v in range(n):
                self.parent[k + 1][v] = self.parent[k][self.parent[k][v]]

    def kth_ancestor(self, v: int, k: int) -> int:
        # v から k 個上の祖先を返す
        for i in range(self.log):
            if (k >> i) & 1:
                v = self.parent[i][v]
        return v

    def lca(self, a: int, b: int) -> int:
        # 深さをそろえる
        if self.depth[a] < self.depth[b]:
            a, b = b, a

        diff = self.depth[a] - self.depth[b]
        a = self.kth_ancestor(a, diff)

        if a == b:
            return a

        # 上から見て、親が違うところまで同時に上げる
        for k in range(self.log - 1, -1, -1):
            if self.parent[k][a] != self.parent[k][b]:
                a = self.parent[k][a]
                b = self.parent[k][b]

        return self.parent[0][a]

    def dist(self, a: int, b: int) -> int:
        c = self.lca(a, b)
        return self.depth[a] + self.depth[b] - 2 * self.depth[c]


lca = LCA(n, graph, 0)

print(lca.lca(4, 5))  
print(lca.dist(4, 5))
```
## 超頂点
複数の頂点を「同じグループ」としてまとめて扱いたいとき、グループそのものを表す頂点(超頂点)を追加する。
グループ内の頂点を互いにすべてつなぐと $O(n^2)$ 本の辺が必要だが、超頂点を経由することで $O(n)$ 本にできる。

元の頂点を `0 ~ n-1`、グループ`i`を表す超頂点=`n+i`として`n`~`n+m-1` に置く。

- コスト`c`で移動する場合
```python
# graph[u] = [(行き先, コスト), ...]

graph = [[] for _ in range(n + m)]

for i in range(m):
    super_node = n + i
    c = cost[i]
    for v in groups[i]:
        graph[v].append((super_node, 0))
        graph[super_node].append((v, c))
```
このように、`u -> 超頂点` か `超頂点 -> v` のどちらかで`c`を加算する
## 木の直径

木の直径 = 木の中の2頂点間の距離の最大値。

- 重みなし：通る辺の本数
- 重み付き：通る辺の重みの総和

**任意の頂点から最も遠い頂点を探し、その頂点からもう一度最も遠い頂点を探すと、木の直径が求まる。**
> [!note]- 証明
> 直径が奇数のとき、真ん中の辺の端点から複数の根付き木が生えていると考えることができる。任意の点から最も遠い点はその辺を通って直径の端点になる。そして端点から最も遠いのは直径をなすセットの端点である。
> 直径が偶数のとき、中心の頂点から複数の部分木が生えていると考えることができる。すると任意の点から最も遠い点は中心を経由して最も深い層のどれかになる。

探索2回なのでO(n)

- 重みなし（BFS 2回）
```python
from collections import deque

# graph: 0-indexedの無向木の隣接リスト
# 戻り値: 最遠頂点、距離配列、親配列
def farthest(start, graph):
    n = len(graph)
    dist = [-1] * n
    prev = [-1] * n
    dist[start] = 0
    q = deque([start])

    while q:
        u = q.popleft()
        for v in graph[u]:
            if dist[v] != -1:
                continue
            dist[v] = dist[u] + 1
            prev[v] = u
            q.append(v)

    far = start
    for i in range(n):
        if dist[i] > dist[far]:
            far = i

    return far, dist, prev


# 木の直径
a, _, _ = farthest(0, graph)
b, dist, prev = farthest(a, graph)

diameter = dist[b]
print(diameter)
```
経路復元
```python
# a → b の経路（0-indexed）
path = []
v = b
while v != -1:
    path.append(v)
    v = prev[v]

path.reverse()
print(path)
```

- 重み付き（DFS 2回）
辺の重みが非負のときだけ

```python
# graph[u] = [(v, w), ...]
# v: 隣接頂点、w: 辺の重み
def farthest_weighted(start, graph):
    n = len(graph)
    dist = [0] * n
    parent = [-1] * n
    parent[start] = start
    stack = [start]

    while stack:
        u = stack.pop()
        for v, w in graph[u]:
            if parent[v] != -1:
                continue
            parent[v] = u
            dist[v] = dist[u] + w
            stack.append(v)

    far = start
    for i in range(n):
        if dist[i] > dist[far]:
            far = i

    return far, dist


a, _ = farthest_weighted(0, graph)
b, dist = farthest_weighted(a, graph)

diameter = dist[b]
print(diameter)
```
## 木DP
計算量： $O(N)$（頂点ごとの状態数を $K$ とすると $O(NK)$）

適当な頂点を根として木を根付き木とみなし、**「葉の計算結果を集めて親の値を決める（帰りがけ順）」** DP
木には閉路がないので、`visited` 配列を持たなくても**直前の親 `p` に戻らないようにするだけ**で全頂点を1回ずつ訪問できる

- 部分木のサイズを求める
```python
# n: 頂点数, graph: 0-indexedの無向木の隣接リスト
sub_size = [1] * n  # 自分自身を含めるので初期値は1

def dfs(u: int, p: int):
    for v in graph[u]:
        if v == p:
            continue
        dfs(v, u)
        # 帰りがけに子 v の情報を親 u に集約する
        sub_size[u] += sub_size[v]

dfs(0, -1)
print(sub_size)
```

- 状態を持つ木DP（最大独立集合：頂点を選ぶ / 選ばない）
隣り合う頂点を同時に選べない条件で、選べる頂点数の最大値（重み付きなら `dp1[u] = weight[u]` にする）を求める典型パターン。
`dp[u][2]` の2次元配列より、1次元配列を状態数ぶん用意するほうがCodonでは高速で書きやすい。
```python
# dp0[u]: 頂点 u を「選ばない」ときの u の部分木での最大値
# dp1[u]: 頂点 u を「選ぶ」ときの u の部分木での最大値
dp0 = [0] * n
dp1 = [1] * n

def dfs(u: int, p: int):
    for v in graph[u]:
        if v == p:
            continue
        dfs(v, u)
        # u を選ばないなら、子 v は選んでも選ばなくてもよい
        dp0[u] += max(dp0[v], dp1[v])
        # u を選ぶなら、子 v は選べない
        dp1[u] += dp0[v]

dfs(0, -1)
print(max(dp0[0], dp1[0]))
```

- 非再帰で書く場合（帰りがけ順をスタックで作る）
行きがけ順 `order` をスタックで作ってから `reversed(order)` で回すと、必ず「子 → 親」の順番で処理できる。
```python
parent = [-1] * n
order = []
stack = [0]

while stack:
    u = stack.pop()
    order.append(u)
    for v in graph[u]:
        if v == parent[u]:
            continue
        parent[v] = u
        stack.append(v)

sub_size = [1] * n
# 葉側から根に向かって集計
for u in reversed(order):
    p = parent[u]
    if p != -1:
        sub_size[p] += sub_size[u]
```
## 強連結成分（SCC）分解
強連結成分…互いに行き来可能な頂点の集合
無向グラフの場合、ただの連結成分なので普通にDFS/BFSすれば十分
引数:
	`n`: 頂点数 (0-indexed)
	`graph`: 有向グラフの隣接リスト
戻り値:
	強連結成分ごとの頂点リスト（トポロジカル順(依存するものが必ず先): 上流 -> 下流）
```python
def scc(n: int, graph: list[list[int]]) -> list[list[int]]:
    now_ord = 0
    group_num = 0
    visited: list[int] = []
    low = [0] * n
    ord_ = [-1] * n
    ids = [0] * n

    for s in range(n):
        if ord_[s] != -1:
            continue

        ord_[s] = low[s] = now_ord
        now_ord += 1
        visited.append(s)
        stack_v = [s]
        stack_i = [0]

        while stack_v:
            v = stack_v[-1]
            i = stack_i[-1]

            if i < len(graph[v]):
                stack_i[-1] = i + 1
                to = graph[v][i]
                if ord_[to] == -1:
                    ord_[to] = low[to] = now_ord
                    now_ord += 1
                    visited.append(to)
                    stack_v.append(to)
                    stack_i.append(0)
                else:
                    if ord_[to] < low[v]:
                        low[v] = ord_[to]
            else:
                stack_v.pop()
                stack_i.pop()
                if stack_v:
                    p = stack_v[-1]
                    if low[v] < low[p]:
                        low[p] = low[v]

                if low[v] == ord_[v]:
                    while True:
                        u = visited.pop()
                        ord_[u] = n
                        ids[u] = group_num
                        if u == v:
                            break
                    group_num += 1

    # トポロジカル順（上流 -> 下流）に並べ替えてグループ化
    groups: list[list[int]] = [[] for _ in range(group_num)]
    for i in range(n):
        comp_id = group_num - 1 - ids[i]
        groups[comp_id].append(i)

    return groups
```
基本的な使い方
```python
n, m = [int(_) for _ in input().split()]
graph: list[list[int]] = [[] for _ in range(n)]
for _ in range(m):
    u, v = map(int, input().split())
    graph[u - 1].append(v - 1)

groups = scc(n, graph)

# groups の各要素 comp は 1つの強連結成分を表す頂点リスト
# comp[0] -> comp[1] -> ... の向きに辺が張られている（DAG順）
for comp in groups:
    print(len(comp), comp)
```
- SCCどうしのDAGも作りたい場合
以下のように成分 ID を割り当てる
```python
groups = scc(n, graph)
k = len(groups)

# 各頂点が何番目の強連結成分に属するか
comp_id = [0] * n
for idx, comp in enumerate(groups):
    for v in comp:
        comp_id[v] = idx

# 強連結成分を1頂点に潰した DAG（多重辺の除去付き）
dag: list[list[int]] = [[] for _ in range(k)]
for u in range(n):
    cu = comp_id[u]
    for v in graph[u]:
        cv = comp_id[v]
        if cu != cv:
            dag[cu].append(cv)

# 必要なら多重辺を重複排除
for idx in range(k):
    if len(dag[idx]) > 1:
        dag[idx] = sorted(list(set(dag[idx])))
```
# 数学・数え上げ
## ソート
```python
# ソート
w = [(1, 2), (2, 6), (3, 6), (4, 5), (5, 7)]
w.sort()
w.sort(key=lambda x: x[1], reverse=True) #2つ目の数で降順ソート
```
別のリストを連動させたい場合は一度上のようにtupleのlistにしてからソートするなど

- バブルソート
…swapし続けるやつ
転倒数回だけswapすると必ずソートできる（1回swapすると必ず1つ減るので）
転倒数は、最大で$O(n^2)$
whileだと転倒している場所を見つけるのに$O(n)$かかる
なので計算量は$O(n^3)$
とはいえ、1周するごとに1番後ろが確定するのでn周比較し続ければ十分。よって$O(n^2)$でできる

- 2つの値を比較する関数を指定
functools.cmp_to_keyはCodonでは使えないので、マージソートを温もりの手実装するかPyPyを使おう
```python
from functools import cmp_to_key

def cmp(x, y):  
	if x < y:  
		return -1 #xが先
	if x > y:  
		return 1 #yが先
	return 0 #等価

l.sort(key=cmp_to_key(cmp))
```
ちなみにx,yにはそれぞれlの1つの要素が来るので、2次元リスト的なやつとかまで割といい感じに処理できる

## エラトステネスの篩（素数列挙）、素因数分解

エラトステネスの篩→$O(n \log \log n)$
```python
# 素数判定/エラトステネスの篩
# 大きめの数を大量に素因数分解するならこれで事前計算
n_prime = 100
is_prime = [True] * (n_prime + 1)
is_prime[0] = False
is_prime[1] = False
for i in range(2, int(n_prime**0.5) + 1):
    if is_prime[i]:
        for j in range(i * 2, n_prime + 1, i):
            is_prime[j] = False

primes = [i for i, p in enumerate(is_prime) if p]


# 素因数分解 O(√n)​ 10^12以下ぐらいの数を数回ぐらいならこっち
def prime_factorize(n: int):
    pf = {}
    while n % 2 == 0:
        pf[2] = pf.get(2, 0) + 1
        n //= 2
    d = 3
    while d * d <= n:
        while n % d == 0:
            pf[d] = pf.get(d, 0) + 1
            n //= d
        d += 2
    if n > 1:
        pf[n] = 1
    return pf

print(prime_factorize(341555136))
```

```python
# 10^7以下ぐらいの数を大量に素因数分解する場合はこっち
# SPF: Smallest Prime Factor (0 ~ n がもつ最小の素因数をすべて事前計算) O(NloglogN)
def make_spf(n: int) -> list[int]:
    spf = [0] * (n + 1)
    if n >= 1:spf[1] = 1
    for p in range(2, n + 1):
        if spf[p] != 0:continue
        spf[p] = p
        if p * p <= n:
            for x in range(p * p, n + 1, p):
                if spf[x] == 0:spf[x] = p
    return spf
# O(logN)
def prime_factorize(m: int, spf: list[int]):
    pf = {}  # Dict[int, int]
    temp = m
    while temp > 1:
        p = spf[temp]
        pf[p] = pf.get(p, 0) + 1
        temp //= p
    return pf
```
- Miller–Rabin素数判定 + Brent版Pollard Rho
[Miller–Rabin素数判定 + Brent版Pollard Rho 素因数分解](https://zenn.dev/yuubinnkyoku/articles/miller-rabin)
小さい方の素因数を `p` とすると、平均 `O(√p)`
$10^{18}$ぐらいの馬鹿でかい数用
## 最大公約数（GCD）、itertools、Counter、n進数変換

Codonでは `math.gcd` が使えます（fractionsは非推奨）。
`itertools` もサポートされていますが、順列などは再帰関数やforループで書いても十分高速です。

```python
# GCD / LCM
import math
a, b = 12, 18
f = math.gcd(a, b)
f2 = (a * b) // f
print(f'{f} {f2}')
# 3つ以上もいける
f = math.gcd(a,b,c)
f = math.gcd(*l) #これはCodonだと使えないので2つずつforを回すなど
f = math.lcm(*l) #これも同様
def gcd4list(l):  
	g = 0
	for x in l:  
		g = math.gcd(g, x)  
	return g
def lcm4list(l):  
	res = 1  
	for x in l:  
		res = math.lcm(res, x)  
	return res
```

```python
# itertools (順列、組み合わせ、重複組み合わせ、直積、累積和)
# 中身tuple
# Codonのイテレータはリスト化しないといろいろバグりそうなのでlistにしておくと良い

# 同じ文字でも別物として扱うのでlist(sorted(set()))にすればユニークになる
from itertools import permutations
zyunretu=list(permutations(a)) #並べ替える
zyunretu2=list(permutations(a, 2)) #2つ選んで並べる

from itertools import combinations
kumiawase2=list(combinations(a, 2)) #2つ選ぶ

from itertools import combinations_with_replacement
tyouhuku_kumiawase2=list(combinations_with_replacement(a, 2)) #同じ文字の組み合わせありで2つ選ぶ

from itertools import product
tyokuseki=list(product([0, 1], repeat=3)) # [(0, 0, 0), (0, 0, 1), ..., (1, 1, 1)]

from itertools import accumulate
ruiseki=list(accumulate(l)) #累積和も一応できる ruiseki[0]は0ではなく、l[0]からはじまる


# Counter
from collections import Counter
vals = [2,2,2,3,4,3,1,2,1,3,1,2,1,2,2,1,2,1]
cnt = Counter(vals)
# most_common も使用可能
for k, v in cnt.most_common(3):
    print(f'{k}: {v}')
    
# n進数変換
def base_n(num: int, k: int) -> str:
    if num == 0: return '0'
    res = ''
    while num != 0:
        rem = num % abs(k)
        if k < 0:
            num = -(-num // k) # ceil division logic for negative base
        else:
            num //= k
        res += str(rem)
    return res[::-1]

bin(x) # 10進数 -> 2進数文字列  
int(s, 2) # 2進数文字列 -> 10進数
```
## modの割り算、modつきコンビネーション

- 割り算
割り算→逆元をかけるだけ
逆元が存在する必要十分条件は、`gcd(a,MOD)==1`
```python
#pow(y,-1,mod) Codonでは動かない
def modinv(a: int, m: int) -> int:
    a %= m
    x, y = a, m
    u, v = 1, 0
    while y:
        t = x // y
        x, y = y, x - t * y
        u, v = v, u - t * v
    if x != 1:
        raise ValueError("inverse does not exist")
    return (u % m + m) % m
```
modが素数で`y % MOD != 0`の時はこれでもいい(フェルマーの小定理)
```python
pow(a, MOD - 2, MOD)
```

また、mとyが正, $\frac{x}{y}\in\mathbb{Z}$であることが分かっている場合、
$$
\boxed{
\left(\frac{x}{y}\right)\bmod m
=
\frac{x\bmod(ym)}{y}
}
$$

- コンビネーション(二項係数)
`pow(n, r, mod) = nのr乗のmodで割った余り` は速い
$$
{}_n\mathrm{C}_r
\equiv
n!(r!)^{-1}\bigl((n-r)!\bigr)^{-1}
\pmod{10^9+7}
$$
を利用して、以下のようにO(MAX)+O(1)で計算できる

```python
MOD = 10**9 + 7

def inverse(n: int) -> int: #逆元
    return pow(n, MOD - 2, MOD)

MAX = 200000
fact = [1] * (MAX + 1)
inv = [1] * (MAX + 1)
for i in range(2, MAX + 1):
    fact[i] = (fact[i - 1] * i) % MOD

inv[MAX] = inverse(fact[MAX])
for i in range(MAX - 1, 1, -1):
    inv[i] = (inv[i + 1] * (i + 1)) % MOD

def nCr(n: int, r: int) -> int:
    if n < r or n < 0 or r < 0: return 0
    num = fact[n]
    den = (inv[r] * inv[n - r]) % MOD
    return (num * den) % MOD

print(nCr_mod(100000, 50000))
```
rが十分に小さく、繰り返し計算しない時はこれでO(min(r,n−r))
```python
MOD = 10**9 + 7

def nCr(n: int, r: int) -> int:
    if n < 0 or r < 0 or r > n:
        return 0
    r = min(r, n - r)
    numerator = 1
    denominator = 1
    for i in range(1, r + 1):
        numerator = numerator * (n - i + 1) % MOD
        denominator = denominator * i % MOD
    return numerator * pow(denominator, MOD - 2, MOD) % MOD

print(nCr(100000, 2))
```
$p$ が素数、$a$ は $p$ で割り切れない整数のとき、
$$
a^{p-1}\equiv 1 \pmod p  
$$
である。(フェルマーの小定理)
なので両辺を$a$で割るとモジュラ逆数は$a^{p-2} \pmod p$であり、これは$O(\log p)$で求められる。

また、$1^{-1},2^{-1},...,(a-1)^{-1} \pmod p$が求まっているとき、以下のようにして$a^{-1}$は$O(1)$で求められる。
$x\left\lfloor \frac{p}{x} \right\rfloor = p - p \% x$より
$$
\begin{aligned}
x\left\lfloor \frac{p}{x} \right\rfloor
&\equiv -p \% x \\[4pt]
x\left\lfloor \frac{p}{x} \right\rfloor x^{-1}(p \% x)^{-1}
&\equiv -p \% x \, x^{-1}(p \% x)^{-1} \\
&\equiv -x^{-1} \pmod p
\end{aligned}
$$
よって
$$
x^{-1}
\equiv
-
x\left\lfloor \frac{p}{x} \right\rfloor x^{-1}(p \% x)^{-1} \pmod p
$$
これはp%aがあれば$O(1)$で求めることができる。
## Floor Sum
このような形の総和を$O(\log \max(a,m))$で求める
$$  
\sum_{i=0}^{n-1}  
\left\lfloor\frac{ai+b}{m}\right\rfloor  
$$
これは直線 $y=\frac{ax+b}{m}$ の下側のx軸との間にある格子点を、x=0~n-1まで数えているのと同じ

$n\geq0$, $m\geq1$, $a,b\geq0$のもとで、
```python
def floor_sum(n: int, m: int, a: int, b: int) -> int:
    """
    sum(floor((a*i+b)/m) for i in range(n))

    n >= 0
    m >= 1
    a, b >= 0

    O(log(max(a, m)))
    """
    ans = 0

    while True:
        # aに含まれるmの倍数部分
        if a >= m:
            ans += n * (n - 1) // 2 * (a // m)
            a %= m

        # bに含まれるmの倍数部分
        if b >= m:
            ans += n * (b // m)
            b %= m

        # ここからは 0 <= a,b < m
        y_max = a * n + b

        if y_max < m:
            break

        # 残った格子領域を縦横入れ替えて数える
        n = y_max // m
        b = y_max % m
        a, m = m, a

    return ans
```
##  数え上げ
まずは判定するアルゴリズムを考える
# 累積和・動的計画法

## 累積和、動的計画法（DP）

Codonの真骨頂です。PythonだとTLEするような3重ループDPでも、CodonならC++同様に通ることが多いです。

```python
# 累積和
arr = list(range(1, 30))
cum = [0]
for x in arr:
    cum.append(cum[-1] + x)

# DP (ナップサック問題)
# 型を意識する: dpテーブルは int なのか float なのか統一しておくと良い
N_item = 6
W_limit = 8
weights = [2, 1, 3, 2, 1, 5]
values = [3, 2, 6, 1, 3, 85]

# Codonではリスト確保のコストが低いので、これでも十分高速
dp = [[0] * (W_limit + 1) for _ in range(N_item + 1)]

for i in range(N_item):
    for j in range(W_limit + 1):
        if j >= weights[i]:
            dp[i+1][j] = max(dp[i][j - weights[i]] + values[i], dp[i][j])
        else:
            dp[i+1][j] = dp[i][j]

print(dp[N_item][W_limit])
```
## メモ化再帰
- PyPy
```python
from functools import cache
import sys
sys.setrecursionlimit(10**6)

@cache
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

print(fib(10))
```
`@cache`は自動的に辞書にメモ化してくれるが、Codonでは使えない

- Codon
深さ制限がない
```python
memo: dict[tuple[int, int, int], int] = {}

def dp(a: int, b: int, t: int) -> int:
    key = (a, b, t)

    if key in memo:
        return memo[key]

    # 終了条件
    # if ...:
    #     return ...

    res = 0

    # 状態遷移
    # res += dp(...)

    memo[key] = res
    return res
```
## 累積min/max
右端・左端からの区間について、最小値・最大値を高速に取得できる。
任意の区間 `[l, r)` を指定することはできないのでスパーステーブルや値を更新したい場合はセグ木で代替できる。
前処理 $O(N)$、問い合わせ $O(1)$、空間計算量 $O(N)$
```python
class Acc:
    def __init__(self, a, f, unit):
        n = len(a)
        self.n = n
        self.left = [unit] * (n + 1)
        self.right = [unit] * (n + 1)
        for i in range(n):self.left[i + 1] = f(self.left[i], a[i])
        for i in range(n - 1, -1, -1):self.right[i] = f(a[i], self.right[i + 1])
    def __getitem__(self, s):
        if s.step is not None:raise ValueError("step is not supported")
        if s.start is None:
            r = self.n if s.stop is None else max(0, min(s.stop, self.n))
            return self.left[r]
        if s.stop is not None:raise ValueError("only [:r] or [l:] is supported")
        l = max(0, min(s.start, self.n))
        return self.right[l]


a = [3, 2, 5, 1, 4]

amin = Acc(a, min, 10**18)
amax = Acc(a, max, -(10**18))

print(amin[:3])  # 2
print(amin[2:])  # 1
print(amin[:])   # 1

print(amax[:3])  # 5
print(amax[2:])  # 5
print(amax[:])   # 5
```

`unit` は単位元。`min` なら十分大きな値、`max` なら十分小さな値を指定する。
`f` は結合律を満たす二項演算であればよく、`min`・`max` のほか、`math.gcd` なども利用できる。
## いもす法、2次元いもす法

区間加算を毎回全マスに反映するとTLEする場合、差分配列に端だけ記録して最後に累積和を取ります。

```python
# 1次元いもす: [l, r) に x を足す
n, q = map(int, input().split())
diff = [0] * (n + 1)
for _ in range(q):
    l, r, x = map(int, input().split())
    diff[l] += x
    diff[r] -= x

a = [0] * n
cur = 0
for i in range(n):
    cur += diff[i]
    a[i] = cur
```

```python
# 2次元いもす: [r1, r2) x [c1, c2) に x を足す
h, w, q = map(int, input().split())
diff = [[0] * (w + 1) for _ in range(h + 1)]
for _ in range(q):
    r1, c1, r2, c2, x = map(int, input().split())
    diff[r1][c1] += x
    diff[r2][c1] -= x
    diff[r1][c2] -= x
    diff[r2][c2] += x

for i in range(h):
    for j in range(w):
        diff[i][j + 1] += diff[i][j]
for j in range(w):
    for i in range(h):
        diff[i + 1][j] += diff[i][j]

ans = [[diff[i][j] for j in range(w)] for i in range(h)]
```
## 2次元累積和

$H\times W$ の二次元配列 `a` に対し、`s[i][j]` を左上からの長方形領域 $[0,i)\times[0,j)$ の総和とする。
$$
s[i+1][j+1]
=a[i][j]+s[i][j+1]+s[i+1][j]-s[i][j]
$$
これを使うと、$[r_1,r_2)\times[c_1,c_2)$ の総和は
$$
s[r_2][c_2]-s[r_1][c_2]-s[r_2][c_1]+s[r_1][c_1]
$$
で求められる。

```python
a = [
    [1, 2, 3],
    [4, 5, 6]
]

h, w = len(a), len(a[0])

s = [[0] * (w + 1) for _ in range(h + 1)]

for i in range(h):
    for j in range(w):
        s[i + 1][j + 1] = (
            a[i][j]
            + s[i][j + 1]
            + s[i + 1][j]
            - s[i][j]
        )

# [r1, r2) × [c1, c2)
def rect_sum(r1: int, c1: int, r2: int, c2: int) -> int:
    return (
        s[r2][c2]
        - s[r1][c2]
        - s[r2][c1]
        + s[r1][c1]
    )

print(rect_sum(0, 1, 2, 3))  # 16
```

## n次元累積和

2次元累積和をさらに一般化する。
$d$ 次元配列の各軸の長さを $n_1,n_2,\ldots,n_d$ とする。
全要素数は
$$
N=\prod_{k=1}^{d}n_k
$$

各軸について順番に累積和を取れば、$d$ 次元累積和を構築できる。
例えば3次元なら、まず第1軸方向に累積和を取り、その結果に対して第2軸、さらに第3軸方向に累積和を取ればよい。
**各軸の処理は独立しており、処理順序は問わない。**

- 包除原理による領域和の取得
1次元では、$[l,r)$ の和を求めるために
$$
S(r)-S(l)
$$
を計算する。
2次元では4項、3次元では8項の加減算が必要になる。

一般に$d$次元では、各軸について「右端」と「左端」の2通りを選び、$2^d$ 個の項を足し引きすればよい。

累積和を
$$
S(x_1,\ldots,x_d)
=
\sum_{0\le i_1<x_1}\cdots
\sum_{0\le i_d<x_d}
A(i_1,\ldots,i_d)
$$
と定義する。

領域 $[l_1,r_1)\times\cdots\times[l_d,r_d)$ の和は

$$
\boxed{
\sum_{\varepsilon\in\{0,1\}^d}
(-1)^{\sum_{k=1}^{d}\varepsilon_k}
S(x_1,\ldots,x_d)
}
$$
ただし、
$$
x_k=
\begin{cases}
r_k & (\varepsilon_k=0)\\
l_k & (\varepsilon_k=1)
\end{cases}
$$
である。
つまり、左端を選んだ軸の数が偶数なら加算、奇数なら減算する。

- 実装
多次元配列を1次元配列に平坦化して保持する。
各軸の長さを `shape` に指定することで、次元数を変えずに同じ実装を利用できる。
余分な境界領域を確保せず、元の配列と同じ要素数で累積和を保持する。

```python
class PrefixSumND:
    def __init__(self, a: list[int], shape: list[int]):
        self.d = len(shape)

        # 各軸のストライド
        self.strides = [1] * self.d
        for k in range(self.d - 2, -1, -1):
            self.strides[k] = self.strides[k + 1] * shape[k + 1]

        # 元の配列をコピー
        self.data = a[:]

        # 各軸に沿って累積和を取る
        for axis in range(self.d):
            step = self.strides[axis]
            width = shape[axis]

            for idx in range(len(a)):
                if (idx // step) % width != 0:
                    self.data[idx] += self.data[idx - step]

    # 各軸の半開区間 [l[i], r[i]) の直積
    def sum(self, l: list[int], r: list[int]) -> int:
        corners = [(0, 1)]

        for axis in range(self.d):
            if l[axis] == r[axis]:
                return 0

            step = self.strides[axis]
            nxt = []

            for idx, sign in corners:
                # 右端を選ぶ
                if r[axis] > 0:
                    nxt.append((
                        idx + (r[axis] - 1) * step,
                        sign
                    ))

                # 左端を選ぶ（符号反転）
                if l[axis] > 0:
                    nxt.append((
                        idx + (l[axis] - 1) * step,
                        -sign
                    ))

            corners = nxt

        ans = 0
        for idx, sign in corners:
            ans += sign * self.data[idx]

        return ans
```

`a` は最後の軸が最も速く変化する順序で平坦化した配列とする。

`shape` の各要素は正であり、その積が `len(a)` に一致することを前提とする。また、問い合わせは各軸で $0\le l_i\le r_i\le n_i$ を満たすものとする。

内部では各座標を含む累積和を保持しているため、問い合わせ時には各端点から1を引く。負の添字になる項は0として扱い、列挙しない。

**使用例**

```python
# 2次元
# [[1, 2, 3],
#  [4, 5, 6]]

ps = PrefixSumND([1, 2, 3, 4, 5, 6], [2, 3])

print(ps.sum([0, 1], [2, 3]))  # 16


# 3次元 (2×2×2)
ps3 = PrefixSumND(list(range(1, 9)), [2, 2, 2])

print(ps3.sum([0, 0, 1], [2, 2, 2]))  # 20
```

| 操作 | 計算量 |
|---|---|
| 構築 | $O(dN)$ |
| 領域和取得 | $O(2^d)$ |
| 累積和配列 | $O(N)$ |
| 軸情報 | $O(d)$ |
| 問い合わせ時の一時領域 | $O(2^d)$ |

次元数が増えると問い合わせの計算量は指数的に増加するが、競技プログラミングで扱う2〜4次元程度なら十分実用的。

なお、**次元数が固定されている場合は、専用の多次元配列を使った実装のほうが単純で高速になることも多い。**

また、累積和は構築後の値の変更には適していない。更新を伴う場合はBITやセグメント木などを検討する。

## 最長増加部分列（LIS）

DPで解ける
```python
from bisect import bisect_left

def length_of_lis(nums: list[int]) -> int:
    # 増加部分列の末尾の値を保持するリスト
    # tails[i] は、長さ i+1 の増加部分列の中で最小の末尾の値
    tails = []

    for x in nums:
        # x を挿入できる場所（x以上の最初の要素の位置）を探す
        idx = bisect_left(tails, x)

        if idx < len(tails):
            # 既存の値をより小さい値 x に更新することで、
            # 将来より長い列を作れる可能性を高める
            tails[idx] = x
        else:
            # x がこれまでのどの末尾よりも大きい場合、列を延長できる
            tails.append(x)

    return len(tails)

def main():
    # テストデータ
    nums = [10, 9, 2, 5, 3, 7, 101, 18]
    
    result = length_of_lis(nums)
    print(f"配列: {nums}")
    print(f"最長増加部分列の長さ: {result}")

if __name__ == "__main__":
    main()
```
## 最長共通部分列（LCS）
2つの文字列に共通する部分列のうち、最も長いものを求める
`dp[i][j]`=`s`の先頭`i`文字と`t`の先頭`j`文字でできるLCSの長さ
として遷移し、復元すると解ける

$dp[0][j] = dp[i][0] = 0$で、
 `s[i-1]` と `t[j-1]`が一致する場合 → $dp[i][j] = dp[i-1][j-1]+1$
一致しない場合 → $dp[i][j] = \max(dp[i-1][j],dp[i][j-1])$
と遷移する

復元は、`i=len(s)`,`j=len(t)`から始めて
- $dp[i-1][j]=dp[i][j]$ なら、`s[i-1]` を使わなくても同じ長さを達成できるので、$i$ を1減らす。
- $dp[i][j-1]=dp[i][j]$ なら、`t[j-1]` を使わなくても同じ長さを達成できるので、$j$ を1減らす。
- どちらでもなければ、`s[i-1]` と `t[j-1]` が一致しているはずなので、その文字を答えに追加して斜め左上へ移動する。
```python
s = input()
t = input()
n = len(s)
m = len(t)

dp = [[0]*(m+1) for _ in range(n+1)]

# LCSの長さを求める
for i in range(1, n+1):
    for j in range(1, m+1):
        if s[i-1] == t[j-1]:
            dp[i][j] = dp[i-1][j-1]+1
        else:
            dp[i][j] = max(dp[i-1][j], dp[i][j-1])

# LCSを復元する
i, j = n, m
ans = []

while i > 0 and j > 0:
    if dp[i-1][j] == dp[i][j]:
        i -= 1
    elif dp[i][j-1] == dp[i][j]:
        j -= 1
    else:
        ans.append(s[i-1])
        i -= 1
        j -= 1

ans.reverse()
print("".join(ans))
```
# データ構造・文字列
## BIT（Fenwick Tree）、転倒数
- BIT: Binary Indexed Tree
あとから値を変更するのが$O(\log N)$で速い累積和
区間和取得はその代わりに$O(\log N)$になる
転倒数や座標圧縮と組み合わせた個数管理などにも利用できる
```python
class BIT:
    n: int
    data: list[int]
    def __init__(self, n: int):
        self.n = n
        self.data = [0] * (n + 1)
    def add(self, i: int, x: int):
        i += 1
        while i <= self.n:
            self.data[i] += x
            i += i & -i
    def prefix_sum(self, r: int) -> int:
        s = 0
        while r > 0:
            s += self.data[r]
            r -= r & -r
        return s
    def sum(self, l: int, r: int) -> int:
        return self.prefix_sum(r) - self.prefix_sum(l)
```
`add(i, x)`：`a[i]` に `x` を加算する
`prefix_sum(r)`：`a[0:r]` の和を求める
`sum(l, r)`：`a[l:r]` の和を求める
```python
a = [3, 1, 4, 1, 5]
bit = BIT(len(a))

# 初期値を設定 O(N log N)
for i, x in enumerate(a):
    bit.add(i, x)

print(bit.sum(1, 4))     # 6 (1+4+1)
print(bit.prefix_sum(3)) # 8 (3+1+4)

bit.add(2, 10)          # a[2] += 10
print(bit.sum(1, 4))    # 16

i & -i  # 最下位の1だけを取り出す
```
更新時には `i += i & -i`、累積和取得時には `i -= i & -i` とすることで、必要な区間だけをたどれる。
各操作の計算量は $O(\log N)$、空間計算量は $O(N)$

- 転倒数
BITでO(logN)で求められる
BITに各値が何回出現したかを記録し、それまでに現れた$A_i$以下の要素数を引いていく
座標圧縮の$O(N\log N)$がボトルネック 
```python
def inversion_count(a: list[int]) -> int:
    # 座標圧縮
    vals = sorted(set(a))
    rank = {x: i for i, x in enumerate(vals)}

    bit = BIT(len(vals))
    ans = 0

    for i, x in enumerate(a):
        p = rank[x]

        # 既に登場した要素のうち、xより大きいもの
        ans += i - bit.prefix_sum(p + 1)

        # xが1個登場したことを記録
        bit.add(p, 1)

    return ans


print(inversion_count([3, 1, 4, 1, 5]))  # 3
print(inversion_count([5, 4, 3, 2, 1]))  # 10
print(inversion_count([1, 1, 1]))        # 0
```
ちなみにマージソートでもできる
## Mo法（Mo's algorithm）
「区間に関する複雑な質問が大量にあって、区間を1要素ずつ伸縮させると楽」な問題(具体的には出現回数に関係するもの)に使う
配列の変更がなく、すべてのクエリを先に読み込める場合（オフライン）である必要がある

> [!仕組み]
> 
> 例えば、配列の区間 `[l, r)` に対して「異なる値が何種類あるか」を何度も求めたいとする。
> 各クエリで区間全体を調べると、計算量は $O(NQ)$ になる。
> しかし、直前に調べた区間を保持しておけば、左右の端を動かすだけで次の区間に移れる。
> 例えば、`[1, 5)` → `[2, 6)`は
> - 左端の要素を1つ削除
> - 右端の要素を1つ追加
> 
> だけで次の区間の状態を作れる。
> 問題は、クエリの順番によっては左右の端が大きく移動してしまうこと。
> 
> そこで、左端を幅 $B\approx\sqrt N$ のブロックに分割し、以下の順番でクエリを処理する。
> 
> 1. 左端が属するブロックの昇順
> 2. 同じブロック内では右端の昇順
> 3. ただし、奇数番目のブロックでは右端の降順にする（蛇行順）
> これにより、端の移動回数を抑えられる。

区間に要素を1つ追加・削除する操作が $O(1)$ なら、$O((N+Q)N+Qlog⁡Q)$ で全クエリを処理できる。
- $O(Q\log Q)$：クエリの並べ替え
- $O((N+Q)\sqrt N)$：区間の移動
空間計算量は、以下の実装では $O(N+Q)$

- 実装例（区間内のユニークな値の個数を数えたい場合）
実はクエリを右端で並べ替えてBITを使えば $O((N+Q)\log N)$ で求められる
`add(i)` で要素を追加し、`remove(i)` で要素を削除する
```python
class MoDistinct:
    def __init__(self, a: list[int]):
        # 座標圧縮
        vals = sorted(set(a))
        rank = {x: i for i, x in enumerate(vals)}
        self.a = [rank[x] for x in a]

        self.cnt = [0] * len(vals)
        self.distinct = 0

    def add(self, i: int):
        x = self.a[i]
        if self.cnt[x] == 0:
            self.distinct += 1
        self.cnt[x] += 1

    def remove(self, i: int):
        x = self.a[i]
        self.cnt[x] -= 1
        if self.cnt[x] == 0:
            self.distinct -= 1


def mo_distinct(
    a: list[int],
    queries: list[tuple[int, int]]
) -> list[int]:

    n = len(a)
    q = len(queries)
    if q == 0:
        return []

    block = max(1, int(n ** 0.5))

    # (ブロック番号, 右端, クエリ番号)
    order = []
    for i, (l, r) in enumerate(queries):
        b = l // block
        order.append((b, r if b % 2 == 0 else -r, i))

    order.sort()

    mo = MoDistinct(a)
    ans = [0] * q

    left, right = 0, 0

    for _, _, i in order:
        l, r = queries[i]

        while left > l:
            left -= 1
            mo.add(left)

        while right < r:
            mo.add(right)
            right += 1

        while left < l:
            mo.remove(left)
            left += 1

        while right > r:
            right -= 1
            mo.remove(right)

        ans[i] = mo.distinct

    return ans
```

使用例：
```python
a = [3, 1, 4, 1, 5]

queries = [
    (0, 5),
    (1, 4),
    (2, 3),
    (2, 2)
]

print(mo_distinct(a, queries))
# [4, 2, 1, 0]
```

`MoDistinct` の `add`、`remove` と保持する答えを書き換えることで、別の種類の区間クエリにも応用できる。
クエリを事前に並べ替える必要があるので、入力された順に即座に答えを返す用途には向かない。    
 配列の更新を含む問題の場合は、時間方向も管理する拡張版があるのでそれを使う。
## ランレングス圧縮（RLE）

連続する同じ文字・同じ大小関係・同じ状態をまとめる手法です。`<<<>>>` のような符号列、`00011100` のような文字列、連続区間ごとの処理でよく使います。

- 文字列の圧縮
```python
def rle(s):
    n = len(s)
    res = []
    l = 0
    while l < n:
        r = l + 1
        while r < n and s[l] == s[r]:
            r += 1
        res.append((s[l], r - l))
        l = r
    return res
```
## Manacher（回文判定）
文字列中の各位置を中心とする最長回文をそれぞれ求める $O(N)$
- `odd[i]`：`s[i]` を中心とする回文の個数、最長の半径(中心も含む)
長さは `2 * odd[i] - 1`
- `even[i]`：`s[i-1]` と `s[i]` を中心とする回文の個数、最長の半径(中心も含む)
長さは `2 * even[i]`
```python
def manacher(s: str) -> tuple[list[int], list[int]]:
    n = len(s)
    odd = [0] * n
    left = 0
    right = -1
    for i in range(n):
        radius = 1
        if i <= right:
            mirror = left + right - i
            radius = min(odd[mirror], right - i + 1)
        while (
            i - radius >= 0
            and i + radius < n
            and s[i - radius] == s[i + radius]
        ):
            radius += 1
        odd[i] = radius
        if i + radius - 1 > right:
            left = i - radius + 1
            right = i + radius - 1

    even = [0] * n
    left = 0
    right = -1
    for i in range(n):
        radius = 0
        if i <= right:
            mirror = left + right - i + 1
            radius = min(even[mirror], right - i + 1)
        while (
            i - radius - 1 >= 0
            and i + radius < n
            and s[i - radius - 1] == s[i + radius]
        ):
            radius += 1
        even[i] = radius
        if i + radius - 1 > right:
            left = i - radius
            right = i + radius - 1

    return odd, even
```

- 区間が回文か判定
 `s[l:r]` が回文かを $O(1)$ で判定
```python
def is_palindrome(l: int, r: int, odd: list[int], even: list[int]) -> bool:
    length = r - l
    if length == 0:
        return True
    center = (l + r) // 2

    if length % 2 == 1: return odd[center] >= length // 2 + 1 #長さが奇数のとき
    return even[center] >= length // 2 #長さが偶数のとき
```

- 回文になる部分文字列(連続する方)の個数
```python
palindrome_count = sum(odd) + sum(even)
```
## 優先度付きキュー（heapq）

`deque` は入れた順番、`heapq` は値の大小順で取り出すためのものです。最小値を何度も取り出す問題で使います。最大値を取りたいときは-1倍する。
pushもpopも$O(\log{N})$

```python
import heapq

pq = []
heapq.heappush(pq, 5)
heapq.heappush(pq, 2)
heapq.heappush(pq, 8)

print(heapq.heappop(pq)) # 2
pq[0] #削除したくない場合
# 0は最小値だがそこ以外はソートされていないので注意！

# 最大値を取りたい場合
max_pq = []
heapq.heappush(max_pq, -5)
heapq.heappush(max_pq, -2)
print(-heapq.heappop(max_pq)) # 5
```

削除クエリがあるとき、ヒープ内の任意要素削除は遅いです。削除済みフラグやCounterを別に持って、取り出すときに無効な要素を捨てる「遅延削除」を使います。

```python
from collections import Counter
import heapq

pq = []
deleted = Counter()

def push(x: int):
    heapq.heappush(pq, x)

def erase(x: int):
    deleted[x] += 1

def pop_min() -> int:
    while pq and deleted[pq[0]] > 0:
        deleted[pq[0]] -= 1
        heapq.heappop(pq)
    return heapq.heappop(pq)
```

## Next配列

文字列で「位置 `i` 以降に最初に出てくる文字 `c` の位置」を何度も聞きたいときに使います。部分列判定や、開始位置を全探索して次の文字へ飛ぶ問題で便利です。

```python
s = input()
n = len(s)
K = 26
INF = n
nxt = [[INF] * K for _ in range(n + 1)]

for c in range(K):
    nxt[n][c] = INF

for i in range(n - 1, -1, -1):
    for c in range(K):
        nxt[i][c] = nxt[i + 1][c]
    nxt[i][ord(s[i]) - 97] = i

# i以降の最初の'a'
pos = nxt[0][0]
```

## 括弧列、stack

括弧列判定…左から `(`→ +1、`)`→ -1 する。途中で負にならず最後が0ならOK
対応関係や削除処理が必要なら stack を使うと実装が楽

```python
s = input()
bal = 0
ok = True
for ch in s:
    if ch == "(":
        bal += 1
    else:
        bal -= 1
    if bal < 0:
        ok = False

print("Yes" if ok and bal == 0 else "No")
```

```python
# 対応する括弧の位置を取る
s = input()
stack = []
pairs = []
for i, ch in enumerate(s):
    if ch == "(":
        stack.append(i)
    elif ch == ")":
        if not stack:
            continue
        j = stack.pop()
        pairs.append((j, i))
```
## SortedSet

セグ木とは違い、挿入・削除できるが範囲の〇〇には弱い
長いので
SortedSet(Codon) Code
↑Ctrl押しながらでプレビュー、コピーできる

ほとんどの操作が $O(\sqrt N)$ である

```python
s = SortedSet(a=[]) # つくる,ソート済みならO(n)/されていなければO(n log n)

print( s.a ) #中身,listのlist(昇順に並んでいる)
len(s) # 長さ,O(1)

x in s # 所在判定,O(√n)
x not in s
for _ in s: # 走査,O(1)
for _ in reversed(s):

s.add(x) # 追加,O(√n),もうあればFalseを返す
s.discard(x) # 削除,O(√n),なければFalseを返す

# すべてO(√n),そんなものがなければNoneを返す
# Optional[int]みたいなよく分からない型で返ってくるのでint()推奨?
s.lt(x) # xより小さい最大
s.le(x) # x以下で最大
s.gt(x) # xより大きい最小 bisect_leftの要素の値
s.ge(x) # x以上で最小 bisect_rightの要素の値


s[i] # i番目、O(√n),√n番目以前だとさらに速い
s.pop(i)
s.index(x) # xより小さい要素の数,O(√n),bisect_leftと同じ
s.index_right(x) # x以下の要素の数,O(√n),bisect_rightと同じ

s == t # 同じ集合か,O(n)

s.count(x) # Multisetなら使える
```

```cardlink
url: https://github.com/tatyam-prime/SortedSet
title: "GitHub - tatyam-prime/SortedSet"
description: "Contribute to tatyam-prime/SortedSet development by creating an account on GitHub."
host: github.com
favicon: https://github.githubassets.com/favicons/favicon.svg
image: https://opengraph.githubassets.com/cb4ce75615ea41bd429793d7b9c326a4feaece26f4d3f74425a4578d531333b8/tatyam-prime/SortedSet
```
# ゲーム理論
二人零和有限確定完全情報ゲーム
- 後退解析
状態をノードとして有向グラフで表す(どちらの手番かも書き込む)
ある状態にあるとき、そこから出ている辺のうちどれかをプレイヤーが選択するとその先の状態に移動する
後ろから、「その手番の人にとって最適に行動したとき勝てるか負けるか」を書き込んでいく↔**相手の負け状態に1つでも行ければ勝ち、そうでなければ負け**
計算量はO(n+m)
- 手またはコンピュータで**実験して規則性を見つける**
  →証明する(任意のWinに相手のLoseが1つ以上存在する,Lose→Loseはない)
	- Nim
	  山を1つ選び1つ以上の石を交互に取る、最後の石を取れば勝ち
	  全ての山の**xor**が0なら先手負けで1なら先手勝ち
- Grundy数
  SのGrundy数は、Sから行ける全ての状態のGrundy数の**mex**
  
# Codon固有の注意

## Codonでの注意

入力の型推論や `map` 周りで詰まる場合は、リスト内包表記に寄せると安定します。

```python
a, b = [int(x) for x in input().split()]
arr = [int(x) for x in input().split()]
grid = [[int(x) for x in input()] for _ in range(h)]
```

Codonでは再帰DFSが遅い・深さで落ちる場合があるので、基本はstackで書くと安全です。

```python
def dfs(start: int, graph: list[list[int]]) -> list[int]:
    n = len(graph)
    used = [0] * n
    stack = [start]
    used[start] = 1
    order = []
    while stack:
        u = stack.pop()
        order.append(u)
        for v in graph[u]:
            if not used[v]:
                used[v] = 1
                stack.append(v)
    return order
```

Pythonと違って、Codonでは負の値の `%` が負になることがあります。非負の剰余として使いたいときは補正します。

```python
def mod_norm(x: int, m: int) -> int:
    r = x % m
    if r < 0:
        r += m
    return r
```

Codonは現時点では完全なNumPy/SciPy互換ではありません。

Codonではlistがhashableなのでdictのkeyにできたりsetに入れられたりなどする

Codonでは0/1とFalse/Trueは別の型
Codonのintは $[-2^{63}, 2^{63})$でlong longと同じ ($2^{63} = 9223372036854775807 \simeq 9.22 \times 10^{18}$)

参考: 
```cardlink
url: https://ikatakos.com/pot/programming_algorithm/python_tips/codon
title: "Codon（AtCoder Language Update 2025 に際して）    [いかたこのたこつぼ]"
host: ikatakos.com
```
