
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

## function fetchTimezone

Using the Geonames API, I was able to get both the local time and the timezone for each country. I’m planning to link this to the ISO code by setting up a few conditions.


```js
async function fetchTimeZone(latitude, longitude) {
      const response = await fetch(`http://api.geonames.org/timezoneJSON?lat=${latitude}&lng=${longitude}&username=${GEO_NAMES_USERNAME}`);
      const data = await response.json();
      console.log("GeoNames Timezone Data:", data);  // Voeg deze regel toe voor debugging
      if (data && data.timezoneId) {
          timezone = data.timezoneId;  // Haal de tijdzone op (bijv. Europe/Amsterdam)
          console.log("Tijdzone:", timezone);  // Voeg deze regel toe voor debugging
          return timezone;
      } else {
          console.error("Kon de tijdzone niet ophalen.");
      }
  }
```

### About Geonames

The GeoNames geographical database is available for download free of charge under a creative commons attribution license. It contains over 25 million geographical names and consists of over 12 million unique features whereof 4.8 million populated places and 16 million alternate names. All features are categorized into one out of nine feature classes and further subcategorized into one out of 645 [feature codes](https://www.geonames.org/export/codes.html). ([more statistics ...](https://www.geonames.org/statistics/)).
The data is accessible free of charge through a number of [webservices](https://www.geonames.org/export/#ws) and a daily [database export](https://www.geonames.org/export/#dump).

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

# Mouseover Tooltip Bug Encounter.

After adding more details to the tooltip, I encountered an issue. Clicking on a country caused the tooltip's mouseover sensitivity to conflict with the fetched data, creating a bug where the hours from the first selected country persisted for all others. Laura and I worked together to track down the problem and quickly realized that the multiple event listeners in D3 were causing confusion about which action to prioritize.

Another issue came up with countries that have multiple time zones. For example, the US spans several time zones, which caused the tooltip hover to get stuck on "Loading...". I tried finding a way to display these countries properly, but the more I explored, the more complex it became. In the end, I decided to remove the tooltip altogether.

### If I had more time, I probably could have improved the tooltip and expanded its capabilities—both in terms of functionality and how it’s presented in the UI.



