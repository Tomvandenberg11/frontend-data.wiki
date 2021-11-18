## SVG

SVG staat voor Scalable Vector Graphs. Dit houdt in dat de kwaliteit van de SVG altijd hetzelfde blijft. Hierdoor kunnen alle SVG's zo ver mogelijk ingezoomd worden zonder kwaliteit te verliezen. 

SVG's beginnen altijd in een `<svg>` tag. Hierin kunnen verschillende andere tags zitten, zoals `<circle>`, `<rect>`, `<g>`, of `<polygon>`. De positionering en groottes kunnen worden gedefinieerd in de tags zelf. De kleuren kunnen worden gedefinieerd in CSS.

Voorbeeld van een ster SVG:
```javascript
<svg width="300" height="200">
  <polygon points="100,10 40,198 190,78 10,78 160,198"
  style="fill:lime;stroke:purple;stroke-width:5;fill-rule:evenodd;" />
</svg>
```

De SVG's kunnen ook worden gemaakt in Illustrator of Sketch als `vector`, waarna de illustraties geexporteerd kunnen worden als SVG.