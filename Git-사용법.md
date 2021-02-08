# 존재하는 프로젝트를 github에 등록
* github에 repository 생성하기 
* 내 프로젝트 추가하기
~~~~
    > cd myproject
    > git init
    > git remote add origin  git@github.com:everjs78/[생성한리파지터리].git
    > git add *
    > git push origin master
      이것 대신 master를 git pull origin master 해야 하는 경우도 있음
    > git branch --set-upstream-to=origin/master master
    > git pull
~~~~
     
    