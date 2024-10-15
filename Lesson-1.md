#### 14/10/2024
### Welcome to the Tech-track 

Today, Danny and Laura kicked off the tech track. We went over the program, discussing everything we’ll be doing in the coming weeks. The goal is to come up with a concept (involving data) by Friday, which we’ll later use during this track in D3.js and build our application using the SvelteKit framework.

The assignments for week 1 were ready in the tech track repository: the ComplexObject and Countries tasks. We were actually supposed to get an explanation about `map()` tomorrow, but most people were already using it. I also used it to extract the objects from the const data and apply what was needed.

### Assignment 1 - complexObject

```JS
/* Normalize capitals in names, convert ages to numbers, remove siblings and work title 
 but keep employer as attribute.
  const data = [
      {
          name: "Robert",
          age: 29,
          residence: "Amsterdam",
          employer: "Hogeschool van Amsterdam"
      },
      {
          name: "Berend",
          age: 32,
          residence: "Rotterdam",
          employer: "DEPT"
      },
      {
          name: "ubaida",
          age: "26",
          residence: "Amersfoort",
          employer: "Clarify"
      }
  ];
*/
```

### my code
```JS
// function transformArrayOfObj() returns an Array of objects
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

### Which problem was solved by designing SVG?

### SVG Files vs. Other Raster Graphics Formats
SVG images have several advantages over common raster formats like JPEG, PNG, and GIF, primarily due to their vector-based nature, which allows for efficient rendering in web browsers. SVG files integrate well with web technologies like CSS, HTML, and JavaScript, offering greater customization compared to other formats. While PNGs are better for complex images and support transparency, they lack the manipulation capabilities of SVGs. SVGs are not ideal for high-quality photos since they do not contain pixel data. However, they are more flexible and efficient for most web design purposes.

### Uses of SVG Images
SVG images are commonly used in responsive web design because they maintain sharpness across different device sizes. They are also suitable for icons, logos, and data visualizations, as their scalability ensures a professional appearance. SVGs allow for interactivity and are fully searchable, enhancing their versatility.For detailed illustrations, SVGs provide high-quality visuals with advanced features like gradients and patterns, making them suitable for a range of design needs.

### Are SVG Files Good for Website Speed?
SVG files improve website performance by typically having smaller file sizes than PNGs for simple graphics. Embedding SVGs directly in HTML reduces server requests, speeding up loading times. To enhance SVG performance, strategies include simplifying structures, using compression tools, and enabling GZIP compression. Modern browser support for SVGs contributes to their effectiveness in improving web performance.

### SEO and Accessibility Benefits of SVGs
SVGs provide SEO benefits since their text content can be indexed by search engines, which may help boost search rankings, though they don't follow links or interpret document structure. SVGs are more accessible than other formats, as screen readers can interpret them, and "title" elements can be used to offer text alternatives. However, inline SVGs are not indexed in Google Image Search and need to be linked externally. Including metadata and titles can further enhance their SEO potential.

### Troubleshooting Common SVG Issues
SVGs come with challenges, such as compatibility issues, which can affect how they display based on the software used.Font inconsistencies can occur but can be resolved by matching font names in CSS and embedding fonts within the SVG. Properly declaring namespaces and optimizing file precision can also address display issues.



