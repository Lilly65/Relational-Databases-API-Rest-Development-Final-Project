# E-commerce API

A RESTful API built with Flask, Flask-SQLAlchemy, Flask-Marshmallow, and MySQL. It manages Users, Products, and Orders with One-to-Many and Many-to-Many relationships.

## Requirements

- Python 3.7+
- MySQL Server
- MySQL Workbench

## Setup

1. Clone the repository:

   ```
   git clone https://github.com/Lilly65/ecommerce-api.git
   cd ecommerce-api
   ```

2. Create and activate a virtual environment:

   ```
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install dependencies:

   ```
   pip install Flask Flask-SQLAlchemy Flask-Marshmallow marshmallow-sqlalchemy mysql-connector-python
   ```

4. Create the database in MySQL Workbench:

   ```sql
   CREATE DATABASE ecommerce_api;
   ```

5. Update the database URI in `app.py` with the correct MySQL password:

   ```python
   app.config["SQLALCHEMY_DATABASE_URI"] = "mysql+mysqlconnector://root:<YOUR_PASSWORD>@localhost/ecommerce_api"
   ```

## Running the Application

```
python app.py
```

The server runs at `http://127.0.0.1:5000`. Tables are created automatically on startup.

## API Endpoints

### Users
- `GET /users` - Retrieve all users
- `GET /users/<id>` - Retrieve a user by ID
- `POST /users` - Create a user
- `PUT /users/<id>` - Update a user
- `DELETE /users/<id>` - Delete a user

### Products
- `GET /products` - Retrieve all products
- `GET /products/<id>` - Retrieve a product by ID
- `POST /products` - Create a product
- `PUT /products/<id>` - Update a product
- `DELETE /products/<id>` - Delete a product

### Orders
- `POST /orders` - Create an order
- `PUT /orders/<order_id>/add_product/<product_id>` - Add a product to an order
- `DELETE /orders/<order_id>/remove_product/<product_id>` - Remove a product from an order
- `GET /orders/user/<user_id>` - Get all orders for a user
- `GET /orders/<order_id>/products` - Get all products in an order

## Testing

A Postman collection (`ecommerce_api.postman_collection.json`) is included in the repository. Import it into Postman to test all endpoints.
