The `Server::get()` function aim to get global server variable.

The `$var` passed in the `Server::get()` function can be a single string or a path `like/that/thing` : 
- `domain` or `url` or `uri` : will return the server url, ex: `your.fedi.blog`.
- `admin`
- `title`
- `subtitle`
- `licence`
- `defaultPublishing`
    - `author`
    - `visibility`
- `route` : _nothing returned_.
    - `Content` : _nothing returned_.
        - _$contentType_, for example : `Article`, `Media` or `Static` : will return the route of the typed Content, ex : `article`of `http://your.fedi.blog/article/hello-world`.
    - `User`: will return the route for User, ex : `incredible` of `http://your.fedi.blog/incredible/david`.
- `path` : _nothing returned_.
    - `Content` : _nothing returned_.
        - _$contentType_, for example : `Article`, `Media` or `Static` : _nothing returned_.
            - `data` : will return the databse path for typed Content.
            -  `content` : will return the path where the media are store or .txt content for Article Content, for example.
    - `User`: will return the databse path for User.