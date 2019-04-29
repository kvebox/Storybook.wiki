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
    * `FriendComponent` (sidebar, name + profile photo)
        * `FriendIndexItem`
    * `PostWidget`
* `/users/:userId`
    * `ProfileComponent`
    * `PostWidget`
    * `PostIndex`
        * `PostIndexItem`
    * `FriendComponent` (sidebar, name + profile photo)
        * `FriendIndexItem`
    * `PhotoWidget`
        * `PhotoIndexItem`
    * `FriendWidget`
        * `FriendIndexItem` (photo only)

### Friends Page
* `/users/:userId/friends`
    * `FriendsComponent`
        * `FriendIndexItem`

### Post Widget
* `/posts/new`
    * `PostForm`
* `/posts/:postId/edit`
    * `PostForm`

### Album + Photo Pages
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
