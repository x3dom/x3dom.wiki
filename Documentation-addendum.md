# Addendum to documentation

This page documents new functionality and attempts to incrementally fill in gaps in documentation. Please feel free to expand. 

## Buffer interpolators

x3dom extends the standard interpolators with an option to use a binary data file, the buffer. This extension is based on how gltf uses binary data, and in fact the gltf inline function takes advantage of this extension. A few addtional fields for the interpolator nodes facilitate. See [[Buffer interpolators]] for details.

## Prototypes

X3D Prototypes allow defining and using your own fully functional custom nodes. x3dom has experimental support for X3D Prototypes and adds x3dom custom capabilities. See the [[Prototypes]] page for details.

## Events

Some events are missing from the documentation section on http://doc.x3dom.org. 

### onload

https://github.com/x3dom/x3dom/issues/632
https://github.com/x3dom/x3dom/issues/817

### ondownloadsfinished

https://github.com/x3dom/x3dom/issues/632

### onviewpointchanged

https://github.com/x3dom/x3dom/issues/638

### onvolumechanged

for bounded nodes, has box volume in event data

## Runtime

Some additional runtime methods are available.

https://doc.x3dom.org/author/runtime.html

### runtime.fitAll()

https://github.com/x3dom/x3dom/issues/632

### runtime.onAnimationStarted()

called every time an automatic view animation is triggered, eg. for recentering, or changing viewpoints

### runtime.onAnimationFinished()

called every time an automatic view animation ends, eg. after recentering, or changing viewpoints

### runtime.getBBox(dom)

returns the min and max positions of the node's bounding box.
