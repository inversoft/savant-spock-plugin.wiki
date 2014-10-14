# Spock Plugin

The Spock plugin allows you to execute Spock specifications.

**LATEST VERSION: 0.1.0**

## Loading the Plugin

Here is how you load this plugin:

```groovy
spock = loadPlugin(id: "org.savantbuild.plugin:spock:0.1.0")
```

## Executing Tests

This plugin provides a single method to run the tests. Here is an example of calling this method:

```groovy
spock.test()
```

Finally, you can run a single test using the command-line **test** switch like this:

```bash
$ sb test --test=FooBarTest
```