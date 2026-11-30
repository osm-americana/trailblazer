# Trailblazer

Trailblazer is a plugin for [MapLibre GL&nbsp;JS](https://github.com/maplibre/maplibre-gl-js/) that adds graphical highway route shields to the map.

The name comes from highway [trailblazer assemblies](https://mutcd.fhwa.dot.gov/pdfs/11th_Editionr1/mutcd11theditionr1hl.pdf#page=272): the route-sign markers that guide travelers to a numbered highway. This library draws those shields on the map.

![Pictorial highway shields](https://wiki.openstreetmap.org/w/images/6/6d/Rendered_shields_americana.png)

## Requirements

Trailblazer is compatible with applications using MapLibre GL&nbsp;JS v6.0.0 and above.

Trailblazer is not tied to a particular tileset. Pass `"openmaptiles"` for the [OpenMapTiles schema](#schema), or your own schema object when your tiles use different property names.

## Installation

This plugin is available as [an NPM package](https://www.npmjs.com/package/@americana/trailblazer). To install it, run the following command:

```sh
npm install @americana/trailblazer
```

Alternatively, you can include the plugin as a standalone script from a CDN such as [unpkg](https://unpkg.com/@americana/trailblazer/dist/index.js).

For Node scripts and tests that need to draw shields without a browser, install [`canvas`](https://www.npmjs.com/package/canvas) and import the headless entry:

```ts
import { HeadlessGraphicsFactory } from "@americana/trailblazer/headless";
```

## Usage

Shield drawing has two independent pieces:

- A **schema** describes how route attributes are stored in the vector tiles. Pass `"openmaptiles"` for the built-in OpenMapTiles layout, or supply a different object of the same shape for another tileset.
- A **shield specification** describes the artwork: which graphic, padding, and text treatment to draw for each network. Styles that want Americana's shields can point at [the premade specification](https://americanamap.org/shields.json). A different color scheme is a different shield specification, used with the same schema. Blank images still come from the style's MapLibre sprite sheet.

Shield graphics are images. The symbol layer leaves `text-font` unset so MapLibre applies its style-spec default (`Open Sans Regular`, `Arial Unicode MS Regular`). Numeral text on the shields comes from `shieldFont` in the shield specification, not from the layer.

### Add shields to a map

`addShieldLayer` installs a missing-image handler and adds the shield layer. The handler is installed first, so the layer's first render can resolve images.

```typescript
import { addShieldLayer } from "@americana/trailblazer";

addShieldLayer(map, {
  schema: "openmaptiles",
  shields: "https://americanamap.org/shields.json",
});
```

Override the source id when the style names its OpenMapTiles source something else. `beforeId` inserts the layer at a chosen position.

```typescript
addShieldLayer(map, {
  schema: "openmaptiles",
  shields: "https://americanamap.org/shields.json",
  source: "omf",
  beforeId: "road-label",
});
```

`shields` may be a URL or a shield specification object built in code. Pass `filterNetworks` to decline route networks by pattern before the first render. The function returns the renderer, already attached to the map. Observe loaded network definitions with `onShieldDefLoad` in the options:

```typescript
const renderer = addShieldLayer(map, {
  schema: "openmaptiles",
  shields,
  // Skip recreational route networks (nwn, lwn, rcn, and so on).
  filterNetworks: /^[lrni][chimpw]n$/,
  onShieldDefLoad: (networks) => {
    // `networks` is the shield specification after it loads.
  },
});
```

### The style already has a shield layer

Americana builds the layer into the style document, then installs the handler once the map exists. `addShieldLayer` is the other path: it adds a layer, so a style that already has one would end up with two.

`getShieldLayer` returns the whole symbol layer. `getShieldExpression` returns only the `text-field`, for a layer whose other layout properties you already own. `createShieldRenderer` installs the missing-image handler without adding a layer.

```typescript
import {
  createShieldRenderer,
  getShieldExpression,
  getShieldLayer,
} from "@americana/trailblazer";

// While assembling the style:
style.layers.push(getShieldLayer("openmaptiles"));

// Or, inside a layer that already exists:
layout["text-field"] = getShieldExpression("openmaptiles");

// Once the map exists:
createShieldRenderer(
  map,
  "https://americanamap.org/shields.json",
  "openmaptiles",
  {
    // Skip recreational route networks (nwn, lwn, rcn, and so on).
    filterNetworks: /^[lrni][chimpw]n$/,
  }
);
```

### Another tile schema

Define an object with the same fields as the [OpenMapTiles built-in](src/schemas/openmaptiles.ts) and pass it wherever a schema id is accepted. Property names and concurrency come from that object.

```typescript
import { addShieldLayer, type ShieldSchema } from "@americana/trailblazer";

const MY_SCHEMA: ShieldSchema = {
  id: "my-tiles",
  source: "roads",
  sourceLayer: "road",
  layerId: "highway-shield",
  routeAttributes: ["network", "ref", "name"],
  maxConcurrency: 2,
  propertyName: (routeIndex, attribute) => `${attribute}_${routeIndex}`,
  roadClassProperty: "kind",
  roadClassOrder: ["highway", "street"],
  revealZooms: [10, 14],
};

addShieldLayer(map, {
  schema: MY_SCHEMA,
  shields: myShields,
});
```

That schema reads `network_1`, `ref_1`, and `name_1`. `revealZooms` must be the same length as `roadClassOrder` and strictly increasing. Missing-image id spelling is handled internally; override it only if needed by setting `getImageName`, `parseImageName`, and `formatImageName` together (and `acceptsImageId` when the prefix differs).

## Schema

Trailblazer can draw shields from any GeoJSON or vector tile source that exposes concurrent routes with the following properties on each feature. For each concurrent route index `#` (1-based):

- **`route_#_network`** (`string`): The route network, corresponding in concept to the OpenStreetMap [`network`](https://wiki.openstreetmap.org/wiki/Key:network) tag. For example, `US:I`.
- **`route_#_ref`** (`string`): The route number or other text drawn on the shield, corresponding in concept to the OpenStreetMap [`ref`](https://wiki.openstreetmap.org/wiki/Key:ref) tag.
- **`route_#_name`** (`string`): A route name used when the artwork depends on the name rather than the ref.
- **`route_#_color`** (`string`): An optional route color. When present, it distinguishes otherwise identical routes.

Features may also carry a **`class`** property (for example `motorway`, `trunk`, `primary`) used for sorting and reveal-by-zoom by road importance.

The [OpenMapTiles](https://openmaptiles.org/schema/#transportation_name) `transportation_name` layer already matches this layout (`"openmaptiles"`). If your tileset uses different property names or layers, pass a custom schema object instead.

## Manual setup

The schema helpers above are the supported way to connect tiles to the renderer. The steps below are the lower-level pieces those helpers assemble, for a caller that wants to own the expression and the parser directly.

Rendering shields requires the following compoments:

1. **Encode shield information in vector tiles**. First, your tiles must contain the information which tells the shield renderer what shields to draw. See [Schema](#schema) for the OpenMapTiles property layout. You can also supply a custom schema object when the tiles use different property names.

2. **Expose shield information in a style layer**. Next, route information must be exposed in a MapLibre expression using [image](https://maplibre.org/maplibre-gl-js-docs/style-spec/expressions/#types-image) so MapLibre asks the map's [missing style image resolver](https://maplibre.org/maplibre-gl-js/docs/API/classes/Map/#setmissingstyleimageresolver) for each shield. For the built-in schema, use `getShieldLayer("openmaptiles")` or `getShieldExpression("openmaptiles")` instead of assembling that layer by hand. OSM Americana's [`highway_shield`](https://github.com/osm-americana/openstreetmap-americana/blob/main/src/layer/highway_shield.js) layer is an example of the hand-written form.

3. **Define a parser that describes how route information is encoded**. There are three parts to a route definition:

   1. The `network` string, which defines a network with a common shield shape, graphic, and color
   1. The `ref` string, which defines a text sequence that should be drawn on top of the shield graphic
   1. The `name` string, which defines a name, separate from the ref, that is used to determine which graphic to draw

   `routeParserFromSchema(schema)` returns the parser and formatter for a schema object, and `isSchemaShieldId(schema, imageId)` is the image-id predicate that matches those ids. A hand-written parser looks like this:

   ```typescript
   let routeParser = {
     //format is `shield|${network}=${ref}|${name}`
     parse: (id: string) => {
       let id_parts = id.split("|");
       let network_ref = id_parts[1].split("=");

       return {
         network: network_ref[0],
         ref: network_ref[1],
         name: id_parts[2],
       };
     },
     format: (network: string, ref: string, name: string) =>
       `shield|${network}=${ref}|${name}`,
   };
   ```

4. **(Optional) Create predicates that define which shields will be handled**. For example, if all sprite IDs in your style that need a shield begin with the string `shield|`, this would look like:

   ```typescript
   let shieldPredicate = (imageID: string) => imageID.startsWith("shield");
   ```

   This step can be skipped if all unhandled image IDs are shields.

   Additionally, you can specify which networks will be handled. The example below ignores all `nwn`, `lwn`, `ncn`, etc. network values:

   ```typescript
   let networkPredicate = (network: string) =>
     !/^[lrni][chimpw]n$/.test(network);
   ```

5. **Create shield definitions and artwork**. The shield definition is expressed as a JSON file along with a set of sprites containing any raster artwork used for the shields. It can be generated as an object or hosted as a JSON file accessible by URL. See the next section for how to create this definition. [A premade shield definition file](https://americanamap.org/shields.json) is available for maps with a similar color scheme and visual style.

6. **Hook up the shield generator to a maplibre-gl-js map**. `addShieldLayer` and `createShieldRenderer` take the map as the first argument. To wire a renderer yourself, pass either the URL of the JSON shield definition or an object built in code. Filters and the other inputs go in one options object with either `map` or `spriteRepository`, not both.

   ```typescript
   new URLShieldRenderer("shields.json", {
     routeParser,
     imageFilter: shieldPredicate,
     networkFilter: networkPredicate,
     map,
   });
   ```

   ```typescript
   new ShieldRenderer(shields, {
     routeParser,
     imageFilter: shieldPredicate,
     networkFilter: networkPredicate,
     map,
   });
   ```

## Shield definition

The purpose of the shield definition is to define which graphics and text to draw for each network/ref/name combination that you wish to display. This can be created in JavaScript as an object, or as an HTTP-accessible JSON file.

This description uses the following conventions:

- A **network** is a set of routes with a _common graphical presentation_. Each route may have variations in appearance, such as a different route number, or a special case definition as described below. The network value corresponds in concept to the OpenStreetMap [network tag](https://wiki.openstreetmap.org/wiki/Key:network).
- A **ref** contains the text to be drawn on shield artwork. The ref value corresponds in concept to the OpenStreetMap [ref tag](https://wiki.openstreetmap.org/wiki/Key:ref).

The structure is as follows:

```json
{
    "options": {
      "bannerHeight": 9,
      "bannerPadding": 1,
      "bannerTextColor": "black",
      "bannerTextHaloColor": "white",
      "shieldFont": "'Noto Sans Condensed', sans-serif-condensed, 'Arial Narrow', sans-serif",
      "shieldSize": 20
    },
    "default": { ...definition },
    "network_1": { ...definition },
    "network_2": { ...definition },
    "network_3": { ...definition }
}

```

The options block contains global parameters that apply across all shield drawing:

- **`bannerHeight`**: height of each text banner
- **`bannerPadding`**: padding between each banner
- **`bannerTextColor`**: color to draw text banners above the shield
- **`bannerTextHaloColor`**: color to draw an outline around the text banner
- **`shieldFont`**: ordered list of fonts to use for shield text and banners. This project uses Noto Sans Condensed by default, hosted as a downloadable web font on [another repository](https://github.com/osm-americana/web-fonts).
- **`shieldSize`**: "standard" size to use for shields in 1x pixels. However, some shields may diverge, for example, drawn diamond shields are drawn slightly larger for visual similarity with squares.

You should create one definition entry for each network. The entry key must match the encoded `network` value exactly. The "default" network defines what should be drawn if there's no definition for a particular network. A network definiton can contain any combination of the following parameters:

```json
{
  "textColor": "black",
  "textHaloColor": "white",
  "padding": {
    "left": 3,
    "right": 3,
    "top": 3,
    "bottom": 3
  },
  "spriteBlank": ["name_of_image_2", "name_of_image_3", "name_of_image_4"],
  "noref": {
    "spriteBlank": "name_of_image_noref"
  }
  "shapeBlank": {
    "drawFunc": "pentagon",
    "params": {
      "pointUp": false,
      "yOffset": 5,
      "sideAngle": 0,
      "fillColor": "white",
      "strokeColor": "black",
      "radius1": 2,
      "radius2": 2
    }
  },
  "banners": ["ALT"],
  "bannerMap": {
    "ThisNetwork:Truck": ["TRK"],
    "ThisNetwork:Truck:Bypass": ["TRK", "BYP"]
  },
  "bannerTextColor": "#000",
  "bannerTextHaloColor": "#FFF",
  "textLayout": {
    "constraintFunc": "roundedRect",
    "options": {
      "radius": 2
    }
  },
  "colorLighten": "#006747",
  "overrideByRef": {
    "REF": {
      "spriteBlank": "special_case_image",
      "textColor": "#003f87",
      "colorLighten": "#003f87"
    }
  },
  "refsByName": {
    "Audubon Parkway": "AU"
  },
  "overrideByName": {
    "Merritt Parkway": {
      "spriteBlank": "shield_us_ct_parkway_merritt"
    }
  }
}
```

### Shield property descriptions

- **`textColor`**: determines what color to draw the `ref` on the shield.
- **`textHaloColor`**: color to draw a knockout halo around the `ref` text.
- **`padding`**: padding around the `ref`, which allows you to squeeze the text into a smaller space within the shield.
- **`spriteBlank`**: specify the name of an image in the sprite sheet to use as the shield background. This can either be a single string or an array of strings if there are multiple options for different width.
  - If `spriteBlank` is an array of strings, they must be ordered from narrowest to widest, and the filenames must be suffixed with a consecutive range of integers, representing the optimal number of characters to display in each icon.
- **`noref`**: specify alternate attributes to apply in the event that no `ref` is supplied. This allows you to use one graphic for numbered routes and a separate unitary graphic for non-numbered routes within the same network. Supports **`spriteBlank`**, **`colorLighten`**, and **`colorDarken`**.
- **`shapeBlank`**: specify that a shield should be drawn as a common shape (rectangle, ellipse, pentagon, etc), with colors and dimensions as specified. See the [drawn shield shapes](#defining-drawn-shield-shapes) section for available drawing options.
- **`banners`**: specify that one or more short text strings (up to 4 characters) should be drawn above the shield. This is specified as an array, and text will be drawn in order from top to bottom. Below is an example of bannered shields with up to three banners:

![Bannered routes near Downington, PA](https://wiki.openstreetmap.org/w/images/f/f8/Downington_bannered_routes_Americana.png)

- **`bannerMap`**: map other network IDs onto this definition with their own banner labels. See [Sharing bannered networks with `bannerMap`](#sharing-bannered-networks-with-bannermap).
- **`bannerTextColor`**: specify the color of the banner text.
- **`bannerTextHaloColor`**: specify the color of the banner knockout halo.
- **`textLayout`**: specify how text should be inscribed within the padded bounds of the shield. The text will be drawn at the maximum size allowed by this constraint. See the [text layout functions](#text-layout-functions) section for text layout options.
- **`colorLighten`**: specify that the shield artwork should be lightened (multiplied) by the specified color. This means that black areas will be recolor with this color and white areas will remain the same. Alpha values will remain unmodified.
- **`colorDarken`**: specify that the shield artwork should be darkened by the specified color. This means that white areas will be recolor with this color and black areas will remain the same. Alpha values will remain unmodified.
- **`overrideByRef`**: specify that a specific `ref` within a `network` should have different shield properties than other routes in the network, with one entry per special-case `ref`. Supported options are **`spriteBlank`**, **`textColor`**, and **`colorLighten`**.
- **`refsByName`**: specify that a `name` with the specified key should be treated as a `ref` with the specified value.
- **`ref`**: specify that all shields in this network should be drawn with the specified `ref` value.
- **`overrideByName`**: specify that particular `name` should use a specific **`spriteBlank`** which differs from the rest of the network.

### Sharing bannered networks with `bannerMap`

Many routes are bannered variants of a base network (truck, alternate, bypass, business, and so on). Those variants usually share the same shield artwork and layout; only the labels above the shield differ. Instead of copying the full definition for every variant, put a **`bannerMap`** on the base network:

```json
"US:TX": {
  "shapeBlank": {
    "drawFunc": "roundedRectangle",
    "params": {
      "fillColor": "white",
      "strokeColor": "black",
      "radius": 2
    }
  },
  "textColor": "black",
  "bannerMap": {
    "US:TX:Truck": ["TRK"],
    "US:TX:Alternate": ["ALT"],
    "US:TX:Truck:Bypass": ["TRK", "BYP"]
  }
}
```

When the shield specification loads, Trailblazer expands each `bannerMap` entry into its own network definition: a copy of the parent with **`banners`** set to the listed labels. The parent network itself is unchanged (it only gets banners if it also sets **`banners`**).

- Keys must match the encoded `network` values your style uses for those routes.
- Values are the same short strings as **`banners`** (typically up to 4 characters), drawn from top to bottom.
- This is equivalent to separate network entries that each call `banneredShield` / set **`banners`**, but keeps the shared artwork and layout in one place.

### Handling special case networks

The shield specification allows for the handling of special cases. For example, suppose you want special shields for the [Kentucky Parkway System](https://en.wikipedia.org/wiki/List_of_parkways_and_named_highways_in_Kentucky). That network used a particularly ugly set of shields that looked something like this:

![Western Kentucky Parkway shield](https://upload.wikimedia.org/wikipedia/en/d/db/Western_Kentucky_Parkway_fair_use.svg)

You might instead draw a series of shields that use two-letter codes to represent each of the Parkways, so that it would look like this:

![Kentucky parkways](https://wiki.openstreetmap.org/w/images/d/da/Kentucky_parkway_Americana.png)

However, these two-letter codes weren't actually used as route numbers on shields, so it wasn't appropriate to add them to the `ref=*` tag in OpenStreetMap. Instead, use the `refsByName` property to define what two-letter code is assigned to each named route as follows:

```json
  "US:KY:Parkway": {
    "spriteBlank":"shield_us_ky_parkway",
    "textColor":"#003f87",
    "padding": {
      "left":2,
      "right":2,
      "top":2,
      "bottom":6
    },
    "refsByName": {
      "Audubon Parkway":"AU",
      "Bluegrass Parkway":"BG",
      "Bluegrass Pkwy":"BG",
      "Cumberland Parkway":"LN",
      "Cumberland Pkwy":"LN",
      "Hal Rogers Parkway":"HR",
      "Hal Rogers Pkwy":"HR",
      "Mountain Parkway":"MP",
      "Mountain Pkwy":"MP",
      "Purchase Parkway":"JC",
      "Purchase Pkwy":"JC",
      "Western Kentucky Parkway":"WK",
      "Western Kentucky Pkwy":"WK"
    }
  },

```

Another special case is when select routes within a network need to be styled differently. For example, [Georgia State Route 520](https://en.wikipedia.org/wiki/Georgia_State_Route_520) is signed with a green-colored shield, while the default color for Georgia state highways is black. The shield assembly below shows an intersection and concurrency with both styles of Georgia state route:

![Georgia Route 520](https://upload.wikimedia.org/wikipedia/commons/4/4f/GA_green_route_concurrency.png)

This effect can be achieved by overriding the text and sprite color in the route definition as follows. For multiple special case refs, add multiple entries.

```json
"US:GA": {
  "spriteBlank": ["shield_us_ga_2", "shield_us_ga_3"],
  "textColor": "black",
  "overrideByRef": {
    "520": {
      "textColor": "#006747",
      "colorLighten": "#006747"
    }
  }
}
```

In this example, the two `shield_us_ga_...` sprite blanks represent the narrow and wide versions of the Georgia state route shield, and are colored black with white fill. This results in the following:

![Georgia State Route 520 Concurrency](https://wiki.openstreetmap.org/w/images/0/0b/Columbs_georgia_concurrency.png)

Finally, the last special case is when one _named_ route in a network requires a different shield from other routes in the network. For example, the Merritt Parkway in Connecticut is tagged in OSM as `network=US:CT:Parkway` + `name=Merritt Parkway`. There are also two additional parkways in Connecticut tagged the same way. However, only the Merritt Parkway has a shield. Thus, we can define the `US:CT:Parkway` as an empty definition with an exception for a route named `Merritt Parkway`:

```json
"US:CT:Parkway": {
  "overrideByName" : {
    "Merritt Parkway": {
      "spriteBlank": "shield_us_ct_parkway_merritt",
    },
  }
}
```

The clip below shows the result where the Merritt Parkway (concurrent with CT-15) ends and the Wilbur Cross Parkway (name but no shield) begins:

![Merritt Parkway Shield](https://wiki.openstreetmap.org/w/images/3/37/Ct_parkway_shield.png)

### Text layout functions

Text is laid out on shields in accordance with the specified `textLayout` value. The text will be drawn, measured, and expanded until it hits the edge of a text layout constraint. For example, an `ellipse` constraint would fill a padded shield like this, with the text drawn from the center and expanding until it reaches the ellipse:

![Ellipse constraint](https://upload.wikimedia.org/wikipedia/commons/7/72/Ellipse_constraint.png)

Not all constraints are center-specified. For example, the `southHalfEllipse` constraint would grow from the top of the shield as follows:

![South half-ellipse constraint](https://upload.wikimedia.org/wikipedia/commons/6/62/South_half-ellipse_constraint.png)

The supported text constraints are:

- `diamond`
- `ellipse`
- `rect`
- `roundedRect`
- `southHalfEllipse`
- `triangleDown`

### Defining drawn shield shapes

If `shapeBlank` is specified, the shield is drawn as a vector shape. In JSON you only set `drawFunc` and a `params` object (plus normal shield fields like `padding` and `textLayout`):

```json
"shapeBlank": {
  "drawFunc": "roundedRectangle",
  "params": {
    "fillColor": "white",
    "strokeColor": "black",
    "radius": 2
  }
}
```

Samples below (`npm run docs:shape-samples`) show each built-in `drawFunc`. Several looks can share one `drawFunc` by changing `params` (a home plate is just a `pentagon` with vertical sides). Where a note mentions `sideAngle`, the JSON value is in **radians**.

| Sample                                                                                                      | `drawFunc`          | What it draws                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| ![](media/shapes/circle.svg) ![](media/shapes/oval.svg)                                                     | `ellipse`           | A circle when width equals height; leave `rectWidth` unset to grow wider with longer refs.                                              |
| ![](media/shapes/rounded-rectangle.svg)                                                                     | `roundedRectangle`  | A rectangle with rounded corners (`radius`, default 2).                                                                                 |
| ![](media/shapes/pill.svg)                                                                                  | `pill`              | A stadium / capsule: straight sides with fully rounded ends.                                                                            |
| ![](media/shapes/diamond.svg)                                                                               | `diamond`           | A diamond (square rotated on its point).                                                                                                |
| ![](media/shapes/triangle-down.svg)                                                                         | `triangle`          | A triangle; set `pointUp` to flip which way the tip faces.                                                                              |
| ![](media/shapes/trapezoid-down.svg) ![](media/shapes/trapezoid-up.svg)                                     | `trapezoid`         | A trapezoid; `shortSideUp` picks which base is shorter, `sideAngle` how steep the sides lean.                                           |
| ![](media/shapes/escutcheon-down.svg)                                                                       | `escutcheon`        | A shield with a curved bottom tip; raise `yOffset` for a deeper point.                                                                  |
| ![](media/shapes/fishhead-down.svg)                                                                         | `fishhead`          | A fishhead / arrowhead plaque; set `pointUp` to flip the tip.                                                                           |
| ![](media/shapes/pentagon-up.svg) ![](media/shapes/home-plate-down.svg) ![](media/shapes/home-plate-up.svg) | `pentagon`          | A five-sided shield. Lean the sides with `sideAngle`, or set it to `0` for a home-plate shape; `pointUp` flips the flat vs pointed end. |
| ![](media/shapes/hexagon-vertical.svg)                                                                      | `hexagonVertical`   | A hexagon with points on top and bottom; `yOffset` controls how deep those points are.                                                  |
| ![](media/shapes/hexagon-horizontal.svg)                                                                    | `hexagonHorizontal` | A hexagon with points on the left and right; `sideAngle` controls how sharp those side points are.                                      |
| ![](media/shapes/octagon-vertical.svg)                                                                      | `octagonVertical`   | An octagon; combine `yOffset` and `sideAngle` to shape the cut corners.                                                                 |

Want labels above a shield (ALT, TRK, and so on)? That is the separate `banners` field, not a `drawFunc` (see [Banners](#banners)). Example: ![](media/shapes/bannered-pill.svg)

#### JavaScript helper functions

If you build shield definitions in JavaScript or TypeScript, the `*Shield` helpers return a full network definition (`shapeBlank`, `padding`, `textLayout`, and `textColor`) so you do not have to spell those out by hand. They are not part of the JSON schema; calling a helper just produces ordinary definition objects.

| Helper                    | `drawFunc`          | Notes                                        |
| ------------------------- | ------------------- | -------------------------------------------- |
| `circleShield`            | `ellipse`           | Fixed width 20 (circle).                     |
| `ovalShield`              | `ellipse`           | Optional variable `rectWidth`.               |
| `roundedRectShield`       | `roundedRectangle`  |                                              |
| `pillShield`              | `pill`              |                                              |
| `diamondShield`           | `diamond`           |                                              |
| `triangleDownShield`      | `triangle`          | `pointUp: false`.                            |
| `trapezoidDownShield`     | `trapezoid`         | Short side down; `sideAngle` in **degrees**. |
| `trapezoidUpShield`       | `trapezoid`         | Short side up; `sideAngle` in **degrees**.   |
| `escutcheonDownShield`    | `escutcheon`        |                                              |
| `fishheadDownShield`      | `fishhead`          |                                              |
| `pentagonUpShield`        | `pentagon`          | Point up; `sideAngle` in **degrees**.        |
| `homePlateDownShield`     | `pentagon`          | `sideAngle: 0`, point down.                  |
| `homePlateUpShield`       | `pentagon`          | `sideAngle: 0`, point up.                    |
| `hexagonVerticalShield`   | `hexagonVertical`   |                                              |
| `hexagonHorizontalShield` | `hexagonHorizontal` | `sideAngle` in **degrees**.                  |
| `octagonVerticalShield`   | `octagonVertical`   | `sideAngle` in **degrees**.                  |
| `banneredShield`          | _(same as base)_    | Copies a definition and sets `banners`.      |
| `paBeltShield`            | `paBelt`            | Custom graphic (see below).                  |
| `bransonRouteShield`      | `branson`           | Custom graphic (see below).                  |

Example: this helper call:

```js
import { roundedRectShield } from "@americana/trailblazer";

const def = roundedRectShield("#ffffff", "#000000", "#000000", undefined, 2);
```

produces the same definition object you would write in JSON as:

```json
{
  "shapeBlank": {
    "drawFunc": "roundedRectangle",
    "params": {
      "fillColor": "#ffffff",
      "strokeColor": "#000000",
      "radius": 2
    }
  },
  "textLayout": {
    "constraintFunc": "roundedRect",
    "options": { "radius": 2 }
  },
  "padding": { "left": 3, "right": 3, "top": 3, "bottom": 3 },
  "textColor": "#000000"
}
```

#### `shapeBlank.params` options

Each option below is illustrated with samples from `npm run docs:shape-samples`. Names are the ones on `ShapeBlankParams` (not older wiki synonyms like `fill` / `outline`).

##### `fillColor` / `strokeColor`

Interior and outline colors. `textColor` on the shield definition is separate.

| ![](media/shapes/param-colors-default.svg)       | ![](media/shapes/param-colors-filled.svg)        |
| ------------------------------------------------ | ------------------------------------------------ |
| `fillColor: "#ffffff"`, `strokeColor: "#000000"` | `fillColor: "#003f87"`, `strokeColor: "#ffd200"` |

##### `outlineWidth`

Outline thickness in CSS pixels (default `1`).

| ![](media/shapes/param-outline-1.svg) | ![](media/shapes/param-outline-4.svg) |
| ------------------------------------- | ------------------------------------- |
| `outlineWidth: 1`                     | `outlineWidth: 4`                     |

##### `rectWidth`

Omit for variable width (grows with the ref, clamped between the library min/max). Set a number for a fixed blank width.

| ![](media/shapes/param-rectwidth-var-short.svg) | ![](media/shapes/param-rectwidth-var-long.svg) |
| ----------------------------------------------- | ---------------------------------------------- |
| variable, ref `5`                               | variable, ref `1234`                           |

| ![](media/shapes/param-rectwidth-fixed-narrow.svg) | ![](media/shapes/param-rectwidth-fixed-wide.svg) |
| -------------------------------------------------- | ------------------------------------------------ |
| `rectWidth: 16`                                    | `rectWidth: 34`                                  |

##### `radius`

Single corner radius for `roundedRectangle`, `diamond`, `triangle`, trapezoids, hex/octagon, and similar.

| ![](media/shapes/param-radius-0.svg) | ![](media/shapes/param-radius-6.svg) |
| ------------------------------------ | ------------------------------------ |
| `radius: 0`                          | `radius: 6`                          |

##### `radius1` / `radius2`

On `pentagon` (including home-plate style with `sideAngle: 0`): `radius1` is the pointed end, `radius2` is the flat end.

| ![](media/shapes/param-radius1-sharp.svg) | ![](media/shapes/param-radius1-round.svg) |
| ----------------------------------------- | ----------------------------------------- |
| `radius1: 0` (sharp point)                | `radius1: 8`                              |

| ![](media/shapes/param-radius2-sharp.svg) | ![](media/shapes/param-radius2-round.svg) |
| ----------------------------------------- | ----------------------------------------- |
| `radius2: 0` (sharp flat corners)         | `radius2: 8`                              |

##### `yOffset`

How far top and/or bottom edges cut in toward a point. Higher means a deeper tip. Used by `escutcheon`, `pentagon`, `hexagonVertical`, and `octagonVertical`.

Escutcheon:

| ![](media/shapes/param-yoffset-escutcheon-2.svg) | ![](media/shapes/param-yoffset-escutcheon-14.svg) |
| ------------------------------------------------ | ------------------------------------------------- |
| `yOffset: 2`                                     | `yOffset: 14`                                     |

Vertical hexagon:

| ![](media/shapes/param-yoffset-hexv-2.svg) | ![](media/shapes/param-yoffset-hexv-4.svg) |
| ------------------------------------------ | ------------------------------------------ |
| `yOffset: 2`                               | `yOffset: 4`                               |

Pentagon tip:

| ![](media/shapes/param-yoffset-pentagon-4.svg) | ![](media/shapes/param-yoffset-pentagon-8.svg) |
| ---------------------------------------------- | ---------------------------------------------- |
| `yOffset: 4`                                   | `yOffset: 8`                                   |

##### `sideAngle`

How far the sides lean from vertical (**radians** in JSON `params`). Used by `trapezoid`, `pentagon`, `hexagonHorizontal`, and `octagonVertical`.

Trapezoid:

| ![](media/shapes/param-sideangle-trap-5.svg) | ![](media/shapes/param-sideangle-trap-15.svg) |
| -------------------------------------------- | --------------------------------------------- |
| 5°                                           | 15°                                           |

Horizontal hexagon:

| ![](media/shapes/param-sideangle-hexh-15.svg) | ![](media/shapes/param-sideangle-hexh-40.svg) |
| --------------------------------------------- | --------------------------------------------- |
| 15°                                           | 40°                                           |

Pentagon with slanted sides:

| ![](media/shapes/param-sideangle-pentagon-0.svg) | ![](media/shapes/param-sideangle-pentagon-20.svg) |
| ------------------------------------------------ | ------------------------------------------------- |
| 0°                                               | 20°                                               |

##### `pointUp`

Whether the pointed end is on top. Applies to `triangle`, `pentagon` / home-plate, and `fishhead`.

Triangle:

| ![](media/shapes/param-pointup-triangle-false.svg) | ![](media/shapes/param-pointup-triangle-true.svg) |
| -------------------------------------------------- | ------------------------------------------------- |
| `pointUp: false`                                   | `pointUp: true`                                   |

Fishhead:

| ![](media/shapes/param-pointup-fishhead-false.svg) | ![](media/shapes/param-pointup-fishhead-true.svg) |
| -------------------------------------------------- | ------------------------------------------------- |
| `pointUp: false`                                   | `pointUp: true`                                   |

##### `shortSideUp`

Trapezoid only: which base is shorter.

| ![](media/shapes/param-shortsideup-false.svg) | ![](media/shapes/param-shortsideup-true.svg) |
| --------------------------------------------- | -------------------------------------------- |
| `shortSideUp: false` (short side down)        | `shortSideUp: true` (short side up)          |

##### Banners

Not a `params` field. Set `banners` on the shield definition to draw short labels above the blank. Prefer ≤3 characters so they stay readable at shield size. Optional `bannerTextColor` overrides the global `options.bannerTextColor`.

| ![](media/shapes/param-banners-one.svg) | ![](media/shapes/param-banners-two.svg) |
| --------------------------------------- | --------------------------------------- |
| `"banners": ["ALT"]`                    | `"banners": ["ALT", "TRK"]`             |

| ![](media/shapes/param-banners-color-black.svg) | ![](media/shapes/param-banners-color-red.svg) |
| ----------------------------------------------- | --------------------------------------------- |
| `bannerTextColor: "#000000"`                    | `bannerTextColor: "#bf2033"`                  |

##### `colorLighten` / `colorDarken`

These recolor **sprite** blanks (`spriteBlank`), not drawn `shapeBlank` shapes. Black pixels become `colorLighten`; white pixels become `colorDarken`. For example, historic US routes (including Route 66) can use Pantone 469 brown (`#693f23`) as `colorLighten`:

| ![](media/shapes/param-colorlighten-plain.png) | ![](media/shapes/param-colorlighten-brown.png)  | ![](media/shapes/param-colordarken-blue.png)   |
| ---------------------------------------------- | ----------------------------------------------- | ---------------------------------------------- |
| plain black/white badge                        | `colorLighten: "#693f23"` (+ brown `textColor`) | `colorDarken: "#003f87"` (+ white `textColor`) |

```ts
{
  spriteBlank: ["shield_badge_2", "shield_badge_3"],
  textColor: "#693f23",
  colorLighten: "#693f23",
  padding: { left: 8, right: 8, top: 10, bottom: 12 },
}
```

### Custom shield graphics

Besides the stock shapes, you can register a custom `drawFunc`. Bundled examples (same JSON shape, just a different `drawFunc` name):

| Sample                        | `drawFunc` | Use                                                                                                       |
| ----------------------------- | ---------- | --------------------------------------------------------------------------------------------------------- |
| ![](media/shapes/pa-belt.svg) | `paBelt`   | [Allegheny County belt](https://en.wikipedia.org/wiki/Allegheny_County_belt_system) icon (no route text). |
| ![](media/shapes/branson.svg) | `branson`  | Branson, Missouri colored route plaque (no route text).                                                   |

See [`src/custom_shields.ts`](src/custom_shields.ts) for how those register with `registerDrawFunction`.

## Development

### Tests

Install dependencies, then run the Mocha suite:

```sh
npm ci
npm test
```

Headless shield rendering tests use [`canvas`](https://www.npmjs.com/package/canvas). On Linux you may need the usual Cairo/Pango system packages before `npm ci` succeeds.

### Shape sample SVGs

Drawn-shield illustrations in this README live under `media/shapes/`. Regenerate them after changing drawing helpers or the sample script:

```sh
npm run docs:shape-samples
```

### Test coverage

Coverage is collected with [c8](https://github.com/bcoe/c8) over the TypeScript sources under `src/`.

```sh
npm run test:coverage
```

This prints a summary in the terminal and writes a full HTML report to `coverage/` (gitignored). On pull requests, CI also:

- posts the coverage summary on the Actions job summary page (visible from the Checks tab)
- uploads the HTML report as a `coverage-report` workflow artifact

## Documentation

See [TypeDoc generated documentation](https://osm-americana.github.io/trailblazer/) for detailed API information.
