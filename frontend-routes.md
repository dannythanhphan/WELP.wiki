# Frontend Routes

The components will be organized like:
* `Root`
  * `App`
    * `NavBar`
    *  main components will go here
    * `Footer`
The following routes will be in App.jsx and will render the components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/search`
  * `BusinessIndex`
    * `BusinessIndexItem`
* `/biz/:bizId`
  * `BusinessShow`
  * `ReviewIndex`
* `/user/:userId`
  * `ProfilePage`
  * `ReviewIndex`