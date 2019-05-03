# bash expression
* bash associative array(map)
    
~~~
$ declare -A MYMAP     # Create an associative array
$ MYMAP[foo]=bar       # Put a value into an associative array
$ echo ${MYMAP[foo]}   # Get a value out of an associative array
bar
$ echo MYMAP[foo]      # WRONG
MYMAP[foo]
$ echo $MYMAP[foo]     # WRONG
[foo]
~~~

# simple regular expression with variable
~~~ 
not regular expression pattern
${variable//pattern/replacement} 
~~~

~~~
regular expression
if [[ $bpname =~ "BP*" ]]; then
~~~

# if condition
~~~
if [ ! -e genesis -o ! -e genesis.json ];
~~~
# util
* json parser    
  * jq
    * 특정 필드는 jq .필드명 으로 출력가능하다    


