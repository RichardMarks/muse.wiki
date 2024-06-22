## Blender Setup

### Match Blender Units to Unreal Engine Units

Unreal uses centimeters and 1 unit in Unreal Engine is 1cm.

Scene -> Units -> Unit System: Metric

Scene -> Units -> Unit Scale: 0.01

Scene -> Units -> Lenth: Meters

## Game Rig Tools

- Get Game Rig Tools for UE5 for the version of Blender you are using
- Install GRT addon in Blender
- Import Character mesh into Blender or create one
- Select Character mesh, in GRT tab, with Unreal 5 Manny selected as the skeleton, press **Initiate Mannequin**
- Switch to **pose** mode
- Press TWEAK Isolation and select the **CTRL root rig** control and scale the skeleton to match the mesh
- Use Joint Tweak, Fingers, Finger Tweak rig controls to align the tweak bones to the character mesh
- Switch to **object mode** and press **Apply Rig**
- Press DEFORM Isolation
- Select the character mesh and shift+select the DEFORM skeleton
- Press CTRL+P and choose **with automatic weights**
- Press **Switch Parent Armature** to make the UE5 skeleton the one that is controlling the weighted mesh
- Press UNREAL Isolation
- Select the character mesh, shift+select the UE5 skeleton
- Press **CTRL+A** select **All Transforms** to apply the transforms if any to ensure that everything is the right scale
- File -> Export FBX

## FBX Export Settings

Path Mode: Copy + Embed Textures

Batch Mode: Off

Include: Limit to: Selected Objects

Include: Object Types: Armature + Mesh + Other

Geometry: Smoothing: **Face**

Armature: Check **Only Deform Bones**

Armature: Uncheck **Add Leaf Bones**

Bake Animation: **Unchecked** when not exporting animations, checked when exporting animations

## Unreal Engine Import

Drag exported FBX into content drawer and choose the UE5 SK_Mannequin from the ThirdPerson Template as the skeleton

In BP_ThirdPersonCharacter choose the new character skeletal mesh instead of the Quinn default.

