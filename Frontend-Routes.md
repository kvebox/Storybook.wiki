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
    * `FriendSidebarComponent` (sidebar, name + profile photo)
        * `FriendIndexItem`
    * `PostWidget`
* `/users/:userId`
    * `ProfileComponent`
    * `PostWidget`
    * `PostIndex`
        * `PostIndexItem`
    * `FriendSidebarComponent` (sidebar, name + profile photo)
        * `FriendIndexItem`
    * `PhotoWidget` (photos only)
    * `FriendWidget`(photos only)

### Post Widget
* `/posts/new`
    * `PostForm`
* `/posts/:postId/edit`
    * `PostForm`

### Friends Page
* `/users/:userId/friends`
    * `FriendsComponent`
        * `FriendDetailItem`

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
