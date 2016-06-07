The Singleton pattern ensures a single instance of a class exists which is useful for management object to keep track of game state, score, etc.

# Declaration

Create a public static variable of the class type initialized to null.  This allows the public variables and functions of the class to be accessed by any other object script.  

```cs
public class MainGameScript : MonoBehaviour {

    //Make a singleton
    public static MainGameScript instance = null;
```

# Initialization and Management

Within _Awake()_ the singleton is initialized if it does not exist.  If the singleton is already initialized then destroy any extra versions of it. _DontDestroyOnLoad()_ keeps the object from being automatically destroyed when loading a new scene.  

```cs
void Awake() {

        if (instance == null) instance = this;  //Initialize singleton
        else if(instance != this) Destroy(this.gameObject);
        DontDestroyOnLoad(this.gameObject);
```

