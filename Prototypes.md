# Prototypes (not yet available)

X3D Prototypes allow defining and using your own fully functional custom nodes. x3dom has experimental support for X3D Prototypes and adds x3dom custom capabilities.

## Introduction

An advanced feature of X3D is the possibility to define new nodes as a scene author, without coding. Once defined, the new node can be used in a scene just like a regular X3D node. An example would be a new `<teapot>` node which could be used just like a `<box>` node.

The new node is based on a combination of existing nodes, and a definition of what kind of fields it accepts. For example, a `<teapot>` node would be based on a `<IndexedFaceSet>` node and could sport a _solid_ field which controls display of the inside of the teapot.

Two main element tags are provided to first define a new node, and then use the node in the scene. The `<ProtoDeclare>` tag provides the definition by employing a child `<ProtoInterface>` tag for what fields it accepts, and a child `<ProtoBody>` tag for how exising X3D nodes are combined. Then a `<ProtoInstance>` tag will insert the new node identified by a name at the desired location in the scene graph. All these tags make up what is referred to as X3D prototypes or protos.

## X3D documentation

There is extensive documentation on X3D Prototypes, generally available from http://web3d.org. A good starting point is this slideset from the book "X3D for Web Authors": http://x3dgraphics.com/slidesets/X3dForWebAuthors/Chapter14Prototypes.pdf

The chapter is accompanied by examples available here: https://x3dgraphics.com/examples/X3dForWebAuthors/Chapter14Prototypes/ . The page contains links to node summaries such as https://www.web3d.org/x3d/content/X3dTooltips.html#ProtoDeclare.

Please note that many Prototype examples use a `<Script>` node in the `<ProtoBody>`. X3D `<Script>` nodes are currently not supported in x3dom since there are hard to resolve conflicts with the native HTML `<script>` element. 

The relevant standard specification sections are

https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/concepts.html#PROTOdefinitionsemantics

https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html#PROTOStatement

## DEF/USE vs. Prototypes

Prototypes enable multiple reuse of nodes defined in `<ProtoDeclare>` statement. Similarly, the `DEF/USE` pattern also allows multiple reuse of nodes. In fact, sometimes a `<ProtoDeclare/> <ProtoInstance/>` sequence can be recast as a `DEF/USE` sequence. If that is possible, `DEF/USE` is less resource costly and may be preferred as a more concise solution. But often this is not possible. Prototypes can be parametrized, eg. can generate different outcomes based on input fields which is not possible by simple `DEF/USE`. However, it is possible that a scene only uses one or a few different parameter values for its ProtoInstances which makes `DEF/USE` potentially interesting. Prototypes can also contain internal event routing and logic which is also not possible with `DEF/USE`.

## X3DOM specific capabilities

The x3dom prototype implementation attempts to fully support the X3D standard specification. In addition, it adds x3dom specific capabilities. These consist of a much more concise and natural syntax for ProtoInstances, and DOM manipulation and DOM event support for elements written in the concise syntax.

### Concise ProtoInstance syntax

In place for the standard `<ProtoInstance name='myNode'>` followed by `<fieldValue name='field1' value='value1'>` syntax, one can simply provide the more natural syntax `<myNode field1=value1>` following the syntax for all built-in nodes. An example would be `<twocolortable legColor='1 0 0'/>`. In fact, x3dom translates the standard syntax to the concise syntax and appends the concise element in the DOM first before it processes the instance further. That means that a DOM node with the concise syntax is always availabe, either directly provided by the scene author or generated from the standard syntax. 

### DOM attribute and node mutation

Just like built-in nodes, instances of new Proto nodes can be modified, removed or created using DOM attribute methods and DOM node methods. This capability _only_ applies to elements using the _concise_ syntax. Continueing the example,
```js
table = document.querySelector('twocolortable');
table.setAttribute('legColor', '0 0 1');
``` 
would change the legColor to blue.

## Annotated Example

## Implementation notes