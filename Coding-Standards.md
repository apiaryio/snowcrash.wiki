# Snow Crash Coding Standards

## When in Rome, do as the Romans do

**Prime directive:** When uncertain, follow the conventions of the code around you. 

## C++ 

- **<http://www.gotw.ca/publications/c++cs.htm>**

	Seriously, **read at least the table of contents** – if you do not understand what it says **look up** the respective chapter. You are a C++ programmer, not that C with Classes Joe, right?

	**Read it twice.**

-	[**Bjarne Stroustrup: C++11 Style**](http://channel9.msdn.com/Events/GoingNative/GoingNative-2012/Keynote-Bjarne-Stroustrup-Cpp11-Style)

	Understand the style & concept of C++ (not only '11!). **A must watch, no excuses**.

## Style in Snow Crash
- soft tabs (spaces) 
- 4 spaces per tab
- `UpperCamelCase`
    - types (including class & structs)	`class Foo`
    - global function `void Foo()`
- `lowerCamelCase`
	- variables, instances `int foo`
	- class & struct methods `Foo::bar()`
- absolutely no [hungarian notation](http://en.wikipedia.org/wiki/Hungarian_notation)
- one space after a comma `foo(int a, char b)`
- one space parentheses and trailing braces `if (true) {}`

--- 

## Additional Read
- [Bjarne Stroustrup's C++ Style and Technique FAQ](http://www.stroustrup.com/bs_faq2.html)
- [C++11 Chart](http://oraclechang.files.wordpress.com/2013/05/c11-a-cheat-sheete28094alex-sinyakov.pdf)
- [Beautiful Native Libraries](http://lucumr.pocoo.org/2013/8/18/beautiful-native-libraries/)