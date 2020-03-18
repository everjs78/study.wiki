# Type 
* byte - -128 ~ 127 
* char - 0 ~ 65535 
    * unicode (2byte) 를 나타냄
    * 1 byte는 ASCII code
         * c = 'A' or c = 65 or c = '/u0041' (16진수표현) 
    * UNICODE알아내기 
        * char c = 'a' ; int a = c ;
* short - 
    * 2byte 
    * -32768 ~ 32767 
* int
    * 4 byte (-2^31 ~ 2^31 -1)
    * Java기본 정수 type
    * 8진수 'o', 16진수 '0x'
* Long 
    * 8 byte (-2 ^ 63 ~ 2^63 -1)
    * 정수 뒤에 'L', 'l' 붙임 ex) 10L
* 실수
    * float (4 byte)
         * float var = 3.14F (반드시 F 필요)
    * double (8 byte)
        * Java의 기본 실수 type   
* Boolean
    * boolean (true/false)
# type 변환
* byte -> char 는 변환 불가
    * char는 양수만 가능 

##  String 
* 기본 type이 아닌 class
   * 참조변수 reference로 사용



