# <img width="1.8%" src="https://github.com/user-attachments/assets/40580d89-641f-4b61-b72b-d26e07440ea4" alt="Svelte-icon"/> Map - Part 2

## 📍 Adding the capital

It was time for another new function. Since fetching the countries and their respective timezones was success, I wanted to add the capital of each possible country. It would also make sense to add the local time of that specific capital to narrow down the timezone difference in some larger countries. So for the ``United States``, it would simply be ``Washington D.C.``. 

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