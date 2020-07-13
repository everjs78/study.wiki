# vue router의 동작
* vue router사용시 URL을 바꾸게 됨 (/ -> /user 등으로). 엄격히 얘기하면 SPA가 아니게 됨
* 하지만 router link를 click하면 javascript로 vue route component를 갱신
    * 이건 SPA라고 볼수 있다
    * html link를 click하면 서버로 직접 요청 보냄
* url을 브라우저에 직접 입력 하거나 브라우저에서 reload하면 웹서버로 직접 해당 URL을 요청\
    * 웹서버 or backend에 해당 url을 처리하는 mapping이 있어야 함