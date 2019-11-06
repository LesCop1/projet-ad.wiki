# Introduction
The Game System is implemented as a stack of `State` elements that is controlled by the `StateEngine`.
At launch, the first state to be initialized is the `MainMenuState`; other states are then added onto the stack depending on the user input (i.e the user clicks on a screen element, or presses a key). States can also be removed from the stack, making the program end when the last state is exited.

`ScreenState` is an extension of `State` which allows creation of GUI states : rendering GUI elements, dispatching mouse events to corresponding buttons...

# State Engine
The state engine can be accessed at any location in the project using 
```java
Game.instance().getStateEngine();
```

## Adding a state
```java
State myState = new MyState();
Game.instance().getStateEngine().pushState(myState);
```
Using the code above will add `myState` at the top of the stack.
This function fires an `StateEvent.Enter` event which may be cancelled. In that case, the state won't be added.

After being added, the state engine invokes the `State#onEnter()` function.

## Removing a state
Removing the current state on top of the stack is done using
```java
Game.instance().getStateEngine().popState();
```
A `StateEvent.Exit` event is fired, and the top state is removed from the stack unless the event has been cancelled.

In case the popped state was the last from the stack, making the latter empty, a `GameEvent.Exit` is fired, stopping the game.

## State ticks
At an average rate of 60 ticks/s, the game fires a `GameEvent.Tick` event that the state engine receives.
When ticking, the state engine will invoke the `State#update()` method on the top state on the stack, and then loops for each next state, calling `State#update()`, provided that the previous state's `State#update()` returns true.

![State stack diagram](https://i.postimg.cc/Qdzd4WnL/state-stack.png)

## State renderers
GUI States are rendered internally by adding a `ScreenStateRenderer` renderer registry entry in the `RenderManager`'s constructor :
```java
register(MyScreenState.class, new MyScreenStateRenderer(this));
```

# Creating a new state type
To create a new `State` subtype, create a new class extending it, with a constructor that calls super using a static name :
```java
public class MyState extends State {
    public MyState() {
        super("my_state"); //my_state is only used for identification purposes !
    }

    ...
}
```
Of course, don't forget to implement abstract methods from `State` : `State#onEnter()`, `State#onExit()`, `State#update()`, `State#shouldUpdateBelow()` and `State#shouldRenderBelow()`. You may leave the first three method's definitions empty if they don't do anything.

You can add as many constructor parameters as you want.

## Creating screen states
A `ScreenState` implementation is pretty much the same as `State`, except that you must implement an additional method `ScreenState#initGui()`.
This method will be called every time the GUI needs to be rebuilt, for instance, when the state is first initialized, or when the screen changes size. For every GUI element contained in the state, there must be a corresponding `ScreenState#addGuiElement()` for it to be updated (and therefore clickable), and rendered.

The following example shows a GUI initialization with two centered buttons :
```java
@Override
public void initGui() {
    int width = Window.getCurrentWindow().getWidth();
    int height = Window.getCurrentWindow().getHeight();

    int button1Id = 0;
    float buttonWidth = 500.0f;
    float buttonHeight = 100.0f;
    float buttonPosX = (width/2.0f);
    float button1PosY = (height/2.0f) - 100;
    GuiElement button1 = new Button(button1Id, buttonPosX, button1PosY, buttonWidth, buttonHeight, true, "Button 1")
        .setClickHandler((MouseEvent.Click event) -> ...); //Using this will define the button's click action

    int button2Id = 1; //must be unique inside the State
    float button2PosY = (height/2.0f) + 100;
    GuiElement button2 = new Button(button2Id, buttonPosX, button2PosY, buttonWidth, buttonHeight, true, "Button 2")
        .setHoverHandler((MouseEvent.Move event) -> ...) //Action when hovered
        .setScrollHandler((MouseEvent.Scroll event) -> ...) //Action when scrolled upon

    addGuiElement(button1);
    addGuiElement(button2);
}
```

### Change ScreenState background
If you would like to have a custom background, you can set the background like so :
```java
@Override
public void initGui() {
   setBackgroundTexture(new ResourceHandle<Texture>("myTexture.png"));

   ...add Gui elements...
}
```

## When should I instantiate my new state ?
Your state should be instantiated when you wish to enter it.
For example, when clicking a button, the transition would be made by using the given code in [adding a state](#adding-a-state) :
```java
GuiElement button = new Button(buttonId, buttonPosX, buttonPosY, buttonWidth, buttonHeight, "Button")
        .setClickHandler(e -> {
            State myState = new MyState();
            Game.instance().getStateEngine().pushState(myState);
        });
addGuiElement(button);
```