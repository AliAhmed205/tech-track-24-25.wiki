# <img width="30" src="https://uxwing.com/wp-content/themes/uxwing/download/brands-and-social-media/svelte-icon.png" alt="Svelte icon"/> Svelte
Today, Danny told us about Svelte. He explained what it is, how it works, and how to install it. Here's a summary of what we learned:


### What is Svelte?

Svelte is a modern JavaScript framework for building user interfaces. Unlike traditional frameworks like React or Vue, Svelte shifts much of the work to the build step, meaning it generates highly optimized vanilla JavaScript during the compilation process. This makes Svelte apps fast and lightweight.

### How does Svelte work?
Instead of using a virtual DOM, Svelte compiles your components into efficient JavaScript code that updates the DOM directly. This approach eliminates runtime overhead, leading to better performance.

Svelte components are written in .svelte files, which contain HTML, CSS, and JavaScript in a single file.
At build time, Svelte compiles these components into standalone JavaScript code.
The result is an application that runs faster and is easier to maintain.

### How to Install Svelte?
Danny walked us through the installation process step by step. Here’s how you can get started:

Install Node.js (if not already installed): Ensure you have Node.js installed on your computer. 
You can download it from [nodejs.org](https://nodejs.org/).

Create a new Svelte project: Open a terminal and run:

```bash
npx sv create my-app
cd my-app
```

```npx sv create my-app```: Clones the official Svelte template.

cd svelte-app: Moves into the project directory.
Install dependencies: In the project folder, run:

```bash
npm install
```

Start the development server: Run the following command to start the development server:

```bash
npm run dev
```

You can then open your browser and navigate to http://localhost:5173 (or the port shown) to see your Svelte app in action.

# D3
