# 08. Проектирование базы данных

> Это предварительная реляционная модель. Она не означает, что база уже реализована. Типы и ограничения зависят от выбранной СУБД.

## Сущности и поля

- **Users:** user_id, display_name, email, password_hash (только если своя авторизация), created_at.
- **Movies:** movie_id, title, original_title, description, release_date, duration_minutes, poster_url, source_name, source_id.
- **Genres:** genre_id, name.
- **MovieGenres:** movie_id, genre_id; составной ключ для связи многие-ко-многим.
- **Favorites:** user_id, movie_id, created_at; составной ключ предотвращает дубликаты.
- **Reviews:** review_id, user_id, movie_id, rating, body, created_at, updated_at.
- **UpcomingReleases:** release_id, movie_id (опционально), region, release_date, release_type, source_name, verified_at.

## Связи

Users 1—N Favorites N—1 Movies. Users 1—N Reviews N—1 Movies. Movies N—N Genres через MovieGenres. У фильма может быть несколько региональных релизов.

## Черновой SQL для PostgreSQL

    CREATE TABLE users (
      user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      display_name VARCHAR(80) NOT NULL,
      email VARCHAR(254) NOT NULL UNIQUE,
      password_hash TEXT,
      created_at TIMESTAMPTZ NOT NULL DEFAULT now()
    );
    CREATE TABLE movies (
      movie_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      title VARCHAR(250) NOT NULL,
      original_title VARCHAR(250),
      description TEXT,
      release_date DATE,
      duration_minutes SMALLINT CHECK (duration_minutes > 0),
      poster_url TEXT,
      source_name VARCHAR(80), source_id VARCHAR(120)
    );
    CREATE TABLE genres (
      genre_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      name VARCHAR(80) NOT NULL UNIQUE
    );
    CREATE TABLE movie_genres (
      movie_id BIGINT REFERENCES movies(movie_id) ON DELETE CASCADE,
      genre_id BIGINT REFERENCES genres(genre_id) ON DELETE RESTRICT,
      PRIMARY KEY (movie_id, genre_id)
    );
    CREATE TABLE favorites (
      user_id BIGINT REFERENCES users(user_id) ON DELETE CASCADE,
      movie_id BIGINT REFERENCES movies(movie_id) ON DELETE CASCADE,
      created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
      PRIMARY KEY (user_id, movie_id)
    );
    CREATE TABLE reviews (
      review_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      user_id BIGINT REFERENCES users(user_id) ON DELETE CASCADE,
      movie_id BIGINT REFERENCES movies(movie_id) ON DELETE CASCADE,
      rating SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 10),
      body TEXT NOT NULL CHECK (char_length(body) <= 5000),
      created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
      updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
      UNIQUE (user_id, movie_id)
    );
    CREATE TABLE upcoming_releases (
      release_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      movie_id BIGINT REFERENCES movies(movie_id) ON DELETE SET NULL,
      region VARCHAR(8) NOT NULL, release_date DATE NOT NULL,
      release_type VARCHAR(40), source_name VARCHAR(120), verified_at TIMESTAMPTZ
    );

## Ограничения

Индексировать нормализованный email, связи и поля поиска. Использовать параметризованные запросы. Не хранить открытые пароли. Согласовать возможность нескольких отзывов, политику удаления и происхождение каталога.
