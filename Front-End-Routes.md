Components:

* Root
  * App
    * NavBar
    * (main components)

Routes, defined under App, that render the components under NavBar:

* /home
  * Home
* /login
  * SessionForm
* /signup
  * SessionForm
* /feed
  * PhotoIndex
    * PhotoIndexItem
* /photo/:photo_id
  * PhotoDetail
* /discover
  * PhotoIndex
    * PhotoIndexItem
* /user/:user_id
  * ProfileComponent
    * PhotoIndex
      * PhotoIndexItem
    * ProfileForm
    * UserIndex
      * UserIndexItem
* /user/:user_id/galleries
  * ProfileComponent
    * GalleryIndex
      * GalleryIndexItem
    * ProfileForm
    * UserIndex
      * UserIndexItem
* /gallery/:gallery_id
  * GalleryDetail
    * PhotoIndex
      * PhotoIndexItem
* /liked
  * PhotoIndex
    * PhotoIndexItem
* /upload
  * UploadForm