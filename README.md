# Kruskal

早就忘干净的东西，混木一样无人在意

用途：最小生成树

实现（本质贪心）：
> 把所有边权从小到大进行排序，一次尝试加入；若加入这条边后不会成环那就加入该边，若成环则跳过该边，直到选够n-1条边为止。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#define int long long
using namespace std;

const int N = 1e5 + 10 ,M = 2e5+10 ,INF = 0x3f3f3f3f;

int n, m;
int p[N];

struct Edge
{
	int a, b, w;
	bool operator < (const Edge & W) const
	{
		return w < W.w;
	}
};
Edge edge[M];

int find(int x)
{
	if (p[x] != x)
		p[x] = find(p[x]);
	return p[x];
}

int kruskal()
{
	sort(edge, edge + m);
	for (int i = 1; i <= n; i++)
		p[i] = i;
	int res = 0;
	int cnt = 0;
	for (int i = 0; i < m; i++)
	{
		int a = edge[i].a;
		int b = edge[i].b;
		int w = edge[i].w;
		a = find(a);
		b = find(b);
		if (a != b)
		{
			p[a] = b;
			res += w;
			cnt++;
		}
	}
	if (cnt < n - 1)
		return INF;
	if (cnt < n - 1)
		return INF;
	return res;
}

int main()
{

	return 0;
}
```
