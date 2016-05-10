**Fenwick Tree** is a data structure that enables us to do following operations within `O(log N)`.

```
int sum(int n){
  int answer = 0;
  for(int i=n; i > 0; i-=&i&-i) answer += A[i];
  return answer;
}
```

