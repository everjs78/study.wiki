# 뒤에 패턴이 일치 하는지 검사
* prev, next사이 일치를 함께 검사(단 \를 잘써야 한다)
```
- prev 검색
prev(?=next)
prev(?!next)
- next 검색
(?<=prev)next
(?<!prev)next
```
