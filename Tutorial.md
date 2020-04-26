# Introduction to KDL
This tutorial is intended to give a basic overview of creating plugins and content for the Escape Velocity Nova. Ultimately the KDL tooling will be used for developing content for Kestrel, however given that Kestrel is not yet ready for such use cases, we'll be using EV Nova as our target.

KDL is unlike most plugin editors that have historically been encountered for the Escape Velocity games. It is a text based assembler, taking in _KDL Code_ and assembling it in to a plugin. This approach has a number of advantages to the older method of plugin development:

1. It is easier to divide up sections of your plugin into seperate files and directories.
2. You can use version control systems to manage changes to your code.
3. The workflow is flexible, adapting to how _you_ want to work.

This tutorial is going to assume you have already downloaded and installed KDL, and are comfortable using the command line.

---

## Hello, World
We'll start out with a fairly traditional example... _Hello, World_. This example will serve no real purpose other than to illustrate how we use KDL.

**Example 1:** hello.kdl

```kdl
` A simple Hello, World KDL script.
@out "Hello, World!";
```

This is probably about as simple of a script you can get in KDL, without just having an empty file. This example illustrates two seperate things in KDL, a comment and the `@out` directive.

First of all, comments in KDL are denoted by the backtick character and run from it until the end of the line. This is similar to how comments in many languages work.

The second thing to examine here is the concept of a _directive_. Directives are instructions to the KDL assembler itself to do something. They are always prefixed by the `@` character, and thus easily identifiable. These instructions might be to import the contents of another file as additional KDL code, or to define a new resource type. 

In this case the directive in use is `@out`. The `@out` directive is used to print a message to the assemblers standard output.

The final thing to note about KDL is that **all** commands must be terminated by a semi-colon `;`.

Let's try assembling this script. For this you will need to use your favorite/preferred terminal, and navigate to the directory in which you have saved the `hello.kdl` file.

**Example 1.1:** Assembling

```sh
$ kdl hello.kdl
Hello, World!
```

Enter in the command shown above, and you'll see the message "Hello, World!" printed out in the terminal. As KDL assembled the script, in encountered the `@out` directive and printed the message to its output.

Let's get on to something more interesting though!

## Creating Resources
So what we did before is useful for understanding how KDL is used, but no particularly useful for much else. 

So let's create a simple plugin!

We'll make a small plugin to add an additional character type to the game. Let's start by creating a new directory for our new plugin. I've created a directory at `~/Documents/AuroranPilot`.

As the name of the directory implies