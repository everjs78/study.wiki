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