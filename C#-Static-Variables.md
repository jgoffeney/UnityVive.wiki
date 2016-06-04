## Declaration

Declare a public accessible in your script file like:

```cs
public static int gameState;
```

## Accessing

Access the static variable from another script by using the class name (the script name). If the script holding the variable is _MainScript.cs_ then access the variable as:

```cs
int current gameState = MainScript.gameState;
```