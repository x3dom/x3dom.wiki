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

Google Photorealistic Tiles in Cesium

https://sandcastle.cesium.com/standalone.html#c=tVZbb9s2FP4rRDagDmDTku/y3GC9BGmBbAnadHvxQyjpWCZCkQJJ2fGC/PcdUlIs10m6AVuAJOS5n+9cqERJY8mGwxY0eUskbMkHMLzM6R+e1lmeJP7+QUnLuAS9POmSh6UkxPIcBFLmZMWEga6jMclzZrmSbaJJQMJvKoVrntyBbrNiZuCS7UAfszJQCeogrQ7os5IXFe1aqw1H1s2uAHpxdXVxee5V+n1yswaSCRUDSRUYIpXFnCAlVhFH46YQ6C5txA2XCRCLStdrZZUGJrixPCHDj+SGC7SAAqJMUQa0xvx9ZM7+PtTH01+WSE88kg9Vtl2SsBw0I48IaoUuCnkW3YBGD0yc37MsQxkHF0oNaVDZ8YrUgHUV6HioU8CgZA1sq0YfmLZ4YnLYcWKE9AbTMBhEAzoLh8PZaDIZdmvGaDgJJuMpDSbhOJyNZ+OaMZxGw/E0pNPZZDYJxqNK4dT/VZoDVv3I7SdgKZfZNbfJ+osSonY+ptNoFEwG00kYBeE0ihrfAR1iUMNREE1Hg2g2mo4nNSugQRBE4WwaRLMwCqPZOBiNniKokcU6nUsWCyAaJJYdXfuSmbtdgyke39lcmWINGm9rtUVErS6hMfAuTV8q8VJavatauqqhdVSwaIFtGbdN1gmqWrhQKhNwaGr48aZSqarlO+tKip2PslIgdetqbAzpWrE02JVbbteNwAvRUUK+YizO0m09Erek0KrALtoRtfKcen59+LpM0A5RhSubcY3/6uDQKmKF4X7Dacj+xJCqiC6eBtAB6YviC1IPNC00z7nlG4yRpWmnRs1JPGKS2BqkgzOj9OkeWyWACpV1bs8dgwjl++jF2atN1iH+/ODNPd56F/uRc8m77SKwYN4TtAZrTl4eOp+SBsFcEp+AZ2v7mviXA0nXnr65VqVM/AiXRYr90dbo1Km/Ove/l3mMe/YpC9oOv433j2N6ztphfk/Q1T19J1Vyp0pLrWbJ3V7NydXDoJSImXsbUpWUOe4DmoE9F+CO73efU3whapnliVP73jIrCrF7z6WrtNl76DaWnc4Km6FT+ZO4/nDp7qtaY8hXpJXVmpmrrbyux6DjlE5rQUK+jwDjvYoN6I3bIe0IvBo1ZWwSzWPoHFewwv/Rg3bSPVkYuxNwVrkh5FeeF0pbUmrRobRvIcfXBRdyPy7xNbM0MabaYJX4Tw2WDw3FPYDJXaZVKdM50VnMOqNBlzS/AZ1VAVQ/BY4Zgjgno+K+RY6VxintaZyl0hwyH59xzmVR2nYITV/1cP4yHJicp6mAY789q4o5GRz4blixslblh9znnNM1Ph1wgMAKPyx623r6YiXStgH3b9Fvo75I+Ybw9O0z3yUkEcwY5KxKIb7yv2B5crboo/yRar14rjB1/BxAscblYh2eXVZMSumij9cmiOfsPDX+3oB1TXa2T29hY5XuWgRH0gd3R0nP2m236CPhWOSQgrSqlha3OQajmcwwZayfxFvoTuweT2M8GQsFHvG5dXTsctaLcSSRtGGixI+Z9tLpEk/85qdhTt54L29aST7v38K9da4Q+NrrD/wcWTxKGwn6H0DXbEFSLbn/AL1eiN8lTwhG1aUG8QUEDxft/4nhoad/jSJeD1oS762ebTc6bry1tYWZ9/uGyTRhxuIDntSfQyrvZ0wI0Lv+3w

3d tiles json:

