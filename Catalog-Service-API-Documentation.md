## Base URL
```
http://localhost:{PORT}/
```
Replace `{PORT}` with the value set in the `.env` file or default `8081`.

---

## Endpoints

### 1. **Search Books by Topic**

- **URL**: `/search/:topic`
- **Method**: `GET`
- **Description**: Searches for books by topic in the catalog.
- **URL Parameters**:
  - `topic` (string): The topic to search for (case-insensitive).
- **Response**:
  - **200 OK**: Returns a list of books that match the topic.
  - **404 Not Found**: Returns an error message if no books match the topic.
  - **500 Internal Server Error**: Returns an error message if there is an issue querying the database.
- **Example Request**:
  ```bash
  GET /search/science
  ```
- **Example Response**:
  ```json
  [
    {
      "id": 1,
      "title": "Science Book",
      "topic": "Science",
      "quantity": 10,
      "price": 15.99
    },
    ...
  ]
  ```

---

### 2. **Get Book Information**

- **URL**: `/info/:item_number`
- **Method**: `GET`
- **Description**: Retrieves information about a specific book by its item number.
- **URL Parameters**:
  - `item_number` (integer): The unique identifier for the book.
- **Response**:
  - **200 OK**: Returns detailed information about the book.
  - **404 Not Found**: Returns an error message if the book is not found.
  - **500 Internal Server Error**: Returns an error message if there is an issue querying the database.
- **Example Request**:
  ```bash
  GET /info/12345
  ```
- **Example Response**:
  ```json
  {
    "id": 12345,
    "title": "Example Book",
    "topic": "Science",
    "quantity": 5,
    "price": 20.99
  }
  ```

---

### 3. **Update Book Information**

- **URL**: `/update`
- **Method**: `POST`
- **Description**: Updates the quantity and/or price of a specified book in the catalog.
- **Request Body**:
  - `item_number` (integer): Unique identifier for the book.
  - `price` (optional, decimal): The new price of the book.
  - `quantity` (optional, integer): The updated quantity of the book in stock.
- **Response**:
  - **200 OK**: Returns a success message with the updated book details.
  - **404 Not Found**: Returns an error message if the book is not found.
  - **500 Internal Server Error**: Returns an error message if there is an issue updating the database.
- **Example Request**:
  ```bash
  POST /update
  Content-Type: application/json

  {
    "item_number": 12345,
    "price": 18.99,
    "quantity": 7
  }
  ```
- **Example Response**:
  ```json
  {
    "message": "Catalog updated successfully",
    "book": {
      "id": 12345,
      "title": "Example Book",
      "topic": "Science",
      "quantity": 7,
      "price": 18.99
    }
  }
  ```
