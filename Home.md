1. use 'styled-components' helps to avoid class name collisions
2. create entry point `index.js` for `pages`. import and export all pages, only from current directory
### 3. Router setup in `App.js`
### 4. nav bar
* `import { Link } from 'react-router-dom'` add a link to the home page on the logo\
* toggle button: `@media (min-width: 992px) {...` set up the width of the toggle button of links
* add links(home, about, products)\
* only for narrow display, cart button will be displayed, use style defined in navbar
* add shopping cart button, with a value displayed
* add login button
* need to add functions later to close the side bar once user clicks a link
### 5. sidebar
sidebar renders under Products_Context
* when and shere a sidebar will poen
* in the app context level -> context -> index.js: wrap the <App> in <ProductsContext>
* <ProductsContext>: useReducer
* create a global context if you have more components to dispaly and toggle