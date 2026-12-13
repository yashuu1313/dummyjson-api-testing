# Postman Requests: DummyJSON E-commerce API

Collection name: DummyJSON E-commerce API
Environment name: DummyJson
Environment variables: baseUrl = https://dummyjson.com, token (set by the login request)

Every URL starts with {{baseUrl}}. Checks are written in the Post-response (Scripts) tab.

Run order used in the Collection Runner: TC11 first (no login cookie yet), then TC07 (login saves the token), then TC10, then the rest.

Note: the login also sets cookies in Postman. Before testing a no-token case, delete the cookies for dummyjson.com.

---

## API-TC01 Get all products
GET {{baseUrl}}/products

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has a products list", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.products).to.be.an("array");
});

pm.test("Total is above 0", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.total).to.be.above(0);
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC02 Get one product
GET {{baseUrl}}/products/1

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Product id is 1", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.id).to.eql(1);
});

pm.test("Product title is Essence Mascara Lash Princess", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.title).to.eql("Essence Mascara Lash Princess");
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC03 Get product that does not exist
GET {{baseUrl}}/products/99999

```js
pm.test("Status code is 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Error message says product not found", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.include("not found");
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC04 Pagination
GET {{baseUrl}}/products?limit=5&skip=0

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Exactly 5 products returned", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.products.length).to.eql(5);
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC05 Search products
GET {{baseUrl}}/products/search?q=phone

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("At least one product found", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.products.length).to.be.above(0);
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC06 Filter by category
GET {{baseUrl}}/products/category/smartphones

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Every product belongs to smartphones", function () {
    var jsonData = pm.response.json();
    var allProducts = jsonData.products;
    var i;
    for (i = 0; i < allProducts.length; i++) {
        pm.expect(allProducts[i].category).to.eql("smartphones");
    }
});
```

## API-TC07 Login with valid user
POST {{baseUrl}}/auth/login
Body (raw, JSON):

```json
{
    "username": "emilys",
    "password": "emilyspass"
}
```

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Access token is present", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.accessToken).to.be.a("string");
});

pm.test("Username is emilys", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.username).to.eql("emilys");
});

var jsonData = pm.response.json();
pm.environment.set("token", jsonData.accessToken);
```

## API-TC08 Login with wrong password
POST {{baseUrl}}/auth/login
Body (raw, JSON):

```json
{
    "username": "emilys",
    "password": "wrong123"
}
```

```js
pm.test("Status code is 400", function () {
    pm.response.to.have.status(400);
});

pm.test("No access token in response", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.accessToken).to.be.undefined;
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});

pm.test("Message says Invalid credentials", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.include("Invalid credentials");
});
```

## API-TC09 Login with empty body
POST {{baseUrl}}/auth/login
Body (raw, JSON): {}

```js
pm.test("Status code is 400", function () {
    pm.response.to.have.status(400);
});

pm.test("No access token in response", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.accessToken).to.be.undefined;
});

pm.test("Message says username and password required", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.include("Username and password required");
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC10 Get current user with token
GET {{baseUrl}}/auth/me
Authorization: Bearer Token = {{token}}

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Username is emilys", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.username).to.eql("emilys");
});
```

## API-TC11 Get current user without token
GET {{baseUrl}}/auth/me
Authorization: No Auth (cookies for dummyjson.com deleted before the run)

```js
pm.test("Status code is 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Message says token is required", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.include("Token is required");
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC12 Add a cart
POST {{baseUrl}}/carts/add
Body (raw, JSON):

```json
{
    "userId": 1,
    "products": [
        {
            "id": 144,
            "quantity": 4
        }
    ]
}
```

```js
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Cart has products", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.products.length).to.be.above(0);
});

pm.test("Cart belongs to user 1", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.userId).to.eql(1);
});

pm.test("Response time is under 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## API-TC13 Get a cart
GET {{baseUrl}}/carts/1

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Cart id is 1", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.id).to.eql(1);
});

pm.test("Cart has products", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.products.length).to.be.above(0);
});
```

## API-TC14 Add a product (simulated)
POST {{baseUrl}}/products/add
Body (raw, JSON):

```json
{
    "title": "Test Product"
}
```

```js
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Title is Test Product", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.title).to.eql("Test Product");
});

pm.test("New id is returned", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.id).to.be.above(0);
});
```

## API-TC15 Update a product (simulated)
PUT {{baseUrl}}/products/1
Body (raw, JSON):

```json
{
    "title": "Updated Title"
}
```

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Title is updated in response", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.title).to.eql("Updated Title");
});
```

## API-TC16 Delete a product (simulated)
DELETE {{baseUrl}}/products/1

```js
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("isDeleted is true", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.isDeleted).to.eql(true);
});
```

Known limit: add, update and delete calls on DummyJSON are simulated. The server answers correctly but does not save the change, so a later GET still returns product 1.
