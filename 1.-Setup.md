# Setup

To use WPBrave Library for Rapid Wordpress Development on VueJS. 
We need to some of the prerequisites. 

## Install bravewp

```
npm install bravewp
```

## Install Axios 
- The Library uses Axios to Communicate with the Wordpress REST API

```
npm install axios
```

# JWT Authentication for WP REST API
 By [Enrique Chavez]
https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/

# Setup for JWT and Nonce in the Plugin folder. 

```
import { createApp } from 'vue'
import router from './routes'
import './style.css'
import App from './App.vue'

// Making the Setup to choose between nonce and axios. 
import axios from "axios";
import bravewp from "bravewp";
import { createPinia } from 'pinia'
import { markRaw } from 'vue'


var mode = "nonce"; // nonce || jwt

/* eslint-disable */

// check if wpApiSettings is defined.
if (typeof wpApiSettings === "undefined") {
  mode = "jwt";
}
/* eslint-disable */

if (mode == "nonce") {
  /* eslint-disable */
   axios.defaults.headers.common["X-WP-Nonce"] = wpApiSettings.nonce;
   axios.defaults.baseURL = "http://localhost/bravecrm/";
  /* eslint-enable */
}
if(mode=="jwt")
{
  var storage = window.localStorage;
  var AUTH_TOKEN = storage.getItem("token");
  axios.defaults.baseURL = "http://localhost/bravecrm/";
  axios.defaults.headers.common["Authorization"] = "Bearer " + AUTH_TOKEN;
}
axios.defaults.headers.get["Content-Type"] = "application/json";


const app = createApp(App)
app.use(router)

app.use(router).use(axios).use(bravewp)
app.mount("#clientapp")

```

