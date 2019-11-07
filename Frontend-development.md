# Yarn & Lerna
* Yarn - npm을 대체하는 빠른 속도가 강점인 npm
* Yarn workspace
    * 여러 node 프로젝트를 하나의 workspace로 묶어서 
    * 하부 package에서 dependency를 추가하면 root 디렉토리의 nodemodules에 install되고 local npm처럼 import하면 된다.
* Lerna - 여러 package를 묶어서 하나의 project로 관리할수 있게 도와주는 tool
    * npm을 각 package별로 수행하고 package사이의 dependency를 link해서 관리해준다.
    * 각 package를 서로 link해서 참조할수 있게 한다.
