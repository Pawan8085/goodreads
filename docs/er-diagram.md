erDiagram
    USER {
        int id PK
        varchar name
        varchar email UK
        varchar password
        varchar bio
        datetime created_at
        datetime updated_at
        boolean is_active
    }

    BOOK {
        int id PK
        varchar title
        text description
        int pages
        date published_date
        text literary_awards
        varchar language
        varchar cover_image
        varchar isbn
    }

    AUTHOR {
        int id PK
        varchar name
        date born
        date died
        varchar website
        text bio
    }

    GENRE {
        int id PK
        varchar name UK
        text description
    }

    BOOK_AUTHOR {
        int id PK
        int book_id FK
        int author_id FK
    }

    BOOK_GENRE {
        int id PK
        int book_id FK
        int genre_id FK
    }

    BOOK ||--o{ BOOK_AUTHOR : has
    AUTHOR ||--o{ BOOK_AUTHOR : writes

    BOOK ||--o{ BOOK_GENRE : has
    GENRE ||--o{ BOOK_GENRE : categorizes