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

1. Add an `IA_look` **Enhanced Action Event** node to the **Event Graph**
1. Split the `Action Value` struct pin of the `IA_Look` event node
1. Drag off the `Triggered` execution pin of the `IA_Look` event node
1. Add an `Add Controller Yaw Input` node to the **Event Graph**
1. Connect the `Action Value X` pin of the `IA_Look` event node to the `Val` pin of the `Add Controller Yaw Input` node
1. Drag off the execution pin of the `Add Controller Yaw Input` node
1. Add an`Add Controller Pitch Input` node to the **Event Graph**
1. Connect the `Action Value Y` pin of the `IA_Look` event node to the `Val` pin of the `Add Controller Pitch Input` node 

#### Add Movement Controls

1. Add an `IA_Move` **Enhanced Action Event** node to the **Event Graph**
1. Drag off the `Triggered` execution pin of the `IA_Move` event node
1. Add an `Add Movement Input` node to the **Event Graph**
1. Split the `Action Value` pin of the `IA_Move` event node
1. Connect the `Action Value X` pin to the `Scale Value` of the `Add Movement` node
1. Add a `Get Control Rotation` node to the **Event Graph**
1. Split the `Return Value` Rotator struct pin of the `Get Control Rotation` node
1. Add a `Get Right Vector` node to the **Event Graph**
1. Split the `In Rot` struct pin of the `Get Right Vector` node
1. Connect the `Return Value X (Roll)` pin of the `Get Control Rotation` node to the `In Rot X (Roll)` pin of the `Get Right Vector` node
1. Connect the `Return Value Z (Yaw)` pin of the `Get Control Rotation` node to the `In Rot Z (Yaw)` pin of the `Get Right Vector` node
1. Connect the `Return Value` pin of the `Get Right Vector` node to the `World Direction` input pin of the `Add Movement Input` node
1. Drag off the execution pin of the `Add Movement Input` node
1. Add another `Add Movement Input` node to the **Event Graph**
1. Connect the `Action Value Y` pin of the `IA_Move` event node to the `Scale Value` of the second `Add Movement` node
1. Add another `Get Control Rotation` node to the **Event Graph**
1. Split the `Return Value` Rotator struct pin of the second `Get Control Rotation` node
1. Add a `Get Forward Vector` node to the **Event Graph**
1. Split the `In Rot` struct pin of the `Get Forward Vector` node
1. Connect the `Return Value Z (Yaw)` pin of the `Get Control Rotation` node to the `In Rot Z (Yaw)` pin of the `Get Forward Vector` node
1. Connect the `Return Value` pin of the `Get Forward Vector` node to the `World Direction` input pin of the second `Add Movement Input` node

#### Add Jumping Controls
