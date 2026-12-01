# NODE

A live scene object, returned by the [`FABRIC`](FABRIC.md) create calls (`Node_Root`, `Node_Open`, `Node_Map_Data`). Where [`SNEEZE_ABI_MAPOBJECT`](MAPOBJECT.md) is the *template* used to create a node, `NODE` is the *live* object afterward: you read and write its properties through this handle. It carries the node's composed identity (class + object index) and routes every call by it.

## Local reads (no host call)

These read the handle's own composed identity and do not cross to the host.

### Composed

```rust
pub fn Composed (&self) -> u64
```

- **Parameters:** none.
- **Returns:** the node's composed identity - the class in the high 16 bits, the object index in the low 48 bits, packed into one qword.
- **Description:** The node's complete, globally-unique identity. Useful for logging or comparing nodes.
- **See also:** [`Class`](#class), [`ObjectIx`](#objectix).

### Class

```rust
pub fn Class (&self) -> u16
```

- **Parameters:** none.
- **Returns:** the node's `MAP_OBJECT_CLASS` (e.g. 73 = physical).
- **Description:** The class stamped on the node when it was created, extracted from the high bits of the composed identity.
- **See also:** [`Composed`](#composed), [`SNEEZE_ABI_MAPOBJECT`](MAPOBJECT.md#class-factories).

### ObjectIx

```rust
pub fn ObjectIx (&self) -> u64
```

- **Parameters:** none.
- **Returns:** the node's object index (the low 48 bits of the composed identity).
- **Description:** The class-less object index portion of the identity.
- **See also:** [`Composed`](#composed).

### IsValid

```rust
pub fn IsValid (&self) -> bool
```

- **Parameters:** none.
- **Returns:** `true` unless the creating call failed.
- **Description:** A node is invalid if the create call returned the error sentinel or zero. Check this after `Node_Root` / `Node_Open` / `Node_Map_Data` before using the node.
- **Example:**

```rust
let pNode = pHost.Fabric ().Node_Root (&pRoot);
if !pNode.IsValid ()
{
   pHost.Console ().Error ("root create failed");
}
```

- **See also:** [`FABRIC::Node_Root`](FABRIC.md#node_root).

## Property mutators (host calls)

Each of these sends one update to the live node. The current names end in `_Set`.

`Position`, `Rotation`, `Scale`, `Scale_Axes`, `Bound`, `Name`, `Resource`, and `Panel` are the same writes. They remain so a module written against those names still builds, and each is scheduled for removal. Both names send the original ABI method number, so a module that was already compiled keeps working without a rebuild. C spells the current names `Node_Position_Set` and so on. C++ uses the same `_Set` names. Reads are `Position_Get` in C++ and Rust, and `Node_Position_Get` in C.

### Position_Set

```rust
pub fn Position_Set (&self, dX: f64, dY: f64, dZ: f64)
```

- **Parameters:** `dX`, `dY`, `dZ` - the position, in the fabric's right-handed Z-up world frame (X east, Y north, Z up).
- **Returns:** nothing.
- **Description:** Sets the node's local position relative to its parent.
- **Example:**

```rust
pNode.Position_Set (0.0, 0.0, 0.428);
```

- **See also:** [`Scale_Set`](#scale_set), [`Bound_Set`](#bound_set).

### Rotation_Set

```rust
pub fn Rotation_Set (&self, dX: f64, dY: f64, dZ: f64, dW: f64)
```

- **Parameters:** `dX`, `dY`, `dZ`, `dW` - the local rotation quaternion.
- **Returns:** nothing.
- **Description:** Sets the node's local rotation. Identity is `(0, 0, 0, 1)`.
- **Example:**

```rust
pNode.Rotation_Set (0.0, 0.0, 0.0, 1.0);
```

### Scale_Set

```rust
pub fn Scale_Set (&self, dScale: f64)
```

- **Parameters:** `dScale` - a single uniform scale factor applied to all axes.
- **Returns:** nothing.
- **Description:** Scales the node uniformly. Use [`Scale_Axes_Set`](#scale_axes_set) for non-uniform scaling.
- **Example:**

```rust
pNode.Scale_Set (2.0);
```

- **See also:** [`Scale_Axes_Set`](#scale_axes_set).

### Scale_Axes_Set

```rust
pub fn Scale_Axes_Set (&self, dX: f64, dY: f64, dZ: f64)
```

- **Parameters:** `dX`, `dY`, `dZ` - per-axis scale factors.
- **Returns:** nothing.
- **Description:** Scales the node independently on each axis.
- **Example:**

```rust
pNode.Scale_Axes_Set (1.0, 1.0, 2.0);
```

- **See also:** [`Scale_Set`](#scale_set).

### Bound_Set

```rust
pub fn Bound_Set (&self, dX: f64, dY: f64, dZ: f64)
```

- **Parameters:** `dX`, `dY`, `dZ` - the three bounding extents.
- **Returns:** nothing.
- **Description:** Sets the node's bounding-box extents (used for framing and culling).
- **Example:**

```rust
pNode.Bound_Set (0.4, 0.4, 0.43);
```

- **See also:** [`Position_Set`](#position_set).

### Name_Set

```rust
pub fn Name_Set (&self, sName: &str)
```

- **Parameters:** `sName` - the node's internal name.
- **Returns:** nothing.
- **Description:** Sets the node's internal name (for identification/inspection).
- **Example:**

```rust
pNode.Name_Set ("Stool");
```

- **See also:** [`SNEEZE_ABI_MAPOBJECT::Name`](MAPOBJECT.md#name).

### Resource_Set

```rust
pub fn Resource_Set (&self, sUrl: &str)
```

- **Parameters:** `sUrl` - the resource URL (e.g. a GLB model), absolute or relative to the fabric.
- **Returns:** nothing.
- **Description:** Sets the node's resource reference - the model or asset the engine fetches and renders for this node.
- **Example:**

```rust
pNode.Resource_Set ("assets/Stool.glb");
```

- **See also:** [`SNEEZE_ABI_MAPOBJECT::Reference`](MAPOBJECT.md#reference).

### Panel_Set

```rust
pub fn Panel_Set (&self, sRml: &str)
```

- **Parameters:** `sRml` - the RML+CSS source for the panel.
- **Returns:** nothing.
- **Description:** Sets a PANEL-class node's RML+CSS source (the in-world UI document). No effect on non-panel nodes - create the node as class `PANEL` first, via [`SNEEZE_ABI_MAPOBJECT::Panel`](MAPOBJECT.md#class-factories).
- **Example:**

```rust
let mut pObj = SNEEZE_ABI_MAPOBJECT::Panel ();
pObj.Parent (pRoot.Class (), pRoot.ObjectIx ());
let pPanel = pHost.Fabric ().Node_Open (&pObj);
pPanel.Panel_Set ("<rml><body>Hello</body></rml>");
```

- **See also:** [`SNEEZE_ABI_MAPOBJECT`](MAPOBJECT.md), [`VIEWPORT`](VIEWPORT.md) (a click on an element that has an `id` is reported back to the module).

### Model (ABI only)

```
NODE_MODEL (9) : (u64 qwComposed, i32 nBytesOffset, i32 nBytesLen) -> 0/1
```

- **Parameters:** `qwComposed` - the node's composed identity. `nBytesOffset`, `nBytesLen` - a complete glTF JSON document or a binary GLB in guest memory.
- **Returns:** `1` when the engine attached those bytes as this node's mesh. `0` when the node does not exist, the buffer is empty, or the bytes do not produce a drawable model.
- **Description:** Loads a mesh from guest memory and makes it the model the compositor draws for this node. The engine parses the bytes with the same glTF loader it uses for a model fetched by URL. A rejected load leaves the node's current mesh in place. [`Resource_Set`](#resource_set) stores a URL and the engine fetches it; this method hands over the file itself, so the bytes never need to be a fabric asset. The buffer must remain valid for the synchronous `Call`. No language binding wraps this method yet, so send the packet yourself: header `wType` 8 (`NODE`), `wMethod` 9, then the payload above. See [Incorporating the ABI](../incorporating-the-abi.md) for the packet format.
- **See also:** [`Resource_Set`](#resource_set).

## Property reads (host calls)

Reads are `Position_Get` in C++ and Rust, and `Node_Position_Get` in C. The bare names are setters only. C++ and C return `bool` through out-pointers. A numeric read is `None` in Rust when the node is gone. A zero position is `Some`, because the host returns the three stored doubles. A string read is empty when that field was never set, or when the node is gone. C string reads are malloc'd (`NULL` in that same empty case); the caller frees them. C++ string reads are `std::string` and empty in that same case.

`Scale_Get` returns the X component of the stored scale. `Scale_Set (dScale)` writes that one factor onto all three axes, so a uniform scale round-trips. `Scale_Axes_Get` returns the stored vector.

`Model` has no read. The write consumes the glTF or GLB bytes into the render model and does not keep them.

### Position

```rust
pub fn Position_Get (&self) -> Option<(f64, f64, f64)>
```

- **Parameters:** none.
- **Returns:** the local position `(dX, dY, dZ)`, or `None` when the node is gone.
- **Description:** Reads the position stored on the node, in the same Z-up frame [`Position_Set`](#position_set) writes.
- **Example:**

```rust
if let Some ((dX, dY, dZ)) = pNode.Position_Get ()
{
   pHost.Console ().Log (&format!("{dX} {dY} {dZ}"));
}
```

### Rotation

```rust
pub fn Rotation_Get (&self) -> Option<(f64, f64, f64, f64)>
```

- **Parameters:** none.
- **Returns:** the local rotation quaternion `(dX, dY, dZ, dW)`, or `None` when the node is gone.
- **Description:** Reads the quaternion stored on the node.

### Scale

```rust
pub fn Scale_Get (&self) -> Option<f64>
```

- **Parameters:** none.
- **Returns:** `d3Scale[0]`, or `None` when the node is gone.
- **Description:** The uniform factor. Use Scale_Axes_Set when the axes differ.

### Scale_Axes

```rust
pub fn Scale_Axes_Get (&self) -> Option<(f64, f64, f64)>
```

- **Parameters:** none.
- **Returns:** the stored per-axis scale, or `None` when the node is gone.

### Bound

```rust
pub fn Bound_Get (&self) -> Option<(f64, f64, f64)>
```

- **Parameters:** none.
- **Returns:** the stored bounding extents, or `None` when the node is gone.

### Name

```rust
pub fn Name_Get (&self) -> String
```

- **Parameters:** none.
- **Returns:** the node's name as UTF-8. Empty when unset or the node is gone.
- **Description:** Decoded from the object's UTF-16 name.

### Resource

```rust
pub fn Resource_Get (&self) -> String
```

- **Parameters:** none.
- **Returns:** the stored resource reference. Empty when unset or the node is gone.

### Panel

```rust
pub fn Panel_Get (&self) -> String
```

- **Parameters:** none.
- **Returns:** the stored RML+CSS source. Empty when unset or the node is gone.
