## closure
* closure는 func.__closure__ 에 tuple로 저장

## class
* constructor (initializer)
<pre>class Employee(object):
    def __init__(self, first, last, pay):</pre>
* namespace
    * instance namespace -> class namespace -> super namespace
* class variable 은 모든 instance가 동일 값을 공유
    * class static과 동일