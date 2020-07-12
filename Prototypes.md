# Prototypes (not yet available)

X3D Prototypes allow defining and using your own fully functional custom nodes. x3dom has experimental support for X3D Prototypes and adds x3dom custom capabilities.

## Introduction

An advanced feature of X3D is the possibility to define new nodes as a scene author, without coding. Once defined, the new node can be used in a scene just like a regular X3D node. An example would be a new `<teapot>` node which could be used just like a `<box>` node.

The new node is based on a combination of existing nodes, and a definition of what kind of fields it accepts. For example, a `<teapot>` node would be based on a `<IndexedFaceSet>` node and could sport a _solid_ field which controls display of the inside of the teapot.

Two main element tags are provided to first define a new node, and then use the node in the scene. The `<ProtoDeclare>` tag provides the definition by using a child `<ProtoInterface>` tag for what fields it accepts, and a child `<ProtoBody>` tag for how exising X3D nodes are combined. Then a `<ProtoInstance>` tag will insert the new node identified by a name at the desired location in the scene graph. All these tags make up what is referred to as X3D prototypes or protos.

## X3D documentation

## DEF/USE vs. Prototypes

## X3DOM specific capabilities

## Annotated Example

## Implementation notes