 [유튜브 Tutorial](https://www.youtube.com/watch?v=Ke90Tje7VS0)

# 요약
* event function 
     * this가 bind되어 있지 않다.
     * constructor에서 bind 
         > constructor() {
         >     this.handler = this.handler.bind(this);
         > }
     * arrow function 사용
         > handler = () => {} ;