```json
{
    "asset": {
        "version": "1.0"
    },
    "geometricError": 1e+100,
    "root": {
        "boundingVolume": {
            "box": [
                0,
                0,
                0,
                7972671.25,
                0,
                0,
                0,
                7972671.25,
                0,
                0,
                0,
                7945940.3928064629
            ]
        },
        "geometricError": 1e+100,
        "refine": "REPLACE",
        "transform": [
            1,
            0,
            0,
            0,
            0,
            1,
            0,
            0,
            0,
            0,
            1,
            0,
            0,
            0,
            0,
            1
        ],
        "children": [
            {
                "boundingVolume": {
                    "box": [
                        0,
                        0,
                        0,
                        7972671.25,
                        0,
                        0,
                        0,
                        7972671.25,
                        0,
                        0,
                        0,
                        7945940.3928064629
                    ]
                },
                "geometricError": 1e+100,
                "refine": "REPLACE",
                "children": [
                    {
                        "boundingVolume": {
                            "box": [
                                0,
                                0,
                                0,
                                7972671.25,
                                0,
                                0,
                                0,
                                7972671.25,
                                0,
                                0,
                                0,
                                7945940.3928064629
                            ]
                        },
                        "geometricError": 1e+100,
                        "content": {
                            "uri": "/v1/3dtiles/datasets/CgA/files/UlRPVEYuYnVsa21ldGFkYXRhLnBsYW5ldG9pZD1lYXJ0aCxidWxrX21ldGFkYXRhX2Vwb2NoPTk5NixwYXRoPSxjYWNoZV92ZXJzaW9uPTYsYWxpZ25tZW50X3ZlcnNpb249Uk9DS1RSRUVfOTk2X0dPT0dMRV9EQVRVTV8yMDI1MDIwNlQxNDUzWl9nZW5lcmF0ZWRfYXRfMjAyNTA0MTBUMTIwN1o.json?session=CJeq7aWcp4DUgwEQtan9vwY"
                        }
                    }
                ],
                "extras": {
                    "comment": "path = ''"
                }
            }
        ]
    },
    "extensionsUsed": [
        "3DTILES_content_gltf"
    ],
    "extensionsRequired": [
        "3DTILES_content_gltf"
    ]
}
```

glTF

```json
{"asset":{"version":"2.0","generator":"draco_decoder","copyright":"Google;Landsat / Copernicus"},"scenes":[{"nodes":[0]}],"scene":0,"nodes":[{"mesh":0,"translation":[-2677849.0882415022,3866018.9263961655,4301425.3936478831]}],"meshes":[{"primitives":[{"attributes":{"POSITION":1,"TEXCOORD_0":2},"indices":0,"mode":4,"material":0,"extensions":{"KHR_draco_mesh_compression":{"bufferView":0,"attributes":{"POSITION":0,"TEXCOORD_0":1}}}}]}],"accessors":[{"componentType":5121,"count":705,"type":"SCALAR"},{"componentType":5126,"count":164,"max":[11119.515625,6236.61181640625,7341.33154296875],"min":[-8510.4248046875,-9821.748046875,-11322.044921875],"type":"VEC3"},{"componentType":5126,"count":164,"type":"VEC2"}],"materials":[{"pbrMetallicRoughness":{"baseColorTexture":{"index":0,"texCoord":0},"baseColorFactor":[1,1,1,1],"metallicFactor":1,"roughnessFactor":1},"emissiveFactor":[0,0,0],"alphaMode":"OPAQUE","extensions":{"KHR_materials_unlit":{}}}],"textures":[{"source":0,"sampler":0}],"samplers":[{"wrapS":33071,"wrapT":33071}],"images":[{"bufferView":1,"mimeType":"image/jpeg"}],"bufferViews":[{"buffer":0,"byteOffset":0,"byteLength":836},{"buffer":0,"byteOffset":836,"byteLength":24376}],"buffers":[{"byteLength":25212}],"extensionsRequired":["KHR_draco_mesh_compression","KHR_materials_unlit"],"extensionsUsed":["KHR_draco_mesh_compression","KHR_materials_unlit"]}
```
```json
{
  "asset": {
    "version": "2.0",
    "generator": "draco_decoder",
    "copyright": "Google;Landsat / Copernicus"
  },
  "scenes": [
    {
      "nodes": [
        0
      ]
    }
  ],
  "scene": 0,
  "nodes": [
    {
      "mesh": 0,
      "translation": [
        -2677849.088241502,
        3866018.9263961655,
        4301425.393647883
      ]
    }
  ],
  "meshes": [
    {
      "primitives": [
        {
          "attributes": {
            "POSITION": 1,
            "TEXCOORD_0": 2
          },
          "indices": 0,
          "mode": 4,
          "material": 0,
          "extensions": {
            "KHR_draco_mesh_compression": {
              "bufferView": 0,
              "attributes": {
                "POSITION": 0,
                "TEXCOORD_0": 1
              }
            }
          }
        }
      ]
    }
  ],
  "accessors": [
    {
      "componentType": 5121,
      "count": 705,
      "type": "SCALAR"
    },
    {
      "componentType": 5126,
      "count": 164,
      "max": [
        11119.515625,
        6236.61181640625,
        7341.33154296875
      ],
      "min": [
        -8510.4248046875,
        -9821.748046875,
        -11322.044921875
      ],
      "type": "VEC3"
    },
    {
      "componentType": 5126,
      "count": 164,
      "type": "VEC2"
    }
  ],
  "materials": [
    {
      "pbrMetallicRoughness": {
        "baseColorTexture": {
          "index": 0,
          "texCoord": 0
        },
        "baseColorFactor": [
          1,
          1,
          1,
          1
        ],
        "metallicFactor": 1,
        "roughnessFactor": 1
      },
      "emissiveFactor": [
        0,
        0,
        0
      ],
      "alphaMode": "OPAQUE",
      "extensions": {
        "KHR_materials_unlit": {}
      }
    }
  ],
  "textures": [
    {
      "source": 0,
      "sampler": 0
    }
  ],
  "samplers": [
    {
      "wrapS": 33071,
      "wrapT": 33071
    }
  ],
  "images": [
    {
      "bufferView": 1,
      "mimeType": "image/jpeg"
    }
  ],
  "bufferViews": [
    {
      "buffer": 0,
      "byteOffset": 0,
      "byteLength": 836
    },
    {
      "buffer": 0,
      "byteOffset": 836,
      "byteLength": 24376
    }
  ],
  "buffers": [
    {
      "byteLength": 25212
    }
  ],
  "extensionsRequired": [
    "KHR_draco_mesh_compression",
    "KHR_materials_unlit"
  ],
  "extensionsUsed": [
    "KHR_draco_mesh_compression",
    "KHR_materials_unlit"
  ]
}
```

