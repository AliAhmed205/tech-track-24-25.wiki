
# <img width="19" src="https://github.com/user-attachments/assets/40580d89-641f-4b61-b72b-d26e07440ea4" alt="Svelte-icon"/> Map.svelte

This will be the component where I’ll use an SVG to draw the Earth, combining GeoJSON data for the map and TSV country codes for additional details. I also plan to incorporate the Mercator projection to render the map, as it’s a widely used projection suitable for this type of visualization. This setup will allow me to create an interactive, data-driven representation of the Earth, ready to be enhanced with additional features like zooming or highlighting regions.

I'll be using this projection:

### `projection = d3.geoNaturalEarth1().rotate(rotate)`

<img width="70%" src="https://github.com/user-attachments/assets/9b0d5ab0-6d12-47bb-a214-34b6da3e99e9" alt="Mercator-World-Map-projection"/>


## Drawing the map with D3

```svelte
   onMount(() => {

    svgElement = select(".kaart svg");
    WorldProjection = geoNaturalEarth1();
    cardPathGenerator = geoPath().projection(WorldProjection);

    initMap(svgElement, cardPathGenerator);

    Promise.all([
      tsv("https://unpkg.com/world-atlas@1.1.4/world/110m.tsv"),
      json("https://unpkg.com/world-atlas@1.1.4/world/110m.json"),
    ])
      .then(([countryData, geografischeData]) => {
        const countryNames = {};
        countryData.forEach((country) => {
          countryNames[country.iso_n3] = country.name;
        });

        const countries = feature(
          geografischeData,
          geografischeData.objects.countries
        ).features;

        svgElement
          .append("path")
          .datum({ type: "Sphere" })
          .attr("d", cardPathGenerator)

        svgElement
          .selectAll("path.country")
          .data(countries)
          .join("path")
      })
      .catch((fout) => {
        console.error("Fout bij het laden of verwerken van data:", fout);
      });
});

```

## Graticule-lines 

My map won’t have the graticule lines that come with geoNaturalEarth1. Since I want to match Earth’s colors, I looked into how to color the SVG.

```js 
        svgElement
          .append("path")
          .datum({ type: "Sphere" })
          .attr("d", cardPathGenerator)
          .attr("class", "Sphere")
          .style("fill", "url(#sphere-gradient)");  // A blue-ish gradient to replicate the ocean and its depths. 

        svgElement
          .selectAll("path.country")
          .data(countries)
          .join("path")
          .attr("class", "country")
          .attr("d", cardPathGenerator)
          .attr("fill", "lightgreen")
          .attr("stroke", "black");
```

 
<img width="70%" src="https://github.com/user-attachments/assets/15d8d476-5966-4a5b-a399-2327de1f8ed7" alt="colored-world"/>
<br>

I added a tooltip to show which country the user is hovering over. I’m planning to link the local time of that country to it.

```js
    landTooltip = select("body").append("div").attr("class", "tooltip");

.on("mouseover", async (event, land) => {
            landTooltip.style("visibility", "visible").text("Laden...");
            const landNaam = landNamen[land.id];
            const coords = land.geometry.coordinates[0][0]; 
            const tijdzoneData = await fetchTimeZone(coords[1], coords[0]); 
            if (tijdzoneData) {
              const { timezone, localTime } = tijdzoneData;
              landTooltip
                .text(`${landNaam}\nLokale tijd: ${localTime} (${timezone})`)
                .style("top", event.pageY + 10 + "px")
                .style("left", event.pageX + 10 + "px");
            }  
          })
          .on("mousemove", (event) => {
            landTooltip
              .style("top", event.pageY + 10 + "px")
              .style("left", event.pageX + 10 + "px");
          })
          .on("mouseout", () => {
            landTooltip.style("visibility", "hidden");
          })
```

<img width="50%" alt="Scherm­afbeelding 2024-11-27 om 22 54 39" src="https://github.com/user-attachments/assets/6259797b-ce98-4a99-8090-29721980bc8f">



