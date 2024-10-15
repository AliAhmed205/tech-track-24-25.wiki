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

