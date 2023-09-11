# API Documentation

This page serves as documentation for the endpoints available in the API.

## User Endpoints

### Login
**Login Structure**
```json
{
    "user": "Name",
    "passoword": "Sample_password"
}
```


**Endpoint:** `localhost:8000/usuarios/login` (POST)

**Description:** This endpoint allows users to log in to the application by providing valid credentials. It returns an authentication token upon successful login.

### List Users

**Endpoint:** `localhost:8000/usuarios/list` (GET)

**Description:** This endpoint retrieves a list of all registered users in the application.

## Notes Endpoints

**Notes structure**
```json
{
    "title": "Sample Title",
    "state": "0",
    "user_id": 123
}
```

**Chat structure**
```json
{
    "user_id": 456,
    "note_id": 123,
    "message": "Sample message content."
}
```

### List All Notes

**Endpoint:** `localhost:8000/notes/` (GET)

**Description:** This endpoint retrieves a list of all notes available in the application.

### Notes Detail

**Endpoint:** `localhost:8000/notes/<id>/` (GET / DELETE / UPDATE)

**Description:** This endpoint provides details for a specific note identified by the `<id>` parameter. It allows retrieval, deletion, and updating of the note.

### List All Chats for Notes

**Endpoint:** `localhost:8000/notes/chats/` (GET / POST)

**Description:** This endpoint retrieves a list of all chat messages for all notes.

### Chat Detail for Notes

**Endpoint:** `localhost:8000/notes/chats/<id>/` (GET / DELETE / UPDATE)

**Description:** This endpoint provides details for a specific chat message of a particular note, identified by the `<id>` parameter. It allows retrieval, deletion, and updating of the chat message.

### List All Chats for a Specific Note

**Endpoint:** `localhost:8000/notes/chat/notes/<id>` (GET / DELETE)

**Description:** This endpoint retrieves a list of all chat messages for a specific note identified by the `<id>` parameter. It also allows the deletion of all chat messages for that note.

## Features Endpoints

**Feature Structure**
```json
{
    "photo_file": file_archive,
    "photo_url": "url.com/photo",
    "name": "Sample name",
    "desc": "Sample desc",
    "type": "filme",
    "rating": "3"
}
```

* Note that photo_file and photo_url can be null
* Type options: filme, lugar, mural, jogo

### List All Features

**Endpoint:** `localhost:8000/features/` (GET / POST)

**Description:** This endpoint retrieves a list of all features available in the application.

### Feature Detail

**Endpoint:** `localhost:8000/features/detail/<id>/` (GET / PUT / DELETE)

**Description:** This endpoint provides details for a specific feature identified by the `<id>` parameter. It allows retrieval, updating, and deletion of the feature.

### List Features by Type

**Endpoint:** `localhost:8000/features/type/<type>` (GET)

**Description:** This endpoint retrieves a list of features filtered by a specific type identified by the `<type>` parameter.

# MovieDB feature

**Endpoint:** `localhost:8000/moviedb/<movie_name>` (GET)

To search for a movie in MovieDB API you can do this.

# Games API's feature

### Search for a game

**Endpoint:** `localhost:8000/gameapis/search/<search_term>/` (GET)

**Description:** To search for a game in IGDB's API you can do this.

### Get the game detail

**Endpoint:** `localhost:8000/gameapis/detail/<game_id>/` (GET)

**Description:** To get the game details  in IGDB's API you can do this request.

### Get the popular games

**Endpoint:** `localhost:8000/gameapis/popular` (GET)

**Description:** To get the popular game on RAWG's API.

# Google Custom Search Api

### Search for a photo

**Endpoint:** `localhost:8000/googlecustomsearch/search/<search_term>/` (GET)

**Description:** To search for a photo using a word in Google's API you can do this.