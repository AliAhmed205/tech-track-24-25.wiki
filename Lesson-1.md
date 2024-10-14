#### 14/10/2024
### Welcome to the Tech-track 

Today, Danny and Laura kicked off the tech track. We went over the program, discussing everything we’ll be doing in the coming weeks. The goal is to come up with a concept (involving data) by Friday, which we’ll later use during this track in D3.js and build our application using the SvelteKit framework. 

### Week 1 Assignments 
The assignments for week 1 were ready in the tech track repository: the **ComplexObject** and **Countries** tasks. We were actually supposed to get an explanation about `map()` tomorrow, but most people were already using it. I also used it to extract the objects from the `const data` and apply what was needed.

### My ComplexObjects code
```JS
function transformArrOfObj(myData) {
  /* Write your functionality here and return the result */
  return myData.map(person =>{
    
    const name = person.name.charAt(0).toUpperCase() + person.name.slice(1).toLowerCase()
    const age = Number(person.age)
    const residence = person.residence.charAt(0).toUpperCase() + person.residence.slice(1).toLowerCase
    const job = person.work.employer

    return { name, age, residence, job }
  })
}

console.log(transformArrOfObj(data))

```


### Countries
I found this assignment more challenging. It involved two JavaScript files, countries.js and script.js. The script.js file contained the tasks. These were the tasks:

### Write a function normalizeCountry() that addresses formatting issues in the objects within the countries array.
#### Requirements:
* The function should accept one parameter myCountry, which is an object with the same structure as the objects in the countries array.
* The function must return an object with the same structure as the objects in the countries array, but with the following adjustments:
* The population attribute should be formatted as an integer.
* The income attribute should be renamed to avgIncome and its value should be formatted to two decimal places.
* The lifeExpectancy attribute's value should also be formatted to two decimal places.
```JS
function normalizeCountry(myCountry) {
  // here your code

    const avgIncome = Math.round(myCountry.income * 100) / 100
    
    // I chose to round the age expectancy since that made more sense. 
    const lifeExp = Math.round(myCountry.lifeExpectancy)

  return { "avgIncome": avgIncome, "lifeExp": lifeExp}
}
```

### Fill array southAsianCountries with  the objects of array countries representing countries in South Asia

```JS
let southAsianCountries = []; 

function southAsianCountriesFunction(myCountry) {
  return myCountry.filter(southAsian => 
    southAsian.region === "South Asia");
}

southAsianCountries = southAsianCountriesFunction(countries);

console.log(southAsianCountries)
```

### calculate the total population of South Asia
```JS

let southAsianPopulation

function calculateSouthAsianPopulation(myCountries) {
  return myCountries.reduce((total, country) => {
      return total + Math.round(country.population)
  }, 0)
}

southAsianPopulation = calculateSouthAsianPopulation(southAsianCountries);
// Source for reduce(): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce

console.log(southAsianPopulation)
```

### calculate the maximum life expectancy of a country in South Asia
```JS

let southAsianMaxLifeExpectancy

function southAsianMaxLifeExpectancyFunction(myCountries){
  return myCountries.reduce((max, country) => {
    return Math.max(max, Math.round(country.lifeExpectancy))
  }, 0)
}


southAsianMaxLifeExpectancy = southAsianMaxLifeExpectancyFunction(southAsianCountries)
// Source for Math.max: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max

console.log(southAsianMaxLifeExpectancy)
```

