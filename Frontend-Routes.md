# Frontend Routes
* `Root`
    * `App`
        * `NavBar`
        * `SideBar`
        * `MainComponent`

The following routes, defined in App, will be rendered below `NavBar` and `SideBar`, within `MainComponent`. 

* `/`
    * `Splash`
* `/signup`
    * `SessionForm`
* `/login`
    * `SessionForm`
* `/feed`
    * `PostsContainer`
        * `PostWidget`
        * `PostIndex`
            * `PostIndexItem`
    * `FriendSidebarComponent` 
        * `FriendIndexItem` (name + profile photo)
* `/users/:userId`
    * `ProfileComponent`
        * `BioWidget`
        * `PhotosWidget` (photos only)
        * `FriendsWidget`(photos only)
    * `PostsContainer`
        * `PostWidget`
        * `PostIndex`
            * `PostIndexItem`
    * `FriendSidebarComponent` 
        * `FriendIndexItem` (name + profile photo)

### Post Widget 
(based on who is logged in + where posting, will show different form)
* `/posts/new`
    * `PostForm`
* `/posts/:postId/edit`
    * `PostForm`

### Friends Page
* `/users/:userId/friends`
    * `FriendsComponent`
        * `FriendDetailItem`
    * PhotosWidget

### Album + Photo Pages
* `users/:userId/albums`
    * `AlbumShow`
* `users/:userId/albums/new`
    * `AlbumForm`
* `users/:userId/albums/:albumId`
    * `AlbumShow`
        * `PhotoContainer`
            * `PhotoIndexItem`
* `users/:userId/albums/:albumId/photos/new`
    * `PhotoForm`
* `users/:userId/albums/:albumId/photos/:photoId`
    * `PhotoShow`
* `users/:userId/albums/:albumId/photos/:photoId/edit`
    * `PhotoForm`
