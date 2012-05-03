The compositing code is currently difficult to mesh with Carto.

## Representation in XML Structure

It's based on the `Style` XML element, which is currently a naive container
for rules.

See: [style.js](https://github.com/mapbox/carto/blob/master/lib/carto/tree/style.js).

One possible option would be to attach filters to symbolizers
rather than styles in Carto. This would lead to a syntax like

```css
#world {
  polygon-fill: #f00;
  polygon-filter: blur;
}
```

## Functions vs Keywords

The current syntax for filters like such:

    agg-stack-blur:rx=2,ry=2

    emboss blur

`agg-stack-blur` takes arguments, rx and ry, but the rest don't.
Should they be keywords, functions, or both?

mixed keyword / functions

```css
#world {
  polygon-fill: #f00;
  polygon-filter: agg-stack-blur(2, 2) emboss;
}
```

all functions

```css
#world {
  polygon-fill: #f00;
  polygon-filter: agg-stack-blur(2, 2) emboss();
}
```

This style of having function calls space-separated is consistent
with CSS transforms.
