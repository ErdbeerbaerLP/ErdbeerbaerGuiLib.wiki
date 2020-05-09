To add an Config GUI to the modlist, you let your Mod's main class implement IHasConfigGUI with the getConfigGUI method.

This is an working example of that:

```java
@Mod("mymodid")
public class MyModClass implements IHasConfigGUI{
    public MyModClass(){

    }
    @Override
    public Screen getConfigGUI(final Screen modList) {
        return new ExampleGUI(modList);
    }
}
```