# <img width="1.8%" src="https://github.com/user-attachments/assets/40580d89-641f-4b61-b72b-d26e07440ea4" alt="Svelte-icon"/> Map - Part 2

## 📍 Adding the capital

It was time to add another new feature. Since I successfully fetched the countries and their respective time zones, I decided to include the capital city of each country. This would also allow me to show the local time for the capital, making it easier to pinpoint the time zone difference in larger countries. For example, the capital of the United States would simply be "Washington D.C."

However, this turned out to be easier said than done. The GeoJSON file did not include the capitals. Laura and I searched through the .json file and concluded that we’d need to integrate another API—one that provides both the latitude and longitude coordinates of a country as well as its capital city. 

Thanks to **Samayo** on GitHub, I was more than able to find the solution. However, no all countries were included, so I had to return an else-statement if a certain country wasn't included in the capital-city json.

```JS
  function fetchCountryCapital(countryId) {
    fetch(
      "https://raw.githubusercontent.com/samayo/country-json/refs/heads/master/src/country-by-capital-city.json"
    )
      .then((response) => response.json())
      .then((data) => {
        const country = data.find((item) => item.country === countryId);
        if (country) {
          selectedCity = country.city;
          fetchCoordinates(country.city);
        } else {
          selectedCity = `No capital found for ${countryId}`;
        }
      })
      .catch((error) => {
        console.error(
          "Er is een fout opgetreden bij het ophalen van de hoofdsteden:",
          error
        );
        selectedCity = "Error fetching capital city."; //
      });
  }
```

## 📍 Fetching the capital coordinates

`fetchCoordinates()` retrieves the geographical coordinates of a specified city using the OpenStreetMap Nominatim API. It makes an asynchronous HTTP GET request to the API, passing the city name as a query parameter and requesting the response in JSON format with detailed address information. Once the response is received and converted to JSON, the function checks if the data is valid and contains results. If so, it extracts the latitude (lat) and longitude (lon) from the first result and calls another function, fetchSunriseSunset, with these coordinates to get sunrise and sunset times

```JS
  async function fetchCoordinates(city) {
    const response = await fetch(
      `https://nominatim.openstreetmap.org/search?q=${city}&format=json&addressdetails=1`
    );
    const data = await response.json();
    if (data && data.length > 0) {
      const { lat, lon } = data[0];
      fetchSunriseSunset(lat, lon);
    } else {
      console.error("Kon geen locatie vinden voor de ingevoerde stad.");
    }
  }
```

Thanks to **Samayo** on GitHub, I was more than able to find the solution. However, no all countries were included, so I had to return an else-statement if a certain country wasn't included in the capital-city json.

```JS
  function fetchCountryCapital(countryId) {
    fetch(
      "https://raw.githubusercontent.com/samayo/country-json/refs/heads/master/src/country-by-capital-city.json"
    )
      .then((response) => response.json())
      .then((data) => {
        const country = data.find((item) => item.country === countryId);
        if (country) {
          selectedCity = country.city;
          fetchCoordinates(country.city);
        } else {
          selectedCity = `No capital found for ${countryId}`;
        }
      })
      .catch((error) => {
        console.error(
          "Er is een fout opgetreden bij het ophalen van de hoofdsteden:",
          error
        );
        selectedCity = "Error fetching capital city."; //
      });
  }
```

## ☀️ Sunset API

With all the country data in place, it was time to integrate the sunset API. This needed to work alongside the capital API, as the Sunset API relied on the same values for the capital's name.

```JS
  async function fetchSunriseSunset(latitude, longitude) {
    try {
      const response = await fetch(
        `${SUNRISE_SUNSET_API_URL}?lat=${latitude}&lng=${longitude}&timezone=UTC`
      );
      const data = await response.json();

      if (data.status === "OK") {
        await fetchTimeZone(latitude, longitude);
        const sunriseUTC = parseTimeToUTC(data.results.sunrise);
        const sunsetUTC = parseTimeToUTC(data.results.sunset);

        try {
          const localSunrise = new Date(
            sunriseUTC.toLocaleString("en-US", { timeZone: timezone })
          );
          const localSunset = new Date(
            sunsetUTC.toLocaleString("en-US", { timeZone: timezone })
          );

          sunrise = localSunrise.toLocaleTimeString("en-US", {
            hour: "2-digit",
            minute: "2-digit",
            hour12: true,
          });

          sunset = localSunset.toLocaleTimeString("en-US", {
            hour: "2-digit",
            minute: "2-digit",
            hour12: true,
          });
        } catch (error) {
          console.error("Fout bij omzetten van tijd:", error);
        }
      } else {
        console.error(
          "Kon zonsopgang/zonsondergang gegevens niet ophalen:",
          data
        );
      }
    } catch (error) {
      console.error("Er ging iets mis:", error);
    }
  }
```
<img width="40%" alt="Scherm­afbeelding 2024-11-28 om 04 35 27" src="https://github.com/user-attachments/assets/f436f413-b84f-4966-8b81-3eea4a2879dc">

## <img width="3%" src="https://github.com/user-attachments/assets/2f69bc35-43df-466c-89cd-6300783e9b10" alt="Cursor"/> showSelectedCountry() 


This function enables interactive selection and visualization of countries on an SVG map. The initMap function initializes the map with an SVG element and a path generator for calculating country boundaries. The showSelectedCountry function handles country selection: if the currently selected country is clicked again, it resets the map's view and restores all countries' opacity. If a new country is clicked, it highlights the selected country, dims others, and zooms into its boundaries by adjusting the SVG viewBox with a smooth transition. This allows for dynamic highlighting and zooming on the map.

<img width="50%" alt="Scherm­afbeelding 2024-11-28 om 04 42 48" src="https://github.com/user-attachments/assets/8a5f4089-681f-483f-b0d6-bb5244c6f0cb">

```JS
import { select } from "d3";

