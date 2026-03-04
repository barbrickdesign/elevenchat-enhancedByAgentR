ElevenChat
==========

A Snapchat clone written in Swift developed for the iPhone.

###AUTHORS
- Cameron Dershem
- Terrence Kunstek
- Eleven Fifty

###COPYRIGHT
- Cameron Dershem

###LICENSE
- ...

CHANGELOG
=========

### v1.1.0
- Fixed critical bug in `ChatPicture`: `fromUser` and `toUser` Parse keys were
  swapped in their property setters, causing photos to be sent to the wrong user
- Added `logout()` method to `RootViewController` that calls `ChatUser.logOut()`
  and re-presents the login screen
- Fixed crash risk in `FriendCell.checkBoxTapped`: replaced forced-unwrap of
  `theFriendship!` with a safe `guard let` pattern
- Removed all debug `println` statements from `FriendsViewController`,
  `RootViewController`, `CameraViewController`, `ColorViewController`, and
  `AppDelegate`
- Removed commented-out dead code and stale debug URLs from `FriendsViewController`
  and `AppDelegate`
