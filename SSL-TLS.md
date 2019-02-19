* 설명
  * Reference
   * [개요](https://www.ibm.com/support/knowledgecenter/ko/SSFKSJ_7.1.0/com.ibm.mq.doc/sy10660_.htm#sy10660___sy10660_6)
    * [인증 방법](https://www.ibm.com/support/knowledgecenter/ko/SSFKSJ_7.1.0/com.ibm.mq.doc/sy10670_.htm)

    * ![ssl/tls image](https://user-images.githubusercontent.com/30915084/52994297-6e13c080-345a-11e9-8042-0418a752fa04.png)
  * 개요
    * 인증서 인증
      * CA의 public key로 인증서 검증 - client는 서버인증서(certificate)를 서버측 CA의 public key로 검증. 서버는 반대
* 암호화 개념
  * RSA - 소인수 분해 어려움 기반(https://www.slideshare.net/ssuser800974/ss-76664853)
  * 공개키 암호화 - public key로 암호화하면 private key로 복호화 해서 사용
    * RSA는 가능. DSA는 불가
  * 개인키 암호화
    * 전자서명에 해당
    * 반대로 private key로 암호화 하면 public key로 복호화 가능
    * private key로 암호화 하면 public key로 검증 가능. 부인 방지(non repudiation) 기능.
    * DSA는 전자서명만 가능


      

