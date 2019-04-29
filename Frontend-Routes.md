# Frontend Routes
* `Root`
    * `App`
        * `NavBar`
        * `MainComponent`

The following routes, defined in App, will be rendered below `NavBar`, within `MainComponent`. 

* `/`
    * `Splash`
* `/signup`
    * `SessionForm`
* `/login`
    * `SessionForm`
* `/feed`
    * `PostIndex`
        * `PostIndexItem`
* `/users/:userId`
    * `ProfileComponent`
    * `PostIndex`
        * `PostIndexItem`
* `/posts/new`
    * `PostForm`
* `/posts/:postId/edit`
    * `PostForm`
* `/albums/new`
    * `AlbumForm`
* `/albums/:albumId`
    * `AlbumShow`
* `/albums/:albumId/photos/new`
    * `PhotoForm`
* `/albums/:albumId/photos/:photoId`
    * `PhotoShow`
* `/albums/:albumId/photos/:photoId/edit`
    * `PhotoForm`
