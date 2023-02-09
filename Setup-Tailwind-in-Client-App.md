# Setup Tailwind

First thing to do is install nodejs and npm via the following link [https://nodejs.org/en/download/](https://nodejs.org/en/download/)

Once installed you can use npm to install tailwindcss

`npm install -g tailwindcss`

once tailwindcss is installed globally you can use npx cli for tailwind.

in the root of your project run 

`npm init`

This will install a package.json file

add the following devDependencies to package.json file.

`"devDependencies": {"tailwindcss": "^3.1.6" }`

Now we can install the devDependencies

`npm install`

Now we need to setup tailwind configuration

`npx tailwindcss init`

This will create a tailwind.config.js file

Create a Styles folder and within it create a file called styles.css

Add the following into the file.

`@tailwind base;`

`@tailwind components;`

`@tailwind utilities;`

Now you can run the command to create the app.css file

`npx tailwindcss -i ./Styles/styles.css -o ./wwwroot/app.css --watch`









