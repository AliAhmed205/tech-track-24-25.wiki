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