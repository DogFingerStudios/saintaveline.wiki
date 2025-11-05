## Input Management

This documeent provides an overview of the input management system used in Saint Aveline.

This document is for developers adding new modules to the game where player input needs to be handled. This document will describe the architecture of the input management system, and a set of best practices for using it.

### Architecture

The singleton `InputManager` class is responsible for handling all player input in the game. It listens for input events from various sources (keyboard, mouse, gamepad) and dispatches them to the appropriate game systems.

#### Basic Pattern

Below, we will outline the steps to add input handling to a new module using this basic patter.

This example assumes that there is a inventory dialog (`InventoryUI`) that acts as a modal dialog.

<div style="border: 1px solid #36b; border-radius: 3px; background-color: #deebff; padding: 12px; margin: 16px 0;">
<div style="display: flex; align-items: flex-start;">
<div style="margin-right: 8px; color: #0052cc; font-weight: bold; font-size: 16px;">ℹ️</div>
<div style="color: #172b4d;">
A <i>modal dialog</i> is a dialog that requires the user to interact with it before they can return to the main game. While the dialog is open, all input is directed to the dialog, and not to the main game.
</div></div></div>


1. Defining a custom **input handler** in your component to process input events. This function is where you would call functions like `Input.GetKeyDown()`, `Input.GetButtonDown()`, etc. This function **should not** be a Unity function like `Update()`, instead it should be a new function. 

2. Register the function with the `InputManager` _singleton_ for a specific input state (e.g., gameplay, dialog, menu).

3. When the component is destroyed, reset the input state to the default state (usually the `Gameplay` state).

 Here is an example of how to implement this pattern in a a modal-dialog type of scenario:

```csharp
public class InventoryUI : MonoBehaviour
{
    private void ProcessInput(InputEvent inputEvent)
    {
        // 1. Define custom function as the input handler to process input events
    }

    void Awake()
    {
        // 2. Register input handler for the inventory dialog state
        InputManager.Instance.RegisterInputHandler(InputState.InventoryDlg, this.ProcessInput);
    }

    private void CloseDialog()
    {
        // Explicitly set the input state when closing the dialog
        InputManager.Instance.SetInputState(InputState.Gameplay);
    }
}
```

In the example above, the function `ProcessInput` is defined to handle input. In this function is typically where you would check for keyboard input (e.g. `Input.GetKeyDown(KeyCode.Escape)`) or handle mouse events (e.g. `Input.GetMouseButtonDown(0)`).

This function needs to be registered with `InputManager` with a specific input state, in this case `InputState.InventoryDlg`. This tells the `InputManager` to call this function when the game is in the inventory dialog state.

Finally, when the dialog is closed, the input state is explicitly set back to `InputState.Gameplay`. 

Now we have to modify

```csharp
public enum InputState
{
    Gameplay,
    InventoryDlg,
    // Other states...
}

public class InputManager : Singleton<InputManager>
{

}
```

####
