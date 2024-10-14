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

# Which problem was solved by designing SVG?

### What are SVGs? 
Scalable Vector Graphics (SVG) is a vector image format based on XML that defines two-dimensional graphics, allowing for interactivity and animation. Since 1999, the SVG specification has been an open standard established by the World Wide Web Consortium.

SVG images are created using vector graphics and stored as XML text files. This format enables images to be resized without any loss of quality, and SVG files can be searched, indexed, scripted, and compressed. These XML files can be created and edited using text or vector graphics editors, and they are compatible with most web browsers. While SVG is useful for images, it can also include scripts or CSS, which may introduce security risks like cross-site scripting attacks.
##### [Source: Wikipedia](https://en.wikipedia.org/wiki/SVG)

### What makes them unique? 
Delving deeper, the distinctiveness of SVG files lies in their use of mathematical equations. Each component of an SVG image—ranging from lines and curves to shapes—is represented by a mathematical formula, which allows for flawless scaling no matter the zoom level.

This ability to scale makes SVG images highly versatile. Whether viewed on a small smartphone screen or a large desktop monitor, SVG images consistently maintain their sharpness and clarity. This characteristic makes SVG files ideal for "simple" images featuring defined borders and clean lines.

In essence, SVG files eliminate the uncertainties associated with image scaling. There’s no risk of pixelation or blurry lines—just consistently perfect, scalable graphics.

### How to Open and View SVG Files
Having discussed the nature and importance of SVG files, the next step is to learn how to open them. The good news is that you don’t need any specialized software. Modern web browsers can display SVG images natively, including:

* Google Chrome
* Mozilla Firefox
* Safari
* Microsoft Edge

### SVG Files vs. Other Raster Graphics Formats
SVG images have several advantages over common raster formats like JPEG, PNG, and GIF, primarily due to their vector-based nature, which allows for efficient rendering in web browsers. SVG files integrate well with web technologies like CSS, HTML, and JavaScript, offering greater customization compared to other formats. While PNGs are better for complex images and support transparency, they lack the manipulation capabilities of SVGs. SVGs are not ideal for high-quality photos since they do not contain pixel data. However, they are more flexible and efficient for most web design purposes.

### Uses of SVG Images
SVG images are commonly used in responsive web design because they maintain sharpness across different device sizes.
They are also suitable for icons, logos, and data visualizations, as their scalability ensures a professional appearance. SVGs allow for interactivity and are fully searchable, enhancing their versatility. For detailed illustrations, SVGs provide high-quality visuals with advanced features like gradients and patterns, making them suitable for a range of design needs.

### Are SVG Files Good for Website Speed?
SVG files improve website performance by typically having smaller file sizes than PNGs for simple graphics. Embedding SVGs directly in HTML reduces server requests, speeding up loading times. To enhance SVG performance, strategies include simplifying structures, using compression tools, and enabling GZIP compression. Modern browser support for SVGs contributes to their effectiveness in improving web performance.

### SEO and Accessibility Benefits of SVGs
SVGs provide SEO benefits since their text content can be indexed by search engines, which may help boost search rankings, though they don't follow links or interpret document structure. SVGs are more accessible than other formats, as screen readers can interpret them, and "title" elements can be used to offer text alternatives. However, inline SVGs are not indexed in Google Image Search and need to be linked externally. Including metadata and titles can further enhance their SEO potential.

### Troubleshooting Common SVG Issues
SVGs come with challenges, such as compatibility issues, which can affect how they display based on the software used. Font inconsistencies can occur but can be resolved by matching font names in CSS and embedding fonts within the SVG. Properly declaring namespaces and optimizing file precision can also address display issues.

##### [Source: Siteground](https://www.siteground.com/kb/what-is-an-svg-file/#:~:text=To%20put%20it%20simply%2C%20SVG,perfect%2C%20scalable%20graphics%20every%20time.)
