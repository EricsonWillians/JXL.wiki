# JXL Documentation

* [What's expected from you](https://github.com/EricsonWillians/JXL/wiki#whats-expected-from-you)
* [How?](https://github.com/EricsonWillians/JXL/wiki#how)
* [JXL Examples](https://github.com/EricsonWillians/JXL/wiki#jxl-examples)
* [Keyword XML Tags](https://github.com/EricsonWillians/JXL/wiki#keyword-xml-tags)

#### What's expected from you

* That you know how to program in the [Python Programming Language](http://python.org/).
* That you have at least some basic understanding of [XML](http://www.w3.org/XML/).
* That you have some skills with the [Java Programming Language](http://www.oracle.com/technetwork/java/index-138747.html).
* Also, knowing [Jython](http://www.jython.org/) would be awesome.

###### Observation:

JXL is heavily under development and at it's current state it's impossible to be used as a primary programming language (In case you know nothing about [Computer Programming](http://en.wikipedia.org/wiki/Computer_programming)). So, if you don't know Python or Java or any programming language, you're probably in the wrong place.

#### How?

You need to download the [Standalone Jython 2.7.0](http://www.jython.org/downloads.html) jar file and have java installed on your computer. After you have it, and you've downloaded JXLInterpreter.py, you can execute the xml files with the following command:

`java -jar jython.jar JXLInterpreter.py file.xml`

Where the file.xml is the path to your file, of course. The path is passed as a command-line argument to the JXLInterpreter. The jython.jar is the file present in this github, but in case you download the one from the jython.org instead, the command would be:

`java -jar jython-standalone-2.7.0.jar JXLInterpreter.py file.xml`

(Considering that you ARE in the dir that jython-standalone-2.7.0.jar and JXLInterpreter.py are, of course)

Soon I'll make it less painful to execute the xml files.

#### JXL Examples

**JXL Hello World! example:**

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- Example Program in the Java Extensible Language -->
<JXL>
	<main>
		<hello>"Hello World!"</hello> <!-- String object gets stored in hello -->
		<print>hello</print>
	</main>
</JXL>
```

###### Observation:

I'll include the version and encoding only on this one.

**JXL Hello World example as an obvious Python expression:**

```
<JXL>
	<main>
		<hello>"Hello World as a Python expression!"</hello> <!-- hello stores string -->
		<var>sys.stdout.write(hello)</var> <!-- var stores None -->
	</main>
</JXL>
```

**Normal expression:**

```
<JXL>
	<main>
		<example>(4 * 2) * 9</example>
		<print>example</print>
	</main>
</JXL>
```

**Python statements from inside the XML file using the python keyword tag:**

```
<JXL>
	<main>
		<var>7</var>
		<python>x = 2; print(x * var)</python>
	</main>
</JXL>
```

**Multi-line python statements:**

```
<JXL>
	<main>
		<python>x = 3; y = 5; print(x + y)</python>
		<python>x = 7; print(x * y)</python>
	</main>
</JXL>
```

###### Observation:

You can't split the code inside the python keyword tag in multiple lines because, if you want to do that, you should just close JXL and stick with pure Python.

**Python list tag assignment example:**

```
<JXL>
	<main>
		<l>[x for x in range(100)]</l> <!-- list object gets stored in l -->
		<print>l</print>
	</main>
</JXL>
```

**Bizarre Python List Comprehension example:**

```
<JXL>
	<main>
		<x>
		[
		x
		for
		x
		in
		range(10)
		]
		</x>
		<print>x</print>
	</main>
</JXL>
```

**Native Unicode support in tags:**

```
<JXL>
	<main>
		<çáà>u"Exemplo de Caractéres na minha Língua Portuguesa: çáà."</çáà>
		<print>çáà</print>
	</main>
</JXL>
```

**Multiple scopes:**

```
<JXL>
	<scope0>
		<x>3</x>
		<print>x</print>
	</scope0>
	<scope1>
		<x>8</x>
		<print>x</print>
	</scope1>
	<scope2>
		<x>5</x>
		<print>x</print>
	</scope2>
</JXL>
```

###### Observation:

For now, you can't access a variable inside another scope.

#### Keyword XML Tags

* JXL
* print
* python