# JXL Documentation

#### Keyword Tags
* JXL
* python

#### How?

Terminal command to run the XML file:

`java -jar jython.jar JXLInterpreter.py file.xml`

#### Examples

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