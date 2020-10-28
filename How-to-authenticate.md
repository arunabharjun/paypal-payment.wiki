# How to Authenticate

**[USING THE AXIOS HTTP CLIENT]**

The PayPal official documentation directs us to use the header to pass the "Authentication" in header with either "Bearer <token>" or "Basic <Client_ID>:<Sceret>". But we are going to use a different approach. While sending the request, regardless of any method (GET, POST, etc), we are going to make use of the "auth" object **outside the header object** in place of "Basic <Client_ID>:<Sceret>" in the header. 

Here is the example of an AXIOS request -

```jsx
axios
	.get(<API-URL-HERE>, {
		headers : {
			Accept: 'application/json',
			'Content-Type': 'application/json'
		},
		auth : {
			username: <Your-Client-ID-HERE>,
			password: <Your-Secret-HERE>
		};
	})
	.then((response) => {
		// Do something with the response
	})
	.catch((error) => {
		// Do something with the error
	});
```

Please follow the following code snippets for reference -

1. Example for fetching products from the PayPal catelog.

```jsx
/**
 * Common headers & authentication for the requests
 */
const headers = {
	Accept: 'application/json',
	'Content-Type': 'application/json'
};
const auth = {
	username: CLIENT_ID,
	password: SECRET
};

/**
 * Utility function to 
 * fetch the list of products
 * in the PayPal catelog DB
 */
exports.listProducts = (req, res) => {
	axios
		.get(catelogAPI, {
			headers,
			auth
		})
		.then((response) => {
			console.log(
				'Successfully fetched the list of products from catelog.'
			);
			res.status(200).json({
				data: response.data
			});
		})
		.catch((error) => {
			console.log('Failed to fetched the list of products from catelog.');
			res
				.status(error.response.status ? error.response.status : 409)
				.json({
					error
				});
		});
};
```

2. Example for creating products in the PayPal catelog.

```jsx
/**
 * Common headers & authentication for the requests
 */
const headers = {
	Accept: 'application/json',
	'Content-Type': 'application/json'
};
const auth = {
	username: CLIENT_ID,
	password: SECRET
};

/**
 * Utility function to 
 * create a new product in
 * the PayPal catelog DB
 */
exports.createProduct = (req, res) => {
	const name = req.body.pname;
	const type = req.body.type;

	const data = {
		name,
		type
	};

	if (!name) {
		res.json({
			error: 'Product name is a required field.'
		});
	}
	else if (!type) {
		res.json({
			error: 'Product type is a required field.'
		});
	}
	else {
		axios({
			method: 'post',
			url: catelogAPI,
			headers,
			auth,
			data
		})
			.then((response) => {
				console.log(`Successfully created ${JSON.stringify(data)}`);
				res.status(201).json({
					response: response.data
				});
			})
			.catch((error) => {
				console.log(`Failed to create ${JSON.stringify(data)}`);
				res
					.status(error.response.status ? error.response.status : 409)
					.json({
						error
					});
			});
	}
};
```

3. Check out this code for full example [arunabharjun/paypal-payment > CatelogAPI](https://github.com/arunabharjun/paypal-payment/blob/master/controllers/catalogApi.js)