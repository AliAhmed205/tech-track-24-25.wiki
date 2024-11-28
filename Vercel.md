# <img width="40" src="https://github.com/user-attachments/assets/b675f2ee-760d-4b04-bdca-00a64cab2183" alt="Vercel"/> Vercel

I chose to deploy my application on Vercel because it offers a highly flexible environment that perfectly suits my project’s needs. it also provides easy integration for managing environment variables, making it an excellent choice for developers. Danny told us that Vercel is particularly well-suited for Svelte applications due to its optimized performance.

<img width="352" alt="Scherm­afbeelding 2024-11-28 om 08 38 55" src="https://github.com/user-attachments/assets/50167c42-1f71-45ab-b28c-f2e04c639998">

## <img width="40" src="https://github.com/user-attachments/assets/b675f2ee-760d-4b04-bdca-00a64cab2183" alt="Vercel"/> Installing the adapter for Vercel

When I tried to deploy my app, Vercel gave me the following error: 

```bash
Error: Unsupported Node.js version: v22.11.0. 
Please use Node 18 or Node 20 to build your project, 
or explicitly specify a runtime in your adapter configuration.
```

Because more students were experiencing this error, Danny decided to share through teams how to solve it. At Svelte's documentation, there's an article about adapters and how to install them. We all required to install the `@sveltejs/adapter-vercel` module, followed by adding the adapter to our svelte.config.js:

```bash
import adapter from '@sveltejs/adapter-vercel';

const config = {
	kit: {
		adapter: adapter({
			runtime: 'nodejs20.x' // Specificeer de runtime die je wilt gebruiken
		})    
	}
};

export default config;
```


## ⚠️ Trouble with the Geonames API

An error occurred on my vercel app because the GeoNames API request was made over an insecure HTTP connection while the page itself was loaded over HTTPS. Modern browsers enforce strict security protocols to prevent Mixed Content, where a secure HTTPS page tries to fetch resources over an insecure HTTP connection. This is blocked to protect users from potential security threats, such as data interception or tampering. 

The GeoNames API request failed because the browser rejected the insecure HTTP request, resulting in a TypeError: Failed to fetch. To resolve this, ensure that all API calls to GeoNames or any other external resource use the HTTPS protocol, which aligns with the security standards of the webpage.


```bash
The error occurs because the GeoNames API request was made over an insecure HTTP connection while the page itself was loaded over HTTPS.
Modern browsers enforce strict security protocols to prevent Mixed Content, where a secure HTTPS page tries to fetch resources over an insecure HTTP connection. 
This is blocked to protect users from potential security threats, such as data interception or tampering. 

The GeoNames API request failed because the browser rejected the insecure HTTP request, resulting in a TypeError: Failed to fetch. To resolve this, ensure that all API calls to GeoNames or any other external resource use the HTTPS protocol, which aligns with the security standards of the webpage.
```

Danny asked me to look for a way whether it was possible to force an HTTP API to work in my code. However, I was hesitant to proceed, as relying on an unsecured API could pose security risks, potentially exposing users to unwanted visitors. 


## <img src="https://github.com/user-attachments/assets/c33b713e-3529-4e14-8845-2a2c45d2f9fe" alt="TimeZoneDB logo">



To ensure a safer and more reliable solution, I decided to switch to the TimeZoneDB API.

TimeZoneDB provides accurate timezone data, including details like the current time, UTC offset, and daylight saving time adjustments for locations worldwide. This makes it an excellent fit for my application, as I work extensively with timezones and need precise time data for various countries. By supporting HTTPS, TimeZoneDB not only meets my security requirements but also ensures the reliability and integrity of the data, making it a seamless and trustworthy choice for my needs.


<img width="938" alt="Scherm­afbeelding 2024-11-28 om 09 10 55" src="https://github.com/user-attachments/assets/5f6e65ba-86a7-448f-9bd4-21cea1c6dce9">


Another advantage of TimeZoneDB is that it requires an API key for authentication, ensuring controlled access to its services. To use this securely into my application, I created a .env file to store the API key as an environment variable. This approach keeps sensitive information out of the codebase, ensuring security. Since my app is deployed on Vercel, I added the environment variables to the Vercel dashboard, allowing the API key to be securely accessed during runtime without exposing it in the source code. This setup ensures both functionality and security in handling sensitive credentials.








