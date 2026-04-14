# MongoDB API dengan FastAPI

API untuk CRUD operations ke MongoDB Atlas.

## Cara Penggunaan

### Environment Variables
- `MONGO_URI`: MongoDB connection string
- `MY_SECRET_TOKEN`: Token untuk autentikasi

### Endpoints

#### Create
- `POST /{database}/{collection}/insert` - Insert satu dokumen
- `POST /{database}/{collection}/insert-many` - Insert banyak dokumen

#### Read
- `GET /{database}/{collection}/find?filter={}&limit=100` - Find dengan filter
- `GET /{database}/{collection}/{id}` - Find by ID

#### Update
- `POST /{database}/{collection}/upsert` - Upsert data
- `PUT /{database}/{collection}/update` - Update data

#### Delete
- `DELETE /{database}/{collection}/delete` - Delete satu dokumen
- `DELETE /{database}/{collection}/delete-many` - Delete banyak dokumen

### Contoh Request

```bash
curl -X POST https://your-app.onrender.com/mydb/users/insert \
  -H "Content-Type: application/json" \
  -H "x-api-token: your-token" \
  -d '{"document": {"name": "John", "email": "john@example.com"}}'
