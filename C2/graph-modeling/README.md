# Graph Modeling (มองโจทย์ให้เป็นกราฟ)
**พื้นฐานที่ควรมี:** All basic graph algorithms

Author: Gan S.

## สารบัญ
  1. [โจทย์ตัวอย่าง](#โจทย์ตัวอย่าง)
  2. [ถ้าเปลี่ยนโจทย์นิดหน่อยล่ะ?](#ถ้าเปลี่ยนโจทย์นิดหน่อยล่ะ)
  3. [โจทย์ฝึกและแหล่งเรียนรู้เพิ่มเติม](#โจทย์ฝึกและแหล่งเรียนรู้เพิ่มเติม)

## โจทย์ตัวอย่าง

[ที่มา : OTOG - SociableKrypton16531](https://otog.in.th/api/problem/1242)

มีคำถามทั้งหมด $Q$ คำถาม โดยในคำถามที่ $i$ ต้องการเลือกจำนวนเต็มเริ่มต้น $X$ ใดๆ ก็ได้ซึ่ง $X \equiv S_i \pmod{M}$ แล้วเปลี่ยนให้กลายเป็นจำนวนเต็ม $Y$ ใดๆ ก็ได้ซึ่ง $Y \equiv T_i \pmod{M}$ คุณสามารถเปลี่ยนตัวเลขกี่ครั้งก็ได้ (รวมถึงไม่ทำเลย) โดยในแต่ละครั้งสามารถเลือกทำได้ $1$ วิธีจากต่อไปนี้:

- บวกด้วย $A$ (เสียค่าใช้จ่าย $C_1$)
- คูณด้วย $B$ (เสียค่าใช้จ่าย $C_2$)
- ลบด้วย $D$ (เสียค่าใช้จ่าย $C_3$)


จงหาค่าใช้จ่ายรวมที่น้อยที่สุดในการเลือก $X \equiv S_i \pmod{M},\, Y \equiv T_i \pmod{M}$ แล้วเปลี่ยน $X$ เป็น $Y$ สำหรับแต่ละคำถาม หากทำไม่ได้ให้ตอบ $-1$

**ข้อจำกัด**
- $1 \le M \le 3 \times 10^3$
- $1 \le A, B, D \le 10^5$
- $1 \le C_1, C_2, C_3 \le 10^5$
- $1 \le Q \le 2 \times 10^5$
- $\forall i \in \{1, \dots, Q\},\ 0 \le S_i, T_i < M$

ข้อมูลนำเข้า
```
8
2 3 4
3 1 2
6
2 6
0 4
4 2
1 7
3 4
5 5
```


ข้อมูลส่งออก
```
1
2
4
3
-1
0
```

คำอธิบายตัวอย่าง
1. $2 \times 3 = 6$ มีค่าใช้จ่ายรวม $1$
2. เลือก $X=8$ จะได้ $8 -4= 4$ มีค่าใช้จ่ายรวม $2$
3. $4 + 2 = 6 \text{ แล้ว } 6 \times 3 = 18$ ซึ่ง $18 \equiv 2 \pmod 8$ มีค่าใช้จ่ายรวม $3+1=4$
4. $1 \times 3 = 3 \text{ แล้ว } 3 - 4 = -1$ ซึ่ง $-1 \equiv 7 \pmod 8$ มีค่าใช้จ่ายรวม $1+2=3$
5. ไม่สามารถเลือก $X \equiv 3 \pmod{8}$ ใดๆ ที่สามารถเปลี่ยนไปจำนวนเต็ม $Y \equiv 4 \pmod{8}$ ได้
6. $S_6=T_6$ จึงมีค่าใช้จ่ายรวม $0$

> [!NOTE]
> ลองแก้โจทย์ปัญหานี้ด้วยตัวเองดูก่อน

### แนวคิด

สังเกตว่าถ้าไม่มี mod หรือการลบ ปัญหานี้จะเป็นปัญหา DP โดยตรง (DP = graph)

การเพิ่มอย่างใดอย่างหนึ่งจะเพิ่ม backedges ใน transition graph ของ DP

<table><tr><td><details><summary>Hint</summary>

ถ้าเรามี $X$ หรือ $X+M$ เป็นค่าเริ่มต้น แล้วเปลี่ยนด้วยวิธีเดียวกันทั้งคู่ เศษจากการหารด้วย $M$ จะต่างกันหรือไม่
</details></td></tr></table>

<table><tr><td><details><summary>Hint 2</summary>

สังเกตว่า transitions กลายเป็น edges และ modulus (states) กลายเป็น vertices ใน graph
</details></td></tr></table>

<table><tr><td><details><summary>Solution</summary>

เราก็จะเหลือปัญหา shortest path query ซึ่งเราสามารถ preprocess all-pair shortest path
</details></td></tr></table>

<table><tr><td><details><summary>ตัวอย่างโค้ด</summary>

```cpp
#include <bits/stdc++.h>
using namespace std;
#define i2 array<int, 2>

int m, a, b, c, x, y, z, g, q, s, t, dist[3005][3005];
priority_queue<i2, vector<i2>, greater<i2>> pq;

int main() {
  ios_base::sync_with_stdio(0); cin.tie(0);
  cin >> m >> a >> b >> c >> x >> y >> z >> q;
  a %= m, b %= m, c %= m;
  memset(dist, 0x3f, sizeof dist);
  for (int s = 0; s < m; s++) {
    auto di = dist[s];
    pq.push({di[s] = 0, s});
    while (!pq.empty()) {
      auto [d, u] = pq.top(); pq.pop();
      if (d > di[u]) continue;
      if (d+x < di[(u+a)%m]) pq.push({di[(u+a)%m] = d+x, (u+a)%m});
      if (d+y < di[(u*b)%m]) pq.push({di[(u*b)%m] = d+y, (u*b)%m});
      if (d+z < di[(u+m-c)%m]) pq.push({di[(u+m-c)%m] = d+z, (u+m-c)%m});
    }
  }
  for (int i = 0; i < m; i++) for (int j = 0; j < m; j++) if (dist[i][j] > 1e9) dist[i][j] = -1;
  while (q--) {
    cin >> s >> t;
    cout << dist[s%m][t%m] << '\n';
  }
}
```
ใช้ Time Complexity $O(M \log M)$ และ Space Complexity $O(M)$

</details></td></tr></table>

## ถ้าเปลี่ยนโจทย์นิดหน่อยล่ะ?

[ที่มา : Atcoder - arc084_b](https://atcoder.jp/contests/arc084/tasks/arc084_b)

จงหาค่าที่น้อยที่สุดที่เป็นไปได้ของผลรวมของหลักต่างๆ ฐานสิบของจำนวนที่เป็นพหุคูณบวกของ $K$

**ข้อจำกัด**
- $2 \leq K \leq 10^5$
- $K$ เป็นจำนวนเต็มบวก

| ข้อมูลนำเข้า | ข้อมูลส่งออก | คำอธิบาย |
| :--- | :--- | :--- |
| 6 | 3 | $12=6×2$ |
| 41 | 5 | $11111=41×271$ |
| 79992 | 36 |  |

> [!NOTE]
> ลองแก้โจทย์ปัญหานี้ด้วยตัวเองดูก่อน

### แนวคิด

เนื่องจากพหุคูณของ $K$ มีอยู่เป็นจำนวนอนันต์ เราจึงต้องหา state ที่ถูกจำกัดกว่านี้

เราสามารถใช้ state ใดเพื่อแทนสมบัติการหารลงตัวได้บ้าง

<table><tr><td><details><summary>Hint</summary>

สมมติว่าเรามีค่า $K$ และ $2K$ อยู่ เราต้องใช้ทั้งสองค่านี้หรือไม่ เพราะเหตุใด
</details></td></tr></table>
<table><tr><td><details><summary>Hint 2</summary>

ในทำนองเดียวกัน สมมติว่าเรามีค่า $K+x$ และ $2K+x$ เราต้องใช้ทั้งสองค่านี้หรือไม่ เพราะเหตุใด
</details></td></tr></table>
<table><tr><td><details><summary>Answer</summary>

เนื่องจากเงื่อนไขคือการหารด้วย $K$ ลงตัว สถานะเพียงอย่างเดียวที่เราจำเป็นต้องพิจารณาคือ $\{S, R\}$ โดยที่ $S$ คือผลรวมของหลักต่าง ๆ และ $R$ คือเศษที่ได้จากการหารจำนวนนั้นด้วย $K$

และสามารถลดปัญหาสู่การหาค่า $S$ ที่น้อยที่สุดที่เป็นไปได้สำหรับ $R = 0$
</details></td></tr></table>

เราจะวนซ้ำตัวเลขหรืออย่างน้อยก็วนซ้ำตัวเลขดั้งเดิมที่แสดงด้วย $R$ ได้อย่างไร?
<table><tr><td><details><summary>Hint</summary>

วิธีที่ดีที่สุดในการ transition ไปจำนวนมาก จาก จำนวนน้อยคืออะไร หากเราถูกจำกัดอยู่ที่ $K$ สถานะตามที่กล่าวไว้ข้างต้น?
</details></td></tr></table>
<table><tr><td><details><summary>Hint 2</summary>

เราจะสามารถหาค่า $S$ ที่เล็กที่สุดของ $R$ ได้หรือไม่ ถ้าเรามี $S$ ที่เล็กที่สุดของ $R-x$
</details></td></tr></table>
<table><tr><td><details><summary>Answer</summary>
เราสามารถวนซ้ำแต่ละหลักแทนที่จะวนซ้ำตัวเลขทั้งหมด

วิธีนี้ชี้ให้เห็นถึง shortest path โดยใช้เศษที่ได้จากการหารด้วย $K$ เป็น vertices

เราสามารถสร้าง edges ได้โดยการจับคู่ตัวเลขตั้งต้น (สมมติว่าเป็น $N$) เข้ากับเศษที่ได้จากการหารด้วย $K$ (เป็น $R$)

สังเกตว่าการเพิ่มหลัก $d$ จะเปลี่ยน:
- $S$ เป็น $S+d$
- $N$ เป็น $10N+d$
- ดังนั้น $R$ เป็น $(10R+d) \bmod K$

ดังนั้นสำหรับแต่ละหลัก $d$ จะมี edge จาก $R$ ไปยัง $(10R+d) \bmod K$ ที่มีน้ำหนัก $d$ 

เราเริ่มต้นจากตัวเลขไม่มีหลักใดๆ คำตอบคือระยะทางที่สั้นที่สุดไปยัง $R = 0$ โดยมีหลักที่ไม่ใช่ศูนย์อย่างน้อย 1 หลัก
</details></td></tr></table>


<table><tr><td><details><summary>ตัวอย่างโค้ด</summary>

```cpp
#include <bits/stdc++.h>
using namespace std;
using node = pair<int, int>;

int k, dist[100000];
priority_queue<node, vector<node>, greater<node>> pq;

int main() {
  cin >> k;
  memset(dist, 0x3f, sizeof dist);
  pq.push(node({0, 0}));
  while (!pq.empty()) {
    auto [d, u] = pq.top(); pq.pop();
    if (d > dist[u]) continue;
    for (int i = 0; i <= 9; i++) if (d != 0 || i != 0) {
      int dd = d + i, v = (10*u + i) % k;
      if (dd < dist[v]) pq.push({dist[v] = dd, v});
    }
  }
  cout << dist[0] << '\n';
}
```
ใช้ Time Complexity $O(K \log K)$ และ Space Complexity $O(K)$

สามารถปรับปรุง time complexity ให้เป็น $O(K)$ ได้เป็นแบบฝึกหัดสำหรับผู้อ่าน

</details></td></tr></table>

## โจทย์ฝึกและแหล่งเรียนรู้เพิ่มเติม

| ชื่อโจทย์ | เว็บ | ความยาก | แนะนำ | Hint |
| :---: | :---: | :---: | :---: | :---: |
| [GCD Sort of an Array](https://leetcode.com/problems/gcd-sort-of-an-array) | LeetCode | 2 | ⭐ |  |
| [เพนกิ้นเห็นหมี](https://otog.in.th/api/problem/1061) | OTOG | 3 | ⭐ |  |
| [Chemical table](https://codeforces.com/contest/1012/problem/B) | Codeforces | 4 |  |  |
| [The Door Problem](https://codeforces.com/contest/776/problem/D) | Codeforces | 4 |  |  |
| [Kuglarz](https://www.luogu.com.cn/problem/P5994) | Luogu | 4 |  |  |
| [Restore Array](https://oj.uz/problem/view/RMI19_restore) | oj.uz | 5 |  |  |
| [Bricks](https://codeforces.com/contest/1404/problem/E) | Codeforces | 6 |  |  |
