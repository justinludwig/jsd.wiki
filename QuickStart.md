Quick Start
===========

To get started with JSD, you need two things:

1. a [Git](https://git-scm.com/) client
2. a [Java](http://java.sun.com/) runtime (jre)

Once you have those things installed, follow these steps to get up and running:

**1.** Create a new folder for JSD somewhere on your local machine:

```
$ mkdir jsd
$ cd jsd
```

**2.** Checkout the JSD source from git to that folder:

```
$ git clone https://github.com/justinludwig/jsd.git .
```

**3.** Run JSD on the sample "test" project, and output it to a new "out" folder:

```
$ ./bin/rhino.sh test out
```

This will parse the javadoc-style comments from the .js files in the "test" folder, and create api documentation for those comments in the "out" folder. To generate the docs for you own project substitute the path to your project ("/path/to/my/project") for "test", and the path of the folder where you want to output the docs ("/path/to/my/docs") for "out").

There isn't a .bat file for running rhino yet, so if you're using windows, try something like this instead:

```
C:\jsd> java -cp lib/js.jar org.mozilla.javascript.tools.shell.Main src/rhino.js "test" "out"
```

**4.** View the documentation you just generated:

```
$ firefox out/index.html
```
