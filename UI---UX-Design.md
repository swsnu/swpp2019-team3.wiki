2019/09/23, version 0.1

### Document Revision History
> Ver 0.1 2019-09-23 - initial version (UI Draft)

## UI Diagram
![UI_draft_2](https://user-images.githubusercontent.com/54832818/65426646-98dc5200-de4b-11e9-9f19-ed7f2f072947.png)

This is the UI flow chart of PapersFeed. Only user-side view chart is posted for current version.

This is the draft of user interface design, components may be added or deleted during development.

More detail information are described as below.

## Description
- **Intro Page**
  - Brief image and introduction for our services
  - Users can either sign in or sign up at intro page.
  - We provide search box at intro page, so log-in is an option for using our search services.
- **Main Page**
  - The main page contains Upper Bar, Side Bar and some other information. The functions of upper bar and side bar are listed at the followings. _(NOTE : Please assume that every page marked as purple on the chart also includes upper bar and side bar.)_
  - Users can view papers that they have read recently and subscribed
  - Recommendations
    - Papers recommendation based on what a user have read
    - Papers that the friends have read
- **Upper Bar**
  - The upper bar shows our logo, search box, 'My Account' and 'Sign Out' buttons.
  - By clicking our logo, users can go back to the main page
  - **Search box** 
    - Always locates at the upper side of PapersFeed (except for the intro page)
    - Provides papers, people, groups browsing in one box
    - **Searching Papers** _(searching others are at followings)_
      - Paper specifications and its original link (external)
      - Adding paper to the user's collection
      - Users can leave comments on the paper
- **Side Bar**
  - Provides personal functions as social networking service
  - **My Collections** : Users can check papers in their collections
  - **History** : Shows papers that have read and comments by user
  - **Notification** : Recent activities, such as new papers or comments written by friends.
  - **Message** : Check incoming messages and send to other users.
  - **Friends** : Manage user's friend list and see the profile of a friend.
  - **Groups** : Make new groups, manage group list, view group's page.