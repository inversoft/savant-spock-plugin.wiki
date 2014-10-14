# Spock Plugin

The Spock plugin allows you to execute Spock specifications.

**LATEST VERSION: 0.1.1**

## Loading the Plugin

Here is how you load this plugin:

```groovy
spock = loadPlugin(id: "org.savantbuild.plugin:spock:0.1.1")
```

## Executing Tests

This plugin provides a single method to run the tests. Here is an example of calling this method:

```groovy
spock.test()
```

Finally, you can run a single test(s) using the command-line **test** switch like this:

```bash
$ sb test --test=FooBarTest
$ sb test --test=FooBarTest --test=YetAnotherFooBarTest
```

