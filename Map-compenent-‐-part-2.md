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

## <img width="2%" src="https://github.com/user-attachments/assets/2f69bc35-43df-466c-89cd-6300783e9b10" alt="Cursor"/> showSelectedCountry() 


This function enables interactive selection and visualization of countries on an SVG map. The initMap function initializes the map with an SVG element and a path generator for calculating country boundaries. The showSelectedCountry function handles country selection: if the currently selected country is clicked again, it resets the map's view and restores all countries' opacity. If a new country is clicked, it highlights the selected country, dims others, and zooms into its boundaries by adjusting the SVG viewBox with a smooth transition. This allows for dynamic highlighting and zooming on the map.

<img width="50%" alt="Scherm­afbeelding 2024-11-28 om 04 42 48" src="https://github.com/user-attachments/assets/8a5f4089-681f-483f-b0d6-bb5244c6f0cb">



