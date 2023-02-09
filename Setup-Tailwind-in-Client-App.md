# Setup Tailwind

First thing to do is install nodejs and npm via the following link [https://nodejs.org/en/download/](https://nodejs.org/en/download/)

Once installed you can use npm to install tailwindcss

`npm install -g tailwindcss`

once tailwindcss is installed globally you can use npx cli for tailwind.

in the root of your project run 

`npm init`

This will install a package.json file

add the following devDependencies to package.json file.

```
"devDependencies": 
{
    "tailwindcss": "^3.1.6" 
}
```

Now we can install the devDependencies

`npm install`

Now we need to setup tailwind configuration

`npx tailwindcss init`

This will create a tailwind.config.js file

Within the tailwind.config.js file you can setup the tailwind config.  The first thing required is to specify what files will be searched for tailwind css so that it can be added to the created tailwind file.

```
module.exports = {
    content: [
        "../Etz.Portal.Management/**/*.{html,razor}",
        "../Etz.Portal.Components/**/*.razor",
    ],
    theme: {
        extend: {},
    },
    plugins: [
        require('@tailwindcss/forms')
    ],
    darkMode: 'class'
}
```

Create a Styles folder and within it create a file called styles.css

Add the following into the file.

```
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Now you can run the command to create the app.css file

`npx tailwindcss -i ./Styles/styles.css -o ./wwwroot/css/app.css`

Once this creates the app.css file in the wwwroot directory you can simply reference it in your html file.



In order to keep it running whilst you are editing you files you can add

`--watch`

In order to minify the file you can add

`--minify`