let selectedCountry = null;
let svgElement, cardPathGenerator;


export function initMap(svg, pathGenerator) {
  svgElement = svg;
  cardPathGenerator = pathGenerator;
}

export function showSelectedCountry(d) {
  if (selectedCountry === d) {

    svgElement.selectAll("path.country")
              .style("opacity", 1);

    svgElement.transition().duration(500).attr("viewBox", `${0} ${0} ${svgElement.attr("width")} ${svgElement.attr("height")}`);
    selectedCountry = null;
    console.log(d.properties);
    console.log(sunset)
    
  } else {
    svgElement.selectAll("path.country").style("opacity", (country) => (country === d ? 1 : 0)).style("display", (country) => d ? "block" : 'none');

    const [[x0, y0], [x1, y1]] = cardPathGenerator.bounds(d);
    const countryBreedte = x1 - x0;
    const countryHoogte = y1 - y0;

    const scaleFactor = 1.5; 
    const viewBoxX = x0 - (countryBreedte * (scaleFactor - 1)) / 2;
    const viewBoxY = y0 - (countryHoogte * (scaleFactor - 1)) / 2;

    svgElement
      .transition()
      .duration(500)
      .attr("viewBox", `${viewBoxX} ${viewBoxY} ${countryBreedte * scaleFactor} ${countryHoogte * scaleFactor}`);
    
    selectedCountry = d;
  }
}
```


## 🪳 Selecting a country bug

Another bug showed up with the container displaying the time. Since D3 doesn’t have a built-in toggle click (unlike a class toggle), a second click on a country (to zoom out) didn’t reset the container showing the sunrise and sunset times to its original state. Laura and I worked through the issue step by step to identify the cause of the bug.


```svelte
<div class="sun-info">
  {#if sunrise && sunset}
  <h2><strong></strong>  📍 {selectedCountry}</h2>
  <h3><strong></strong> {selectedCity}</h3>
  <h4>Local Time: {localTime}</h4>
    <p><img src="/images/sunrise.svg" alt="Sunrise" /> <strong>Sunrise</strong>  {sunrise}</p>
    <p><img src="/images/sunset.svg" alt="Sunset" /> <strong>Sunset</strong>  {sunset}</p>
  {:else}
    <p>
      Click on a country to see its sunrise, sunset, capital and local time.
    </p>
  {/if}
</div>
```

The if-condition checks whether both sunrise and sunset are truthy values. If they are, the block displaying the selected country's details (such as the name, city, local time, sunrise, and sunset) is shown. Once these values are set (e.g., after clicking on a country), the condition remains true, and the content reflecting the selected country's information persists.

When zooming out or deselecting the country, the else block (with the default message "Click on a country to see its sunrise, sunset, capital, and local time.") is not triggered because the sunrise and sunset variables are not reset to a falsy state. This explains why the message doesn't revert back. 


To fix this, we had to look at the D3 code where the function is called. I had to explicitly reset sunrise and sunset to a falsy values like `null` when "deselecting" a country.

```js
     svgElement
          .selectAll("path.country") 
          .data(countries) 
          .join("path") 
          .attr("class", "country") 
          .attr("d", cardPathGenerator) 
          .attr("fill", "lightgreen") 
          .attr("stroke", "black") 
          .on("click", (event, country) => {
            showSelectedCountry(country); 
            sunrise = null; 
            selectedCountry = countryNames[country.id]; 
            fetchCountryCapital(countryNames[country.id]); 
          });
```

Yet this approach wouldn’t work because resetting sunrise = `null` after calling `showSelectedCountry(country)` doesn’t clear the sunrise value in time for the condition check in the Svelte template. The `showSelectedCountry` function updates the UI and sets the new country data, but if sunrise still holds a previous value when the template condition if (sunrise && sunset) is evaluated, the condition will return true, causing the country’s data to remain visible. Since the sunrise variable wasn’t cleared before the template rendered, it would prevent the default fallback message from being displayed, and the UI wouldn’t reset as expected.


Resetting sunrise = `null` before calling `showSelectedCountry(country)` ensures that the sunrise data is cleared before any new country is selected. This is important because if sunrise still holds a value from the previous country, the condition if `(sunrise && sunset)` in the code might evaluate as `true`, preventing the default message from being shown. By resetting `sunrise` first, I had to guarantee that the conditional block will properly switch to the fallback message when no valid `sunrise` and `sunset` data is available, allowing the UI to correctly reflect the state after a country is deselected or clicked again.

```js
     svgElement
          .selectAll("path.country") 
          .data(countries) 
          .join("path") 
          .attr("class", "country") 
          .attr("d", cardPathGenerator) 
          .attr("fill", "lightgreen") 
          .attr("stroke", "black") 
          .on("click", (event, country) => {
            sunrise = null; // Reset sunrise first
            showSelectedCountry(country); // Then update country-related data
            selectedCountry = countryNames[country.id]; 
            fetchCountryCapital(countryNames[country.id]); 
          });
```








