## Third Person Character Setup

### Create the Input Actions

1. Right-click in the **Content Browser**
1. Choose `Input Action` from the `Input` category
1. Name the file `IA_Move`
1. Repeat twice to create the input actions `IA_Look`, and `IA_Jump`
1. Double-click on the `IA_Move` in the **Content Browser** to edit the Input Action
1. Set the **Value Type** under the **Action** category to `Axis2D (Vector2D)`
1. Save `CTRL+S` or use the save icon at the top-left, and close the Input Action editor window.
1. Do the same for `IA_Look` in the **Content Browser**

### Create the Input Mapping Context

1. Right-click in the **Content Browser**
1. Choose **Input Mapping Context** from the **Input** category
1. Name the file `IMC_Default`
1. Double-click on the `IMC_Default` in the **Content Browser** to edit the Input Mapping Context
1. Under the **Mappings** section of the **Mappings** category, change `None` to the `IA_Move` Input Action created earlier
1. Click the Plus icon to add another mapping to the **Mappings** category
1. Change the Input Action to `IA_Look`
1. Add the `IA_Jump` Input Action as a mapping as well

### Setup Input Mapping Context

In the editor for `IMC_Default` we need to configure the actual inputs that will trigger the Input Actions.

#### Keyboard Control Bindings

1. Add control bindings for `W`, `S`, `A`, `D`, `Up`, `Down`, `Left`, `Right`, to the `IA_Move` mapping
1. Add control bindings for `Mouse XY 2D-Axis` to the `IA_Look` mapping
1. Add control bindings for `Spacebar` to the `IA_Jump` mapping
1. Add `Swizzle Input Axis Values` modifier to the `W` and `Up` control bindings of the `IA_Move` mapping
1. Add `Swizzle Input Axis Values` modifier to the `S` and `Down` control bindings of the `IA_Move` mapping
1. Add `Negate` modifier to the `S` and `Down` control bindings of the `IA_Move` mapping
1. Add `Negate` modifier to the `A` and `Left` control bindings of the `IA_Move` mapping

#### Gamepad Control Bindings

> TODO: Add instructions for gamepad control bindings


### Create the Character Blueprint

1. Right-click in the Content Browser
1. Choose Blueprint Class
1. Choose Character as the parent class
1. Name the file `BP_ThirdPersonCharacter`

#### Add Input Mapping Context

1. Drag off the `Event BeginPlay` execution pin
1. Add a `Get Controller` node to the **Event Graph**
1. Drag off the `Return Value` output pin of the `Get Controller` node
1. Add a `Cast to PlayerController` node to the **Event Graph**
1. Drag off the `As Player Controller` output pin of the `Cast to PlayerController` node
1. Add a `Get Enhanced Input Local Player Subsystem` node to the **Event Graph**
1. Drag off the output pin of the `Enhanced Input Local Player Subsystem` node
1. Add an `Is Valid ?` node to the **Event Graph**
1. Drag off the output pin of the `Enhanced Input Local Player Subsystem` node
1. Add an `Add Mapping Context` node to the **Event Graph**
1. Connect the `Is Valid` execution pin of the `Is Valid ?` node to the `Add Mapping Context` node
1. Select the `IMC_Default` Mapping Context in the `Add Mapping Context` node

#### Add Look Controls

#### Add Movement Controls

#### Add Jumping Controls
