### **TypeError: 'int' object is not iterable**
list()는 인자로서 iterable(반복할 수 있는) 개체를 사용하여야 한다.<br>
`list(1)` **X** <br>
`a = 1 b = list(a)` **X** <br>
`[3]` **O** <br>
`[some_list[-1:]` **O** <br>