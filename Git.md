### branch 삭제

`git checkout topic/newsyncer`

`git checkout master`

`git branch -D topic/newsyncer`

`git push origin :topic/newsyncer`

### git에서 submodue  commit ID 확인

`git log --patch-with-stat aergo-protobuf`


### git에서 현재 branch를 임시로 복사해놓고 remote를 받아오고 싶을때
* 현재 branch에서 새로운 branch를 딴다.
* remote에서 branch를 checkout한다. 
* remote branch에 old branch내용을 cherry-pick한다. 

### remote branch가 꼬였을때 
git gc --prune=now 

git remote prune origin
