The _ET_ runtime library is not dependent on another runtime libraries.(such as C,..)


# Librarys

## Char
### char.upper()
_Argument(s)_ : 
1. input(char)

_Return_ : char

_Goal_ : can convert your character into uppercase letter.


-------------------------

### char.lower()
_Argument(s)_ : 
1. input(char)

_Return_ : char

_Goal_ : can convert your character into lowercase letter.


-------------------------

### char.equal()
_Argument(s)_ : 
1. first-input(char)
2. second-input(char)

_Return_ : bool

_Goal_ : Examines the two-character equality.

-------------------------


### char.compare()
_Argument(s)_ : 
1. first-input(char)
2. second-input(char)

_Return_ : int8

_Goal_ : Compare the two-character.


-------------------------

### char.repeat()
_Argument(s)_ : 
1. input(char)
2. time(usize)

_Return_ : char

_Goal_ : Repeat a character.



## String
### string.upper()
_Argument(s)_ : 
1. input(string)

_Return_ : string

_Goal_ : can convert your string into uppercase letters.


-------------------------

### string.lower()
_Argument(s)_ : 
1. input(string)

_Return_ : string

_Goal_ : can convert your string into lowercase letters.


-------------------------

### string.search()
_Argument(s)_ : 
1. input(string)
2. search(char)

_Return_ : bool

_Goal_ : Search a char in string.

---------------------


### string.searchs()
_Argument(s)_ : 
1. input(string)
2. search(string)

_Return_ : bool

_Goal_ : Search a string in string.

---------------------

### string.replace()
_Argument(s)_ : 
1. input(string)
2. search(char)
3. replace(char)

_Return_ : string

_Goal_ : Repeat a character to another character in a text.

---------------------


### string.replaces()
_Argument(s)_ : 
1. input(string)
2. search(string)
3. replace(string)

_Return_ : string

_Goal_ : Repeat a string to another string in a text.

---------------------


### string.equal()
_Argument(s)_ : 
1. first-input(string)
2. second-input(string)

_Return_ : bool

_Goal_ : Examines the two-string equality.

---------------------

### string.compare()
_Argument(s)_ : 
1. first-input(string)
2. second-input(string)

_Return_ : bool

_Goal_ : Compare the two-string.

----------------------------

### string.sub()
_Argument(s)_ : 
1. input(string)
2. from(int64)
3. to(int64)

_Return_ : string

_Goal_ : Getting a limited part of a text string.(begin from $from)

----------------------------
### string.limit()
_Argument(s)_ : 
1. input(string)
2. length(size)

_Return_ : string

_Goal_ : Getting a limited part of a text string.(begin from 0)

----------------------------


### string.length()
_Argument(s)_ : 
1. input(string)

_Return_ : usize

_Goal_ : Calculate the string length

-----------------------------

### string.lengths()
_Argument(s)_ : 
1. input(string)

_Return_ : usize

_Goal_ : Calculate the string length(support UTF-8 characters)

-----------------------------

### string.chars()
_Argument(s)_ : 
1. input(string)

_Return_ : char[]

_Goal_ : Convert string into characters array.




## Math

### math.sin()
### math.cos()
### math.tan()
### math.cot()

