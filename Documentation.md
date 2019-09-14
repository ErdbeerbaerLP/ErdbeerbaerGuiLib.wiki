### Installation
1. Add the Jitpack repository to your build.gradle
```gradle
repositories {
	maven { url 'https://jitpack.io' }
}
```
2. Add the library
```gradle
dependencies {
       deobfCompile 'com.github.ErdbeerbaerLP:ErdbeerbaerGuiLib:0.1.1'
}
```
3. Re-run `gradlew setupDecompWorkspace`
4. Depend on the mod
```java
@Mod(modid=YOURMODID, dependencies = "required-after-client:eguilib@0.1.1")
public class YourMod{
//YourCode
}
```

### Getting started
To create an GUI, your class must extend `BetterGuiScreen` and implement all methods
```java
public class ExampleGUI extends BetterGuiScreen{
    @Override
    public void buildGui() {
        
    }
    @Override
    public void updateGui() {

    }
    @Override
    public boolean doesGuiPauseGame() {
        return false;
    }
    @Override
    public boolean doesEscCloseGui() {
        return false;
    }
}
```
Now you can start adding components to it.

You can do it by creating fields for every component and **initialize it in buildGui()** (it **won´t** work in the constructor or in the field!)
```java
public class ExampleGUI extends BetterGuiScreen{
    private Label lbl;
    @Override
    public void buildGui() {
        lbl = new Label("This is an Example", 10, 50); //Creates an new label at the position x=10;y=50 with the Text "This is an Example"
        addComponent(lbl); //This actually adds the component to the GUI
    }
    @Override
    public void updateGui() {

    }
    @Override
    public boolean doesGuiPauseGame() {
        return false;
    }
    @Override
    public boolean doesEscCloseGui() {
        return false;
    }
}
```
You can also have the gui move the component automatically depending on your screen size. For that simply set the position of the component in updateGui()
```java
public class ExampleGUI extends BetterGuiScreen{
    private Label lbl;
    @Override
    public void buildGui() {
        lbl = new Label("This is an Example", 0,0);
        lbl.setCentered(); //Sets the Label to have its position centered
        addComponent(lbl);
    }
    @Override
    public void updateGui() {
        lbl.setPosition(width/2, 15); //Keeps the label in the center of the screen
    }
    @Override
    public boolean doesGuiPauseGame() {
        return false;
    }
    @Override
    public boolean doesEscCloseGui() {
        return false;
    }
}
```
If you need an custom constructor, add it like this
(**Note: You can´t use the fields in buildGui()**)
```java
public class ExampleGUI extends BetterGuiScreen{
    private final String example;
    private Label lbl;
    public ExampleGUI(String text){
       super(); //Required!
       this.example = text;
    }
    @Override
    public void buildGui() {
       lbl = new Label(0, 0);
       lbl.setCentered();
       addComponent(lbl);
    }
    @Override
    public void updateGui() {
       lbl.setText(this.example); //Set the text from the field
       lbl.setPosition(width/2, 15);
    }
    @Override
    public boolean doesGuiPauseGame() {
        return false;
    }
    @Override
    public boolean doesEscCloseGui() {
        return false;
    }
}
```
Now you can simply open it by using `Minecraft.getMinecraft().displayGuiScreen(new ExampleGUI("Example"));`


You can see an example [here](https://github.com/ErdbeerbaerLP/ErdbeerbaerGuiLib/blob/master/src/main/java/de/erdbeerbaerlp/guilib/ExampleGUI.java) (view it ingame by opening the config menu of this mod)