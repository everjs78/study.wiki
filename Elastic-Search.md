# 기본
* mapping 없을 때 동작
    * string type이면 모든 field가 term/keyword 두 개 생성. keyword는 256이상이면 truncate
    * number type은 long
        