# Lua 문법
* linebreak는 효과가 없다. line사이 semicolon 필요
* string에는 임의의 byte를 넣을 수 있다.
* string to number
    * tonumber("abc")
    * tostring(10)
* array traverse
    ```
    for i,line in ipairs(a) do
      print(line)
    end
    ```
* equal 
   * ==
   * negation : ~=
* compare
   * 다른 두 타입을 비교하면 에러 발생
   * string 비교시 alphabetical order 
* logical operator
   * nil, false 이외에는 무조건 true
   * not nil , not false 는 true
* concatenation
   * "Hello " .. "World"
* Table
   * a = { 'a', 'b', 'c' } 
   * first element는 1 (0 아님)
   * empty table 
        * a = {} 
* Example - Linked List and print list
   ```
    list = nil
    for line in io.lines() do
      list = {next=list, value=line}
    end

    l = list
    while l do
      print(l.value)
      l = l.next
    end
   ```
* local, global variable
    * local x 
    * 명시적 block 생성
    ```
    do
       local a, b
    end
    ```        
* if 
    ```
    if op == "+" then
      r = a + b
    elseif op == "-" then
      r = a - b
    ...
    else
      error("invalid operation")
    end
    ```
* while
   ```
   while a[i] do
      print(a[i])
      i = i + 1
    end
   ```
* for 
   ```
   for var=from,to,step do
      something
    end
   ```
* function default argument
   ```
   function incCount (n)
      n = n or 1
      count = count + n
   end
   ```
* variable argment 
   * f(...) -> access arg
* unpack
   * unpack({ "a", "b", "c"}) -> "a", "b", "c" 개별 리턴
* named argument
   * {} 로 호출하고 function에 single argument(이름은 중요X) table을 사용해야함
   ```
    rename{old="temp.lua", new="temp1.lua"}
    function rename (arg)
      return os.rename(arg.old, arg.new)
    end
   ```
* reverse for
   ```
   for i=table.getn(stack)-1, 1, -1 do
        if string.len(stack[i]) > string.len(stack[i+1]) then
          break
        end
        stack[i] = stack[i] .. table.remove(stack)
      end
   ```
* object orient
    * ':' 사용시 self를 parameter로 기술하지 않아도 됨
    ```
    function Account:withdraw (v)
      self.balance = self.balance - v
    end
    ```
    * a:withdraw(100.00) - 메서드 call
* metatable
    * setmetatable()을 이용하여 operator 변경 가능 
    * +, -, <, [] 등에 대응
    * 모든 value가 동일 metatable을 이용하게 생성자에서 매번 set하게 해야함
* __index 
    * 존재하지 않는 field에 access시 call
    * a = var.field 경우 field가 var에 없으면 __index method를 호출
    * single inheritance역할을 할수 있음. 없는 field에 대해 상위를 호출하게 되므로