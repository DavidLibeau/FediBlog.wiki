The `Server::get()` function aim to get global server variable.

The `$var` passed in the `Server::get()` function can be a single string or a path `like/that/thing` : 
- `domain` or `url` or `uri`
- `admin`
- `title`
- `subtitle`
- `licence`
- `defaultPublishing`
    - `author`
    - `visibility`
- `route`
    - `Content`
        - _$contentType_, for example : `Article`, `Media` or `Static`
    - `User`
- `path`
    - `Content`
        - _$contentType_, for example : `Article`, `Media` or `Static`
            - `data` //will return the databse path
            -  `content` //will return the path where the .txt content is stored
    - `User`