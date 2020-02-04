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
    