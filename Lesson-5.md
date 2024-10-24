#### 22/10/2024

## The Rythm of The Sun

In my project, I tell the story of the sun as a timekeeper for different places on Earth. I demonstrate how the sun shines over the planet and how the times of sunrise and sunset are influenced for each location around the world. Additionally, I reveal patterns and surprising details: in some areas, days are longer or shorter depending on the season, and the variation between different cities is remarkable.

<img width="400" alt="space" src="https://github.com/user-attachments/assets/1d93b57a-e5e3-4fc2-a266-7a5f919a7a2b">


## Sunrise Sunset Api

The dataset from the Sunrise Sunset API provides detailed information about sunrise and sunset times for every location on Earth. In this project, this data is used to give users a real-time visualization of how day and night spread across the globe.

Each day has a unique pattern of sunlight that depends on the time of year, geographic location, and other factors such as latitude. The project helps to make this data meaningful by showing users how cities in different time zones experience the same movement of the sun in different ways.

https://sunrisesunset.io/

<img width="300" alt="sunset-api" src="https://github.com/user-attachments/assets/58820a1a-9318-4726-a269-403bfc6b987d">



### JSON Sample
```JSON
{
"results": {
"date": "2024-10-22",
"sunrise": "7:26:14 AM",
"sunset": "6:21:09 PM",
"first_light": "5:57:07 AM",
"last_light": "7:50:16 PM",
"dawn": "6:59:06 AM",
"dusk": "6:48:17 PM",
"solar_noon": "12:53:42 PM",
"golden_hour": "5:44:28 PM",
"day_length": "10:54:55",
"timezone": "America/New_York",
"utc_offset": -240
},
"status": "OK"
}
```

## Solar Terminator D3

The "Solar Terminator" library on ObservableHQ visualizes the dividing line between the illuminated and dark sides of the Earth, also known as sunset and sunrise. Users can view the position of the sun at any time of day and its effect on various locations on Earth. This provides an educational and visually appealing way to understand the dynamics of sunlight on Earth.

<img width="600" alt="world" src="https://github.com/user-attachments/assets/976c21aa-af57-4265-aa84-295bad2ee43b">


## Interaction with the data 

### Map Interaction
Users can move over a world map and click on locations to retrieve specific sunrise and sunset times. For example, if you click on the Netherlands, you can see exactly when the sun rises and sets for that particular day.

### Search Function
Users can enter a specific city or location and immediately view the times for that place. This works in combination with a toggle, allowing users to track changes in sunrise and sunset times throughout the seasons.

### Terminator Shadow
The main visual element is the solar terminator (the division between day and night) that moves across the globe. Users can scroll through time and follow the movement of the terminator over the Earth. As they track the terminator, the sunrise and sunset times dynamically change for the selected location.

### Seasonal Patterns 
You can create a toggle for users to view solar patterns over an entire year and discover how these vary by season.

## D3 and Svelte

## <img width="100" src="https://raw.githubusercontent.com/d3/d3-logo/master/d3.png" alt="D3-js">

### Solar Terminator
Utilize the Solar Terminator example in D3 to visualize the dividing line between day and night. I can make the terminator move dynamically as time changes.

### Interactivity
Add click and hover events to cities or specific locations on the map using D3’s event listeners. Use the API to fetch the appropriate data when a user selects a location.

### Time Chooser
Use a D3-based slider to adjust the time and dynamically update the sun’s position and the terminator. The time picker connects directly to the Sunrise Sunset API to retrieve the correct sunrise and sunset times

## <img width="100" src="https://github.com/user-attachments/assets/57d140b7-4c2b-472d-8ed8-c42c557a09cb" alt="Sveltekit-icon">


### SvelteKit Load
I use SvelteKit’s load function to fetch data from the Sunrise Sunset API when the page loads or when the user inputs a new location.
I also leverage SvelteKit’s reactivity system to dynamically update the visualizations as new data is received.

### Component-based Design
Svelte components are used for different parts of the visualization, such as the map, the time slider, and the search function. These components can interact with each other, ensuring a smooth and responsive user experienc



