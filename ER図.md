```mermaid
erDiagram

users||--o{ records: ""
categories||--o{ records:""
likes||--o{ users:""
likes||--o{ records:""
images||--o{ users:""
images||--o{ records:""

users {
  integer user_id PK
  string name
  string email
  string password
  string self_introduction
  string phone_number 
  datetime created_at
  datetime updated_at
  datetime discarded_at
}

categories {
  integer category_id PK
  string name
  datetime created_at
  datetime updated_at
  datetime discarded_at
  integer record_id FK
}

records {
  integer record_id PK
  string title
  string content
  datetime created_at
  datetime updated_at
  datetime discarded_at
  integer user_id FK
  integer category_id FK
}

likes {
  integer like_id PK
  datetime created_at
  datetime updated_at
  datetime discarded_at
  integer user_id FK
  integer record_id FK
}

images {
  integer image_id PK
  string path
  datetime created_at
  datetime updated_at
  datetime discarded_at
  integer user_id FK
  integer record_id FK
}
```