# Backend API – Laravel

Backend API ini dibuat menggunakan Laravel dan digunakan oleh frontend React.

## Base URL
http://127.0.0.1:8000/api

## Endpoint Book

### Get All Books
GET /books

### Create Book
POST /books

Request Body:
{
  "title": "Belajar Laravel",
  "author": "Irfan",
  "year": 2024
}

### Update Book
PUT /books/{id}

### Delete Book
DELETE /books/{id}
