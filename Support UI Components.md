This page summarizes the out-of-the-box user interface (UI) components included with the Community Android SDK's `lia-ui` module. For an overview of our API, see [Community iOS SDK API reference](Community-iOS-SDK-API-reference#about-the-providers).

* [About the view controllers](#about-the-view-controllers)
* [Understanding the table components](#understanding-the-table-components)

## About the view controllers
The Support UI package includes the following view controllers:

* LiProfieViewController - manages the UI for the User Profile view
* LiBoardfViewController - manages the UI of topic messages when viewing a board screen
* LiBaseNewMessageViewController - the base view controller for LiNewMessageViewController and LiReplyViewController
* LiNewMessageViewController - manages the UI for the New Message screen. Inherits from BaseNewMessageViewController
* LiReplyViewController - manages the UI for the Reply screen. Inherits from BaseNewMessageViewController
* LiBaseBrowseViewController - the base view controller for screens browse boards and categories
* LiBrowseViewController - manages the UI for browsing the Community structure
* LiChooseBoardViewController - manages the UI for browsing the Community structure to select a board in which to post a new message
* LiTopicListViewController - manages the UI for topic message lists
* LiMessageViewController - manages the UI for a message view screen
* LiHomeViewController - manages the UI for a Community Home screen where users can see latest posts, start a topic, and browse the Community structure

## Understanding table components
The Community iOS SDK UI includes several table views that display Community categories, boards, and messages.

We provide several classes that create different portions of a table view.

| Table Cell Class | Description |
| ---------------- | ----------- |
| LiTopicTableViewCell | Creates a table cell to display a topic message including author login, author avatar, subject, relative post date/time, kudo count, and a mechanism to open the message thread to see topic and all replies.<br><br>Uses LiTopicCellModel. |
| LiMessageDetailTableViewHeader |Used in tables that display a message thread. Creates a header cell Accepted Solutions or Discussions (posts in a thread not marked as a solution).<br><br>No cell models required.  |
| LiMessageDetailTableViewCell | Used in tables that display a message thread. Creates a table cell to display message details including body, author login, author avatar, kudo count, and accepted solution status (if applicable to the discussion style of the message) for the topic message. LiMessageRepliesTableViewCell is used to show all the replies to the original cell.<br><br>Uses LiMessageDetailTableViewCellModel. |
| LiMessageRepliesTableViewCell | Used in tables that display a message thread to display replies to the original topic.<br><br>Uses LiMessageDetailTableViewCellModel. |
| LiPostInTableViewCell | Used when posting a new message. Creates a table cell that displays the board in which a message is posted or will be posted. Includes a mechanism to choose a board, if needed.<br><br>Uses LiPostInTableViewCellModel |
| LiTopicNameTableViewCell | Used when posting or editing a message. Creates a table cell to enter or edit the subject line of a topic message.<br><br>Uses LiTopicNameTableViewCellModel. |
| LiPostDetailsTableViewCell | Used when composing a new message or editing an existing message.<br><br>No cell model required. |
| LiImageTableViewCell | Used when composing a new message or editing an existing message. Creates a table cell that displays an image uploaded while creating or editing a message.<br><br>No cell models required.  |
| LiBrowseTableViewCell | Used when browsing the Community structure.<br><br>Uses LiBrowseTableViewCellModel. |
| LiProfileTableViewCell | Used in a user's profile screen. Creates a table cell that contains the user's avatar and login name.<br><br>Uses ProfileTableViewCellModel. |

### Table cells in a Community iOS app UI
This section shows our table view cell classes in different iOS app screens.  

* [Topic table cells in a topic message list](#topic-table-cells-in-a-topic-message)
* [Topic and Message Detail Table cells in a Message view](#topic-and-message-detail-table-cells-in-a-message-view)
* [Table cells in a Post Message screen](#table-cells-in-a-post-message-screen)
* [Table cells in a Profile screen](#table-cells-in-a-profile-screen)

#### Topic table cells in a topic message list
This screen is an example of a Home screen for a Community app. It shows recent topics posted in user-specific and community-wide topic message lists.

<img src="https://s3-us-west-2.amazonaws.com/lithium-android-sdk/docs/img/LiTopicTableViewCell.png" alt="Topic Table View Cell" width="75%" height="75%">

#### Topic and Message Detail Table cells in a Message view
This example screen shows a message view that shows a topic message and replies. Replies marked as an Accepted Solution appear in a separate table from general replies that have not been accepted as a solution. A header cell separates the different sections of the table.

<img src="https://s3-us-west-2.amazonaws.com/lithium-android-sdk/docs/img/TopicMessageDetailMessageHeaderViewCell.png" alt="Topic Table View Cell" width="75%" height="75%">

#### Table cells in a Post Message screen
This example screen is used to post a new topic message in the community.

<img src="https://s3-us-west-2.amazonaws.com/lithium-android-sdk/docs/img/NewMessageTableViewCells.png" alt="Topic Table View Cell" width="75%" height="75%">

#### Table cells in a Profile screen
This example screen shows a user's profile. It includes basic Profile data (avatar and login name) along with recent topics posted by the user.

<img src="https://s3-us-west-2.amazonaws.com/lithium-android-sdk/docs/img/LiProfileTableViewCell.png" alt="Topic Table View Cell" width="75%" height="75%">

