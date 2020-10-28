### This repository has the following file structure -

🗂**controllers** (has all the independent functions to control behavior of  our API endpoints)

🗂**helpers** (has independent functions that do not relate directly with our API endpoints)

🗂**routes** (defines which **API end-point** or **page view url** will execute which controller function)

🗂**views** (contains all the ejs view files)

📄**config.js** (sets the environment variables from the 📄.env file)

     Please refer to [this link](https://github.com/arunabharjun/paypal-payment/wiki/A.-PayPal-Payments#%EF%B8%8F-getting-started) to understand how to set up the 📄.env file.

📄**index.js** (the main server driver file)

*Other files are standard files as we know them.*

### API model -

1. All the page views have this URL model  **<your.domain>/<rest-of-the-URL>**
2. All API end-points have this URL model **<your.domain>/api/<rest-of-the-URL>**