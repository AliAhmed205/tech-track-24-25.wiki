#### 15/10/2024
### Welcome to the Tech-track 

We started the class by revisiting yesterday's question, "Why are SVGs important?" Laura asked several students, including me, what we had found online. She pointed out that sources like Wikipedia and ChatGPT aren't considered proper sources, as they mainly present summarized information that originates from other places.


### .map() method
The map() method is an iterative method. It calls a provided callbackFn function once for each element in an array and constructs a new array from the results. 
<br>
<br>[source: mdn](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

### .filter() method
The filter() method is an iterative method. It calls a provided callbackFn function once for each element in an array, and constructs a new array of all the values for which callbackFn returns a truth value. Array elements which do not pass the callbackFn test are not included in the new array.
<br>
<br>[source: mdn](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)


### .reduce() method
The filter() method is an iterative method. It calls a provided callbackFn function once for each element in an array, and constructs a new array of all the values for which callbackFn returns a truthy value. Array elements which do not pass the callbackFn test are not included in the new array.
<br>
<br>[source: mdn](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)


### Country assignment script changes: 

```JS

let southAsianCountries = []
let southAsianPopulation
let southAsianMaxLifeExpectancy

// function normalizeCountry() fixes some secondary issues concerning the objects in array countries:
// parameter myCountry is an object with the same structure as objects in array country.
// function normalizeCountry() returns an object with the same structure of the objects in array countries, but
// where the value of the following attriubutes is formatted:
// attribute population is an integer, 
// the values of attributes income and lifeExpectancy show 2 decimals. 
// the name of attribute income is changed to avgIncome
function normalizeCountry(myCountry) {

    const countryName = myCountry.name
    const region = myCountry.region

    const income = Math.floor(myCountry.income)
    const avgIncome = Math.round(myCountry.income * 100) / 100

    const lifeExp = Math.round(myCountry.lifeExpectancy)

  return { "countryName": countryName, "region": region, "income": income,  "avgIncome": avgIncome, "lifeExp": lifeExp}
}

// format array countries
let normalizedCountries = countries.map(normalizeCountry)
console.log(normalizedCountries);




const countriesArray = countries.filter(country => country.name)

console.log(countriesArray)

// Fill array southAsianCountries with  the objects of array countries representing countries in South Asia
// 

// Explicit

// function southAsianCountriesFunction(myCountry) {
//   return myCountry.filter(southAsian => 
//     southAsian.region === "South Asia");
// }

// Implicit
const southAsianCountriesFunction = (country) => country.region === 'South Asia';


// southAsianCountries = southAsianCountriesFunction(countries);

southAsianCountries = countries.filter(southAsianCountriesFunction);

// calculate the total population of South Asia
// southAsianPopulation =

// Explicit

// function calculateSouthAsianPopulation(myCountries) {
//   return myCountries.reduce((total, country) => {
//       return total + Math.round(country.population)
//   }, 0)
// }

// Implicit 
const calculateSouthAsianPopulation = myCountries =>
  myCountries.reduce((total, { population }) => total + Math.round(population), 0);




southAsianPopulation = calculateSouthAsianPopulation(southAsianCountries);
// Source for reduce(): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce



// calculate the maximum life expectancy of a country in South Asia
// soutAsianMaxLifeExpectancy =

// function southAsianMaxLifeExpectancyFunction(myCountries){
//   return myCountries.reduce((max, country) => {
//     return Math.max(max, Math.round(country.lifeExpectancy))
//   }, 0)
// }

const southAsianMaxLifeExpectancyFunction = myCountries =>
  myCountries.reduce((max, { lifeExpectancy }) => Math.max(max, Math.round(lifeExpectancy)), 0);



southAsianMaxLifeExpectancy = southAsianMaxLifeExpectancyFunction(southAsianCountries)
// Source for Math.max: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max


console.log("South Asia")
console.log(southAsianCountries)
console.log(southAsianPopulation)
console.log(southAsianMaxLifeExpectancy)
```


