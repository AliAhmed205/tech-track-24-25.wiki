# 📅 New Date()
JavaScript handles dates and time. The main challenge with working with dates is that different cultures and systems use different calendars and formats. Some use solar or lunar calendars. Some start their calendars from unique events, like the birth of Jesus (2023 years ago) or the Hidjira (1433 years ago). Now, JavaScript solves this by using Date objects, which represent a single moment in time as the number of milliseconds since ``January 1, 1970, 00:00:00 UTC``. This makes it a universal standard.

```js
const today = new Date();        // Get the current date and time
console.log(today.toString());  // Outputs something readable like: Thu Nov 27 2024
```

# ☀️ How does this fit in my project?

I plan to use new Date to split the information into time and date, allowing users to manipulate it. By adjusting the time, the projection of the sun (or the rhythm of its movement) will change dynamically. This gives users control to visualize how the sun moves over the course of 24 hours, providing an interactive way to observe its behavior throughout the day.


The `updateSunAndNight` function updates the map visualization to reflect the current sun and night zones. It first calculates the sun’s position using the selected date and time, then creates the night zone circle by calling `createNightCircle()`. It checks if a .night-zone path element already exists in the SVG. If not, it appends a new path and sets its properties to represent the night zone. If the path already exists, it updates the path with new data, ensuring the night zone is accurately visualized on the map.

```js
  function updateSunAndNight() {
    const sunPosition = calculateSunPosition(
      combineDateTime(selectedDate, selectedTime)
    );
    const nightZone = createNightCircle(sunPosition);

    const nightZonePath = svgElement.selectAll(".night-zone");

    if (nightZonePath.empty()) {
      svgElement
        .append("path")
        .datum(nightZone)
        .attr("class", "night-zone")
        .attr("d", cardPathGenerator)
        .style("stroke", "rgba(0, 0, 48, 0.9)")
        .attr("fill", "rgba(0, 0, 48, 0.9)");
    } else {
      nightZonePath.datum(nightZone).attr("d", cardPathGenerator);
    }
  }
```

This function updates the `selectedDate` and `selectedTime` variables to the current date and time. It uses the provided now parameter (a Date object) and updates the selectedDate to the ISO format date `(YYYY-MM-DD)` and selectedTime to the time portion in the format `HH:MM`. After updating the date and time, it calls the updateSunAndNight function to adjust the map and visualizations accordingly.

```js
  let selectedDate = new Date();
  let selectedTime = selectedDate.toTimeString().slice(0, 5); 

  function updateToCurrentTime(now) {
    selectedDate = now.toISOString().slice(0, 10);
    selectedTime = now.toTimeString().slice(0, 5);
    updateSunAndNight(); // This function will be discussed at the end.
  }

```


This function converts a given time string `(in 12-hour format with "AM/PM")` to a `UTC Date object`. It splits the time string into hours, minutes, and seconds, then adjusts the hours based on whether it's "AM" or "PM". The function sets the UTC hours, minutes, and seconds on a `new Date` object and `returns` it. This ensures the correct time is represented in the `UTC` format.

```js
  function parseTimeToUTC(timeString) {
    const [time, modifier] = timeString.split(" ");
    let [hours, minutes, seconds] = time.split(":").map(Number);
    if (modifier === "PM" && hours < 12) hours += 12;
    if (modifier === "AM" && hours === 12) hours = 0;
    const date = new Date();
    date.setUTCHours(hours, minutes, seconds || 0, 0);
    return date;
  }

```

This function combines a date (in YYYY-MM-DD format) and time (in HH:MM format) into a full Date object. It splits the time string into hours and minutes, then uses those values to set the corresponding time on the newDate, which is based on the provided date. The function returns the combined Date object, which can be used for further processing or visual updates.


```js
  function combineDateTime(date, time) {
    const [hours, minutes] = time.split(":");
    const newDate = new Date(date);
    newDate.setHours(hours, minutes);
    return newDate;
  }
```

## 🕙 Updating the time and the night-zone

To advance forward and/or back time, I had to write a new function in order to achieve this:


This code manages the updating of time by using two functions: `startTimeUpdater` and `stopTimeUpdater`. The `startTimeUpdater` function starts a new interval that repeatedly calls a given callback function every `10 milliseconds`, passing the current time as an argument to the callback. Before starting the new interval, it calls stopTimeUpdater to clear any previously running intervals, preventing multiple intervals from stacking up and causing performance issues. 

```js
  let intervalId;

  export function startTimeUpdater(callback) {
      stopTimeUpdater(); 
      intervalId = setInterval(() => {
          const now = new Date();
          callback(now);
      }, 10); 
  }

  export function stopTimeUpdater() {
      if (intervalId) {
          clearInterval(intervalId);
          intervalId = null;
      }
  }
```

