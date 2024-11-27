# <img width="19" src="https://github.com/user-attachments/assets/40580d89-641f-4b61-b72b-d26e07440ea4" alt="Svelte-icon"/> Boilerplate
I set up the project structure this way to keep everything organized and scalable. The /static folder holds static files like index.html and images. In ``/src``, I have /components for reusable Svelte components and /lib for JavaScript modules. The /routes folder manages Svelte's routing, with +page.svelte as the main entry point. I also included essential files like package.json for dependencies, svelte.config.js for build configuration, and README.md for project documentation. This structure ensures an easy future growth.

```/svelte-app
  ├── /static
  │   └── index.html         (entry HTML file)
  │   └── /images            (entry HTML file)
  ├── /src
  │   ├── /components        (root component)
  │   │   └── Chart.svelte   (Chart component) 
  │   │   └── Chart.css      (Chart component)
  │   │   
  │   └── /lib               (This is where I can store my JS modules)
  │       └── script.js      (testing script :-) )
  │
  ├──/routes
  │   └── +page.svelte       (This is where I'll place all the components, being in the index)
  │
  ├── package.json           (project metadata and dependencies)
  ├── svelte.config.js       (build configuration using Rollup)
  └── README.md              (project documentation)
```

# <img width="19" src="https://github.com/user-attachments/assets/40580d89-641f-4b61-b72b-d26e07440ea4" alt="Svelte-icon"/> Map.svelte

This will be the component where I’ll use an SVG to draw the Earth, combining GeoJSON data for the map and TSV country codes for additional details. I also plan to incorporate the Mercator projection to render the map, as it’s a widely used projection suitable for this type of visualization. This setup will allow me to create an interactive, data-driven representation of the Earth, ready to be enhanced with additional features like zooming or highlighting regions.

I'll be using this projection:

### `projection = d3.geoNaturalEarth1().rotate(rotate)`

<img width="70%" src="https://github.com/user-attachments/assets/9b0d5ab0-6d12-47bb-a214-34b6da3e99e9" alt="Mercator-World-Map-projection"/>






