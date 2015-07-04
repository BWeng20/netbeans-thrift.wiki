Goal of this project is to support the "Thrift" IDL in Netbeans8.

Some things I want to archive:

* Easy navigation between services and different IDL files.
* Syntax highlighting and some (minor) code completion support.
* Graphical overview for dependencies between different IDL files.

***
What was done so far:

I started with an ANTLR grammar file that I found in [https://github.com/facebook/swift](https://github.com/facebook/swift).

Building lexers and parsers with ANTLR is really easy - but at some point you need to learn the dirty details so you can do what you need. I needed to change a lot to meet my requirements - but most time this was straightforward work.

Then I glued this together with the Netbeans API to get an plug-in.
In fact this was also really easy - thanks to the Tutorials from the Netbeans community.

So I see currently no reason why this project should NOT be finished :+1:
We will see... 