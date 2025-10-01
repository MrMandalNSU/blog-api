# Strapi Blog API Documentation

This document describes the available endpoints for the **Blog API** built with Strapi.  
All requests are relative to the base URL:

```
http://localhost:1337
```

---

## Endpoints

### 1. Get All Blogs

**Request**

```http
GET /api/blogs
```

**Example Response**

```json
{
  "data": [
    {
      "id": 2,
      "documentId": "dnkrpreto60cda593jgaisd8",
      "title": "A sample post one",
      "slug": "a-sample-post-one",
      "content": [
        {
          "type": "paragraph",
          "children": [
            {
              "type": "text",
              "text": "This is a sample post content for blog one"
            }
          ]
        }
      ],
      "author": "author one",
      "creationTime": "2025-09-30T18:30:00.000Z",
      "createdAt": "2025-10-01T09:51:27.415Z",
      "updatedAt": "2025-10-01T09:51:27.415Z",
      "publishedAt": "2025-10-01T09:51:27.423Z"
    },
    {
      "id": 4,
      "documentId": "xhjqo2rbh9qjfoqcuq9ohmqj",
      "title": "Blog to test Hook",
      "slug": "blog-to-test-hook",
      "content": [
        {
          "type": "paragraph",
          "children": [
            {
              "type": "text",
              "text": "To test web hook"
            }
          ]
        }
      ],
      "author": "author one",
      "creationTime": "2025-09-30T18:30:00.000Z",
      "createdAt": "2025-10-01T10:40:46.950Z",
      "updatedAt": "2025-10-01T10:40:46.950Z",
      "publishedAt": "2025-10-01T10:40:46.960Z"
    },
    {
      "id": 6,
      "documentId": "ir6rbjwv118rabz70v6zwghd",
      "title": "Hello from Postman",
      "slug": "hello-from-postman",
      "content": null,
      "author": "Sudipta",
      "creationTime": null,
      "createdAt": "2025-10-01T10:52:08.660Z",
      "updatedAt": "2025-10-01T10:52:08.660Z",
      "publishedAt": "2025-10-01T10:52:08.663Z"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "pageSize": 25,
      "pageCount": 1,
      "total": 3
    }
  }
}
```

---

### 2. Get All Blogs with Pagination

**Request**

```http
GET /api/blogs?pagination[page]=1&pagination[pageSize]=2
```

**Explanation**

- `pagination[page]` → current page number
- `pagination[pageSize]` → number of items per page

**Example Response**

```json
{
  "data": [
    {
      "id": 2,
      "documentId": "dnkrpreto60cda593jgaisd8",
      "title": "A sample post one",
      "slug": "a-sample-post-one",
      "content": [
        {
          "type": "paragraph",
          "children": [
            {
              "type": "text",
              "text": "This is a sample post content for blog one"
            }
          ]
        }
      ],
      "author": "author one",
      "creationTime": "2025-09-30T18:30:00.000Z",
      "createdAt": "2025-10-01T09:51:27.415Z",
      "updatedAt": "2025-10-01T09:51:27.415Z",
      "publishedAt": "2025-10-01T09:51:27.423Z"
    },
    {
      "id": 4,
      "documentId": "xhjqo2rbh9qjfoqcuq9ohmqj",
      "title": "Blog to test Hook",
      "slug": "blog-to-test-hook",
      "content": [
        {
          "type": "paragraph",
          "children": [
            {
              "type": "text",
              "text": "To test web hook"
            }
          ]
        }
      ],
      "author": "author one",
      "creationTime": "2025-09-30T18:30:00.000Z",
      "createdAt": "2025-10-01T10:40:46.950Z",
      "updatedAt": "2025-10-01T10:40:46.950Z",
      "publishedAt": "2025-10-01T10:40:46.960Z"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "pageSize": 2,
      "pageCount": 2,
      "total": 3
    }
  }
}
```

---

### 3. Get Single Blog

**Request**

```http
GET /api/blogs/:id
```

**Example**

```http
GET /api/blogs/dnkrpreto60cda593jgaisd8
```

**Example Response**

```json
{
  "data": {
    "id": 2,
    "documentId": "dnkrpreto60cda593jgaisd8",
    "title": "A sample post one",
    "slug": "a-sample-post-one",
    "content": [
      {
        "type": "paragraph",
        "children": [
          {
            "type": "text",
            "text": "This is a sample post content for blog one"
          }
        ]
      }
    ],
    "author": "author one",
    "creationTime": "2025-09-30T18:30:00.000Z",
    "createdAt": "2025-10-01T09:51:27.415Z",
    "updatedAt": "2025-10-01T09:51:27.415Z",
    "publishedAt": "2025-10-01T09:51:27.423Z"
  },
  "meta": {}
}
```

---

### 4. Create Blog

**Request**

```http
POST /api/blogs
Authorization: Bearer <API_TOKEN>
Content-Type: application/json
```

**Body**

```json
{
  "data": {
    "title": "Hello from Postman",
    "slug": "hello-from-postman",
    "content": "This blog is created via Postman",
    "author": "Sudipta"
  }
}
```

---

## Error Model

All errors follow a consistent JSON format:

```json
{
  "error": {
    "status": 400,
    "message": "Validation failed",
    "details": {
      "title": ["Title is required"]
    }
  }
}
```

---

## Pagination Pattern

Strapi uses **page-based pagination**.

**Request**

```http
GET /api/blogs?pagination[page]=2&pagination[pageSize]=5
```

**Response**

```json
{
  "data": [ ... ],
  "meta": {
    "pagination": {
      "page": 2,
      "pageSize": 5,
      "pageCount": 4,
      "total": 20
    }
  }
}
```
