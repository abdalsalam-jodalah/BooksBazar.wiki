
## Base URL
```
http://localhost:{PORT}/
```
Replace `{PORT}` with the value set in the `.env` file or default `8082`.

---

## Endpoints

### 1. **Purchase Item**

- **URL**: `/purchase`
- **Method**: `POST`
- **Description**: Initiates the purchase of a specified item by checking its availability in the catalog and updating its quantity if in stock.
- **Request Body**:
  - `item_number` (integer): Unique identifier for the item to be purchased.
- **Response**:
  - **200 OK**: Returns a confirmation message if the item was successfully purchased.
  - **400 Bad Request**: Returns an error message if the item is out of stock.
  - **500 Internal Server Error**: Returns an error message if there is an issue communicating with the catalog service.
- **Example Request**:
  ```bash
  POST /purchase
  Content-Type: application/json

  {
    "item_number": 12345
  }
  ```
- **Example Success Response**:
  ```json
  {
    "message": "Successfully purchased book: Example Book Title"
  }
  ```
- **Example Out of Stock Response**:
  ```json
  {
    "error": "Book out of stock"
  }
  ```
