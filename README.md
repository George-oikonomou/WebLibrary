# WebLibrary

Small web library for adding and searching books, with an English/Greek interface.

## Features
- Add books, with form validation
- Search by title, with paginated results
- Switch between English and Greek

## Built with
Node.js, Express, SQLite, and plain HTML, CSS and JavaScript.

## Run
```bash
npm install
npm start
```
Open http://localhost:3000. The database `books.sqlite` is created with sample books on first start.

## API
| Method | Path | Description |
|---|---|---|
| GET | `/Library` | All books |
| GET | `/books/:keyword` | Search by title |
| POST | `/books` | Add a book (`author`, `title`, `genre`, `price`) |

---
[George Oikonomou](https://github.com/George-oikonomou). Built for the Web Programming course, Harokopio University of Athens.
