LIS (Longest Increasing Subsequence) 
---
해당 위키는 [백준 LIS 문제집](https://www.acmicpc.net/workbook/view/5079) 을 풀며 작성하였습니다.

해당 위키는 [자손](https://jason9319.tistory.com/113)님의 블로그를 적극 이용하였습니다.

# 풀이법
## Brute Force
입력값 하나에 대해서 이전 입력들을 모두 탐색하여 수열의 길이를 구하는 방법입니다.

<code>O(N<sup>2</sup>)</code> 의 시간 복잡도를 가집니다.

```c++
for (int i=1; i<=n; i++) {
    cin >> arr[i];
}

for (int i=1; i<=n; i++)
{
    for (int j=0; j<i; j++)
    {
        if (arr[j] < arr[i] && cnt[j] +1 > cnt[i])
        {
            cnt[i] = cnt[j] +1;
            prevIdx[i] = j;
        }
    }
}
```

prevIdx 를 이용해서 수열을 구할 수 있습니다.

```c++
int ansCnt = 0, ansIdx = -1;
for (int i=0; i<n; i++) {
    if (ansCnt < cnt[i]) {
        ansIdx = i;
        ansCnt = cnt[i];
    }
}

cout << ansCnt << '\n';

vector<int> answerVector;
while (ansIdx != prevIdx[ansIdx]) {
    answerVector.push_back(arr[ansIdx]);
    ansIdx = prevIdx[ansIdx];
}

cout << arr[ansIdx] << ' ';
while (false == answerVector.empty()) {
    cout << answerVector.back() << ' ';
    answerVector.pop_back();
}
```

## 이분 탐색
수열의 길이를 구할때 이용할 수 있는 방법입니다.

<code>O(NlogN)</code> 의 시간복잡도를 가집니다.
```c++
vt.push_back(-INF - 1);

for (int i=0; i<n; i++)
    cin >> arr[i];
    if (vt.back() < arr[i]) {
        vt.push_back(arr[i]);
    }
    else {
        *(lower_bound(vt.begin(), vt.end(), arr[i])) = arr[i];
    }
}
```

## 세그먼트 트리

