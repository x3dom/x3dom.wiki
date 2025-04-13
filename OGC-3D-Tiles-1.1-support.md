# Implementation Plan

Implementing support for 3D Tiles v1.1 in X3DOM is a substantial effort. With this in mind we plan development in a way such that intermediate products are viable. Since each of the priorities established offers a product opportunity, the implementation plan will follow these priorities in sequence. Additionally, there will be a phase of studying and potentially selecting existing code bases for adoption, and also a phase of identifying and selecting test data sets for specific features and complexity. A prominent data set is the Google Photorealistic 3D Tiles set which will be a natural test and use target. The Google tileset uses GLB for content tiles, and the glTF draco extension. It does not appear to use KTX2 texture compression.

Technically, the implementation approach will follow how glTF content is integrated into a declarative X3D scene. The main mechanism in X3D to load external or remote content into a scene is the Inline node. Such external content may be other X3D or glTF content. glTF is internally translated to equivalent X3D nodes and can then be rendered. Similarly, 3D Tileset content will be translated to internal X3D nodes. The main data structure for doing so will be glTF Inline nodes wrapped into standard X3D GeoLocation nodes which assign a geospatial registration to their children. Both the glTF Inline node and the GeoLocation node have mature, existing implementations in X3DOM.

x3dom uses mime types to distinguish between types of Inline content. Unfortunately, 3d tiles do not currently have a sufficiently specific registered mime type: https://github.com/CesiumGS/3d-tiles/issues/341 , only `application/json`. One option is to rely on x3dom's Inline contentType field to explicitly set the mime type (`application/3dtiles+json`). Another option is to create a new node for external 3d tilesets, "GeoExternalTileSet" which would be compatible with the X3D Gospatial component. As such it would have a GeoOrigin field which then could be used for internal GeoLocation nodes. One could also guess a suitable GeoOrigin from other geospatial scene nodes, or use metadata hints with Inline.

For progressive LOD loading, additional nodes are required. There are existing X3D Lod and GeoLod nodes with functionality similar to 3D Tiles but with distance to camera based level updating. These nodes may be repurposed and updated to support the 3D Tiles screen based LOD criteria. Alternatively, it may be architecturally preferable to implement a new LOD type node. It may be then possible or natural to generalize such a new LOD node to support any X3D content as tiles.

X3D has flexible metadata support at any node level with user definable semantics which can be used to hold some 3D Tileset metadata. We fully expect that during implementation other data structures and nodes are discovered that help with code flow and structure.

An important implementation target will be fully functional support for integrating the Google Photorealistic 3D Tiles set in a geospatial X3D scene.

In summary, we propose to implement a substantial portion of the Cesium 3D Tiles specification for X3DOM. We identified a feasible plan which respects resource constraints by building on existing, well tested support for glTF rendering and geospatial registration.

# Features

The glTF category includes support for recommended glTF 2.0 extensions. glTF 2.0 is the content format for 3D Tiles v1.1. Other content formats exist but are deprecated and can be translated to glTF, often automatically. There are a number of recommended glTF 2.0 extensions which help with translating such content. These are:

* EXT_mesh_gpu_instancing (status: ratified)
* EXT_instance_features (status: vendor draft)
* EXT_mesh_features (status: vendor draft)
* EXT_structural_metadata (status: vendor draft)
* KHR_mesh_quantization (status: ratified)
* EXT_meshopt_compression (status: ratified)
* KHR_draco_mesh_compression (status: ratified)
* KHR_texture_basisu (status: ratified)

X3DOM currently supports the ratified mesh compression glTF extensions. Other recommended extensions would not be an immediate priority for this project but can be supported at any point.

3D Tiles includes query capabilities of features in tiles. Such features can have ids and associated metadata. Queries allow a user to identify features and retrieve data.  Tile scope and mesh scope metadata not requiring glTF extensions are feasible implementation targets.

Tile content can be styled according to rules defined in a 3D Tiles specific style language. Styling can be separated into its own category of functionality. For this phase of the project  styling is considered a next level capability and not an immediate focus.

Since the 3D Tiles spec. is designed with massive datasets in mind, managing such datasets in an efficient manner is part of its intended functionality. There are a few recommended strategies requiring dedicated attention in an optimization category.

# Resources

## Specfication

https://github.com/CesiumGS/3d-tiles/tree/main/specification


## Examples

https://github.com/CesiumGS/3d-tiles/blob/main/RESOURCES.md#sample-data
glTF examples
