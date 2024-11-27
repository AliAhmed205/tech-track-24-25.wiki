# 📅 New Date()
JavaScript handles dates and time. The main challenge with working with dates is that different cultures and systems use different calendars and formats. Some use solar or lunar calendars. Some start their calendars from unique events, like the birth of Jesus (2023 years ago) or the Hidjira (1433 years ago). Now, JavaScript solves this by using Date objects, which represent a single moment in time as the number of milliseconds since ``January 1, 1970, 00:00:00 UTC``. This makes it a universal standard.

```bash
const today = new Date();        // Get the current date and time
console.log(today.toString());  // Outputs something readable like: Thu Nov 27 2024
```

# ☀️ How does this fit in my project?

I plan to use new Date to split the information into time and date, allowing users to manipulate it. By adjusting the time, the projection of the sun (or the rhythm of its movement) will change dynamically. This gives users control to visualize how the sun moves over the course of 24 hours, providing an interactive way to observe its behavior throughout the day.


```bash
function resetToCurrentTime() {
    const now = new Date();
    selectedDate = now.toISOString().slice(0, 10);
    selectedTime = now.toTimeString().slice(0, 5);
}

```