ChatGPT

When working with Google Photorealistic 3D Tiles, specifically the boundingVolume and its box representation, the coordinates are typically in the **Earth-Centered, Earth-Fixed (ECEF)** coordinate system. This is part of the standard 3D Tiles specification when using the `box` representation for bounding volumes.

---

## 📦 What is ECEF?

ECEF (Earth-Centered, Earth-Fixed) is a Cartesian coordinate system where:

- The origin is at the center of the Earth (center of mass).
- The X-axis passes through the intersection of the Equator and Prime Meridian (0° longitude).
- The Y-axis lies in the equatorial plane, 90° east of the X-axis.
- The Z-axis passes through the North Pole.

All units are in **meters**.

---

## 🔍 Interpreting boundingVolume.box

In the 3D Tiles specification:

```js
"box": [
  cx, cy, cz,          // center of the box
  hx1, hx2, hx3,       // X-axis half-length vector
  hy1, hy2, hy3,       // Y-axis half-length vector
  hz1, hz2, hz3        // Z-axis half-length vector
]
```

- All values are in **meters** in the **ECEF coordinate frame**.
- This applies to both global tilesets (e.g., entire Earth) and local subsets (e.g., cities).
- The `box` defines an **oriented bounding box** (unlike AABB) whose orientation and scale are embedded in the half-length vectors.

---

## 🗺️ Why ECEF?

ECEF is ideal for global-scale simulations and matches the underlying reference used by global 3D rendering pipelines such as CesiumJS, which uses the WGS84 ellipsoid as its geoid model.

Because Google Photorealistic 3D Tiles can span the entire globe, using ECEF:

- Avoids distortions inherent to flat map projections.
- Keeps math straightforward when navigating over large distances.
- Aligns naturally with global Digital Elevation Models (DEMs) and satellites.

---

## 🚀 Example from Your tileset.json

```json
"box": [
  0, 0, 0,                             // origin: earth center (approx)
  7972671.25, 0, 0,                    // half-length in X-direction
  0, 7972671.25, 0,                    // half-length in Y-direction
  0, 0, 7945940.3928064629            // half-length in Z-direction
]
```

This creates a cube centered at the origin (the center of the Earth), with extents large enough to encompass the entire planet (lengths slightly less than Earth's diameter). These values clearly define a massive, global tile.

---

## ✅ Summary

| Property               | Value                                 |
|------------------------|----------------------------------------|
| Coordinate System       | Earth-Centered, Earth-Fixed (ECEF)    |
| Units                   | Meters                                |
| Ellipsoid Model         | WGS84 (implicitly, as per Cesium/OGC) |
| BoundingVolume.box      | Oriented bounding box in ECEF         |

---

You're right to question whether the 3D Tiles specification explicitly defines the coordinate system (CRS — Coordinate Reference System) used for the values in `boundingVolume.box`. While the 3D Tiles specification doesn't mandate a single CRS like ECEF, there are strong indicators — both from the spec itself and from practical implementations like Google Photorealistic 3D Tiles — that Earth-Centered, Earth-Fixed (ECEF) coordinates are typically used when the `box` representation appears in global 3D tilesets.

snip

## 🧭 Community Consensus

Within the Cesium developer community and implementers of 3D Tiles:

- When boundingVolume.box is used: Units are meters and reference system is usually ECEF (EPSG:4978).
- When boundingVolume.region is used: Coordinates are geodetic (radians for lat/lon, meters for height).

This is also how CesiumJS, the reference implementation, interprets these values.

---

## 📝 Conclusion

You are correct in noting that the 3D Tiles spec does **not explicitly prescribe the CRS** used for bounding volumes. But the consistent alignment of:
- Real-world tilesets (like Google's)
- The coordinate ranges observed
- The identities of transform matrices used in global tiles
- Viewer expectations in Cesium and related tools

→ All indicate that:

> **boundingVolume.box values (center and axes) are typically expressed in ECEF coordinates using meters, particularly in global 3D Tiles datasets like Google's Photorealistic 3D Tiles.**

So while this is a strong convention and highly recommended for global datasets, it's not a strict rule of the spec — downstream software may interpret bounding volumes in other CRSs if documented and transformed appropriately.
