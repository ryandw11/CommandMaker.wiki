The command api consists of many useful utilities.

```java
CommandAPI cmdAPI = new CommandAPI();

String s = cmdAPI.phaseArgs(String input, String[] arguments); // Replaces {arg1}, {arg2}, etc. with their proper values.
int i = cmdAPI.getArgsNumber(String input); // Grabs the number argument that is used.
cmdAPI.registerElement(String name, Element e); // Register the element in the onEnable. (The name is what is used in the config).
```