The `stopTimeUpdater` function stops the interval by calling `clearInterval` with the interval ID and setting the intervalId variable to `null` to indicate that no interval is currently running. Together, these functions allow for the continuous updating of the time at regular intervals, such as for real-time animation or dynamic changes based on the current time, and also provide a way to stop those updates when needed.

<hr>

This function is triggered when a new date is selected by the user. It takes the selected date from the event, converts it into a Date object, and then extracts the date portion (in ISO format) to update the selectedDate variable. The `stopTimeUpdater()` function is called to stop any ongoing time updates, and then `updateSunAndNight()` is called to update the visual elements according to the newly selected date.

```js
  function updateSelectedDate(event) {
    const newDate = new Date(event.target.value);
    selectedDate = newDate.toISOString().slice(0, 10);
    stopTimeUpdater();
    updateSunAndNight();
  }
```

This function updates the `selectedTime` based on the user's input (through an event, such as selecting a time from a time picker). After updating the `selectedTime`, it stops the time updater and calls `updateSunAndNight()` to reflect the new time on the map and update related visual data.

```js
  function updateSelectedTime(event) {
    selectedTime = event.target.value;
    stopTimeUpdater();
    updateSunAndNight();
  }
```


This function advances or rewinds the time by the specified number of hours. It determines whether the time should be moved forward or backward by checking the sign of the hours argument. The function uses the `combineDateTime` function to combine the `selectedDate` and `selectedTime` into a `full Date object`. It then iterates over the number of steps required (each step representing 1 hour), updating the `selectedDate` and `selectedTime` as it moves through time. The `updateSunAndNight` function is called after each step to adjust the visual elements, and the process continues with a delay using `setTimeout`.


```js
  function advanceTimeByHours(hours) {
    const step = hours > 0 ? 1 : -1;
    const steps = Math.abs(hours);

    let currentDateTime = combineDateTime(selectedDate, selectedTime);

    function updateTimeStep(stepCount) {
      if (stepCount > steps) return;

      currentDateTime = new Date(
        currentDateTime.getTime() + step * 60 * 60 * 1000
      );
      selectedDate = currentDateTime.toISOString().slice(0, 10);
      selectedTime = currentDateTime.toTimeString().slice(0, 5);

      updateSunAndNight();

      setTimeout(() => updateTimeStep(stepCount + 1), 100);
    }

    stopTimeUpdater();
    updateTimeStep(1);
  }

```


This function resets the date and time back to the current moment. It updates `selectedDate` and `selectedTime` to the current date and time, then calls `updateSunAndNight()` to refresh the map or visualization. It stops any ongoing time updates by calling `stopTimeUpdater()`, and restarts the time updater with `startTimeUpdater(updateToCurrentTime)` to keep the clock running at the current time.


```js
function resetToCurrentTime() {
    const now = new Date();
    selectedDate = now.toISOString().slice(0, 10);
    selectedTime = now.toTimeString().slice(0, 5);
}

// Calling the function onMount 

onMount(() =>{

 startTimeUpdater(updateToCurrentTime);

 // Rest of the code...

})

```

## <img width="19" src="https://github.com/user-attachments/assets/40580d89-641f-4b61-b72b-d26e07440ea4" alt="Svelte-icon"/> The DateTime component 

This section of code defines a Svelte component that allows users to select a `date` and `time` and `reset` them to the current moment. The `selectedDate` and `selectedTime` variables store the chosen date and time, while event handlers (`onDateChange`, `onTimeChange`, and `onResetTime`) manage updates when the user changes the date, time, or clicks the reset button. The user interface consists of input fields for selecting the date and time, bound to these variables, and a reset button to revert to the current date and time. This component can be integrated into a parent component like map.svelte to provide interactive date-time controls.


```js
<script>
  export let selectedDate;
  export let selectedTime;
  export let onDateChange;
  export let onTimeChange;
  export let onResetTime;
</script>

<div class="date-time-input">
  <h1 class="title"><i class="fa-solid fa-sun"></i> Rythm of The Sun</h1>
  <div class="input-container">
  <label for="date">Select a date:</label>
  <input
    type="date"
    id="date"
    bind:value={selectedDate}
    on:change={onDateChange}
  />

  <label for="time">Select a time:</label>
  <input
    type="time"
    id="time"
    bind:value={selectedTime}
    on:change={onTimeChange}
  />

  <button on:click={onResetTime}><i class="fa-solid fa-rotate-right"></i>Reset to today</button>
</div>
</div>
```
<img width="485" alt="Scherm­afbeelding 2024-11-28 om 07 07 09" src="https://github.com/user-attachments/assets/d472934c-a148-4410-abd9-5eb5bd58a8c5">







