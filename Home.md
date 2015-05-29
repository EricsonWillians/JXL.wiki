# JXL Documentation

#### Keyword Tags

* JXL
* python

#### What's expected from you

* That you know how to program in the [Python Programming Language](http://python.org/).
* That you have at least some basic understanding of [XML](http://www.w3.org/XML/).
* And it's desirable that you also know how to program in the [Java Programming Language](http://www.oracle.com/technetwork/java/index-138747.html)
* Also, knowing [Jython](http://www.jython.org/) would be awesome.

###### Observations:

JXL is under development and at it's current state it's impossible to be used as a primary programming language (In case you know nothing about Computer Programming). So, if you don't know Python or Java or any programming language, you should probably get out and start learning them.

#### How?

Terminal command to run the XML file:

`java -jar jython.jar JXLInterpreter.py file.xml`

Where the file.xml is the path to your file, of course. The path is passed as a command-line argument to the JXLInterpreter.

#### Trivial Examples

JXL Hello World example (I'll include the version and encoding only on this one):

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- Example Program in the Java Extensible Language -->
<JXL>
	<main>
		<hello>Hello World as a Python Expression!</hello> <!-- hello stores string -->
		<var>sys.stdout.write(hello)</var> <!-- var stores None -->
	</main>
</JXL>
```

Python statements from inside the XML file using the python keyword tag:

```
<JXL>
	<main>
		<var>7</var>
		<python>x = 2 ; print(x * var)</python>
	</main>
</JXL>
```