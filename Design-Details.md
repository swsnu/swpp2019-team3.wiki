2019/12/17, version 1.14

### Document Revision History
> Rev. 0.10 2019-10-19 - beta version

> Rev. 0.20 2019-10-19 - add images of frontend components and relations

> Rev. 0.30 2019-10-19 - edit minor details

> Rev. 1.00 2019-10-19 - basically completed

> Rev. 1.10 2019-12-17 - frontend components & frontend relations photo change

> Rev. 1.11 2019-12-17 - frontend algorithm: components

> Rev. 1.12 2019-12-17 - Update API table

> Rev. 1.13 2019-12-17 - frontend subcomponents

> Rev. 1.14 2019-12-17 - frontend Redux actions


# Design Details
## Frontend Design

### Frontend Components
This is frontend components, subcomponents, and redux(about actions and reducers). The attributes and functions(or cases of actions) are listed in each box.

![components](https://user-images.githubusercontent.com/35531071/70972194-2abfc800-20e6-11ea-90fa-4a974cf389d1.png)


### Frontend Algorithms - Components

**1. CollectionDetail**
- _Condition_
  - If a user is the member of the collection, there should be ‘invite’
  - If a user is the owner of the collection, there should be 'invite' and 'manage' button
  - If a user is in pending state(invited to the collection), there should be 'accept' and 'dismiss' button
  - If a user likes the collection, there should be ‘unlike’ button(empty heart) and if a user does not like the collection, there should be ‘like’(full heart) button.
***
- getAuthorizedInfo(): Redirect to 'Main Page' if the collection is private and user is not a member of the collection. Call getPaperTrigger() if the collection is not private or the user is a member/owner of the collection. Called by componentDidMount.
- getPapersTrigger(pageNum: number): Call onGetCollectionPapers of CollectionDetail to get papers of the collection.
- addNewReplyHandler(): Call onMakeNewReply of CollectionDetail to add a new reply to the collection.
- handleClickDeletePaper(): Call onDeleteCollectionPaper of CollectionDetail to delete a paper from the collection.
- paperCardMaker(): Return PaperCard
- clickMoreButtonHandler(): Call onGetReplies of CollectionDetail to get replies for the next page
- handleCollectionPapers(): Call forEachHalde of CollectionDetail to get each paper page of the collection
- forEachHandlePaper(i: numer): Call onGetCollectionPapers of CollectionDetail to get papers on the specific page.
- initCollectionDetail(): Call onGetCollection and onGetMembers of CollectionDetail to get information of the collection. Called by componentDidMount.
- handleReplies(): Call forEachHaldeReply of CollectionDetail to get each reply page of the collection
- forEachHandleReply(i: number): Call onGetReplies of CollectionDetail to get replies on the specific page.
- clickLikeButtonHandler(): Call onLikeCollection of CollectionDetail to change the like status between the user and the collection.
- clickUnlikeButtonHandler(): Call onUnlikeCollection of CollectionDetail to change the like status between the user and the collection.
***
- onGetCollection(collectionId: dict): Call getCollection of Collection Redux to get the specific collection.
- onGetCollectionPapers(collectionId: dict): Call getCollectionPapers of Collection Redux to get information of the papers included in the collection. 
- onGetReplies(collectionId: dict): Call getReplieseByCollection of Collection Redux to get information of the replies about the collection.
- onGetMembers(collectionId: dict): Call getCollectionMembers of Collection Redux to get members of the collection.
- onLikeCollection(collectionId: dict): Call likeCollection of Collection Redux to add the user to the list of the users who like the collection. 
- onUnlikeCollection(collectionId: dict): Call unlikeCollection of Collection Redux to remove the user from the list of the users who like the collection. 
- onMakeNewReply(reply: dict): Call makeNewReplyCollection of Reply Redux to add a reply to the collection.
- onAcceptInvitation(collectioId: dict): Call acceptIniviation of Collection Redux to accept the invitation to the collection.
- onDismissInivitation(collectionId: dict): Call dissmissInvitation of Collection Redux to dismiss the invitation to the collection. 
- onDeleteCollectionPaper(collectionAndPaper: dict): Call deleteCollectionPaper of Collection Redux to remove the paper from the collection.
- onLeaveCollection(collectionId: dict): Call leaveCollection of Collection Redux to leave the collection.

**2. Collection List**
- getCollectionsTrigger(pageNum: number): Call onGetCollections of CollectionList to get collections. Called by componentDidMount/componentDidUpdate.
- getSharedCollectionsTrigger(pageNum: number): Call onGetSharedCollections of CollectionList to get shared collections. Called by componentDidMount.
- cardsMaker(): Return CollectionCard/componentDidUpdate.
***
- onGetCollections(userId: dict): Call getCollectionsByUserId of Collection Redux to get the list of collections in which the user is owner or member.
- onGetSharedCollections(userId: dict): Call getSharedCollectionsByUserId of Collection Redux to get the list of shared collections in which the user is owner or member.

**3. Collection Mange**
- updateCollectionHanlder(): Call onUpdateCollectionInfo of CollectionMange to update collection.
***
- onGetCollection(collectionId: dict): Call getCollection of Collection Redux to get information of the collection. Called by componentDidMount.
- onUpdateCollectionInfo(newCollectionInfo: dict): Call setTitleAndDescription of Collection Redux to update the collection.
- onDeleteCollection(collectionId: dict): Call deleteCollection of Collection Redux to delete the collection.
- onChangeCollectionType(collectionId: number, collectionType: string): Call changeCollectionType of Collection Redux to change the type(public/private) of the collection.

**4. History**
- clickPaperMoreHandler(): Call onGetPaperLike of History to get the papers on the next page.
- clickCollectionMoreHandler(): Call onGetCollectionLike of History to get the collections on the next page.
- clickReviewMoreHanlder(): Call onGetReviewLike of History to get the reviews on the next page.
- paperCardMaker(): Return PaperCard.
- reviewCardMaker(): Return ReviewCard.
- collectionCardMaker(): Return CollectionCard.
***
- onGetReviewLike(pageNum: dict): Call getReviewLike of Review Redux to get reviews the user liked. Called by componentDidMount.
- onGetPaperLike(pageNum: dict): Call getPaperLike of Paper Redux to get papers the user liked. Called by componentDidMount
- onGetCollectionLike(pageNum: dict): Call getCollectionLike of Collection Redux to get collections the user liked. Called by componentDidMount.

**5. Init**
- checkHandler(): Manage check box on the page.
- clickMoreHanlder(): Call onGetKeywords() of Init to get keywords for the next page.
- clickConfirmHandler(): Call onMakeTaste() of Init to save keywords user liked.
***
- onGetKeywords(pageNum: dict): Call getKeywordsInit of Auth Redux to get keywords for recommendation. Called by componentDidMount. 
- onMakeTaste(keywords: dict): Call makeTasteInit of Auth Redux to save keywords user like for recommendation.

**6. Intro**

**7. Main**

**8. Paper Detail**
- _Condition_
  - If a user likes the paper, there should be unlike button. If a user does not like the paper, there should be ‘like’ button.
***
- getReviewTrigger(pageNum: number): Call onGetReviewsByPaper of Paper Detail to get reviews of the paper. Called by componentDidMount.
- reviewMaker(): Return Review Card.
- handleClickReviewAddButton(): Redirect to 'Review Create Page'.
***
- onGetPaper(paperId: dict): Call getPaper of Paper Redux to get the information about the paper. Called by componentDidMount.
- onGetReviewsByPaper(paperId: number, pageNum: number): Call getReviewsByPaperId of Review Redux to get the list of reviews on the paper. 

**9. Review Control**
- _Condition_
  - If mode is 0, it is related to 'Review Create Page'. There should be 'Create Button'.
  - If mode is 1, it is related to 'Review Edit Page'. There should be 'Edit Button'.
***
- handleAnonymous(): Check if the review is anonymous.
- clickButtonHanlder(): Call onMakeNewReview() of Review Control to make a new review and redirect to ‘Paper Detail Page’ of the related paper if mode is  0. Call onSetReview of Review Control to update review and redirect to ‘Review Detail Page’ of the review if mode is 1.
- handleChange(): Handle the input change.
***
- onMakeNewReview(review: dict): Call makeNewReview of Review Redux to save the new review.
- onSetReview(review: dict): Call setReviewContent of Review Redux to update the review.
- onGetReview(reviewId: dict): Call getReview of Review Redux to get information of the review.  Called by componentDidMount.
- onGetPaper(paperId: dict): Call getPaper of Paper Redux to get information of the paper.  Called by componentDidMount.

**10. Review Detail**
- _Condition_
  - If a user is the author of the review, there should be ‘Edit’ and ‘Delete’ button. Otherwise, they shouldn’t. 
  - If a user likes the review, there should be 'unlike' button and if a user does not like the review, there should be 'like' button.
***
- clickMoreButtonHanlder(): Call onGetReplies of Review Detail to get replies for the next page.
- handleReplies(): Call forEachHandleReply of ReviewDetail to get each reply page of the review.
- forEachHandleReply(i: number): Call onGetReplies of ReviewDetail to get replies on the specific page.
- initReviewDetail(): Call onGetReview of Review Detail to get information of the review.
- clickLikeButtonHandler(): Call onLikeReview of ReviewDetail to change the like status between the user and the review.
- clickUnlikeButtonHandler(): Call onUnlikeReview of ReviewDetail to change the like status between the current user and the review.
- clickEditButtonHandler(): Redirect to ‘Review Edit Page’ of the selected review.
- clickDeleteButtonHandler(): Call onDeleteReview of ReviewDetail to delete the selected review and redirect to ‘Paper Detail Page’ of the related paper.
- clickReplyAddButtonHandler(): Call onMakeNewReply of ReviewDetail to add a reply and show the newly created reply.
- handleChange(): Handle the input change.
***
- onGetReview(reviewId: dict): Call getReview of Review Redux to get the information about the review. 
- onGetReplies(reviewId: dict): Call getRepliesByReview of Reply Redux to get the list of replies on the review.
- onMakeNewReply(reply: dict): Call makeNewReplyReview of Reply Redux to add a new reply.
- onDeleteReview(reviewId: dict): Call deleteReview of Review Redux to delete the review.
- onLikeReview(reviewId: dict): Call likeReview of Review Redux to add like to the review.
- onUnlikeReivew(reviewId: dict): Call unlikeReview of Review Redux to delete like to the review.

**11. Search Result**
- handleScroll(): Handle Scroll on search result.
- searchTrigger(): Call onSearchPaper, onSearchCollection, and onSearchUser of Search Result to get search results. Called by componentDidMount.
- viewPaperMoreHandler(): Call onSearchPaper of Search Result to get papers for the next page.
- paperCardsMaker(): Return Paper Card.
- paperCardDistributor(): Handle paper search result on ‘Search Result Page’.
- collectionCardsMaker(): Return Collection Card.
- userCardsMaker(): Return User Card.
***
- onSearchPaper(searchWord: dict): Call searchPaper of Paper Redux. 
- onSearchCollection(searchWord: string, pageNum: number): Call search Collection of Collection Redux.
- onSearchUser(searchWord: string, pageNum: number): Call search User of User Redux. 

**12. Subscription**
- handleScroll(): Handle Scroll on subscriptions.
- viewMore(): Call onGetSubscriptions of Subscription and viewMoreNext of Subscription to get more subscription items.
- viewMoreNext(): Call onGetRecommendations and addRecoToSub() of Subscription to get more recommendation items.
- addRecoToSub(): Handle subscriptions and recommendations on ‘Main Page’.
- paperCardMaker(): Return Paper Card.
- collectionCardMaker(): Return Collection Card.
- reviewCardMaker(): Return Review Card.
- cardMaker(): Call paperCardMaker, collectionCardMaker, reviewCardMaker of Subscription depepding on the type of the selected card.
***
- onGetSubscriptions() : Call getSubscriptions of Auth Redux to get subscription items. Called by componentDidMount. 
- onGetRecommendations(): Call getRecommendations of Auth Redux to get recommendation items. Called by componentDidMount.

**13. Tutorial**
- handleStart(): Redirect to ‘Init Page’ or ‘Main Page’ depending on the previous url(sign up/ others).

**14. Account Setting**
- checkPhotoBoxHandler(): Handle the change of the profile photo of the user.
- clickApplyButton(): Call onEditMyInfo of Account Setting to update user profile.
- photoCheckMaker(index: number): Return Photo Check Box.
***
- onEditMyInfo(newUserInfo: dict): Call editUserInfo of User Redux to update user information.
- onGetMe(): Call getMe of Auth Redux to get the user’s information.

**15. Profile Detail**
  - If a user is the owner of the profile page, there should be the 'edit' button. Otherwise, there should be the 'Follow'/’Unfollow' button.
  - If the user follows the owner, there should be 'unfollow' button and if the user does not follow the owner, there should be 'Follow' button.
***
- clickFollowerListHandler():  Redirect to ‘Follower List Page’.
- clickFollowingListHandler(): Redirect to ‘Following List Page’.
- clickEditHandler(): Redirect to ‘Profile Edit Page’.
- clickFollowHandler(): Change the follow status between the user and the owner of the profile by calling onFollow of Profile Detail.
- clickUnfollowHandler(): Change the follow status between the user and the owner of the profile by onUnFollow of Profile Detail.
- clickCollectionMoreHandler(): Show the list of collections created by the owner on the next page by calling onGetCollections of Profile Detail.
- clickReviewMoreHandler(): Show the list of reviews created by the owner on the next page by calling onGetReviews of Profile Detail.
- collectionCardMaker(collection: dict): Return Collection Card.
- reviewCardMaker(review: dict): Return Review Card.
- initProfileDetail(): Call onGetUser, onGetCollections, onGetReviews of Profile Detail to get the information of owner of ‘Profile Detail Page’. Called by componentDidMount.
***
- onGetUser(userId: dict): Call getUserByUserId of User Redux to get the information of the owner of ‘Profile Detail Page’.
- onGetCollections(userId: dict): Call getCollectionsByUserId of Collection Redux to get the list of collections created by the owner of the profile. 
- onGetReviews(userId: dict): Call getReviewsByUserId of Review Redux to get the list of reviews written by the owner of the profile.
- onFollow(targetId: dict): Call addUserFollowing of User Redux to add the current user to the list of followers of the owner of the profile page.
- onUnFollowr(targetId: dict): Call removeUserFollowing of User Redux to remove the owner of the profile page from the list of followings of the user.

**16. User List**
- getUsersTrigger(pageNum: number): Call onFollowingUser if mode is followings, call onFollowerUser if mode is followers, and call onGetMembers if mode is “members” of User List.
- userCardsMaker(user: dict): Return User Card. 
***
- onFollowerUser(userId: dict): Call getFollowersByUserId of User Redux to get followers of the selected user.
- onFollowingUser(userId: dict): Call getFollowingsByUserId of User Redux to get followings of the selected user.
- onGetMembers(collectionId: number, pageNum: number): Call getCollectionMembers of Collection Redux to get members of the collection.


### Frontend Algorithms - Subcomponents
**1. LikeButton**

**2. SubItemButton**

**3. Collection - CollectionCard**
- clickCollectionCardLikeHandler()
- clickCollectionCardUnlikeHandler()
***
- onLikeCollection(collectionId: dict)
- onUnlikeCollection(collectionId: dict)

**4. Collection - CollectionEntry**

**5. Header**
- getNotiTrigger(pageNum: number)
- keyPressHandler(e: event)
- handleScroll()
- openNoti()
- handleNotis()
- forEachHandleNoti(i: number)
- handleChange(e: event)
- clickSignoutButtonHandler()
- readNotiHandler(notificationId: number)
***
- onSignout()
- onGetNoti(pageNum: number)
onReadNoti(notificationId: number)

**6. Modal - AddPaperModal**
- getCollectionsTrigger(pageNum: number)
- handleScroll()
- equalTwoChecked(before: array, curr: array)
- openAddPaperHandler()
- checkHandler(collection: dict) 
- clickCancelHandler()
- clickUpdateButtonHandler()
***
- onGetCollectionsWithContains(userAndPaper: dict)
- onMakeNewCollection(collection: dict)
- onAddPaper(collectionsAndPaper: dict)

**7. Modal - CreateNewCollectionModal**
- clickOpenHandler()
- clickCreateHandler()
- clickCancelHandler()
- handleCheckPrivate()
***
- onCreateNewCollection(collection: dict)

**8. Modal - GoMyCollectionsModal**
- clickUpdateButtonHandler()
- clickGotoButtonHandler()
- clickCancelHandler()

**9. Modal - IntroModal**
- openSignupHandler()
- openSigninHandler()
- clickSignupButtonHandler()
- clickSigninButtonHandler()
- clickCancelHandler()
***
- onSignup(user: dict)
- onSignIn(user: dict)

**10. Modal - InviteToCollectionModal**
- handleScroll()
- clickOpenHandler()
- getFollowingsTrigger(pageNum: number)
- clickSearchHandler()
- searchUsersTrigger(pageNum: number)
- clickCancelHandler()
- clickInviteUsersHandler()
- checkHandler(user: dict)
- userEntryMapper(arr: array)
***
- onGetFollowingsNotInCollection(userId: number, collectionId: number, pageNum: number)
- onSearchUsersNotInCollection(keyword: string, collectionId: number, pageNum: number)
- onInviteUsers(collectionId: number, userIdList: array)

**11. Modal - ManageCollectionMemberModal**
- getMembersTrigger(pageNum: number, includesMe: bool)
- handleScroll()
- refreshMembers()
- clickOpenHandler()
- clickCloseHandler()
- clickKickOffEnableHandler()
- clickKickOffCancelHandler()
- checkHandler(user: dict)
***
- onDeleteMembers(collectionId: number, memberIdList: array)
- onGetMembers(collectionId: number, pageNum: number, includesMe: bool)

**12. Modal - TransferOwnershipModal**
- handleScroll()
- getMembersTrigger(pageNum: number)
- clickOpenHandler()
- clickCancelHandler()
- checkHandler(user: dict)
***
- onTransferOwnership(collectionId: number, targetUserId: number)
- onGetMembers(collectionId: number, pageNum: number, includesMe: bool)

**13. Modal - WarningModal**
- clickOpenHandler()
- clickConfirmHandler()
- clickCloseHandler()

**14. Paper - PaperCard**
- processKeywords(type: string)
- clickPaperCardLikeHandler()
- clickPaperCardUnlikeHandler()
***
- onLikePaper(paperId: dict)
- onUnlikePaper(paperId: dict)

**15. Paper - PaperSpec**
- processKeywords(type: string)
- clickPaperSpecLikeHandler()
- clickPaperSpecUnlikeHandler()
***
- onLikePaper(paperId: dict)
- onUnlikePaper(paperId: dict)

**16. Photo - PhotoCheckBox**

**17. Photo - PhotoDisplayer**

**18. PrivateRoute**
***
- onGetMe()

**19. Reply**
- clickReplyEditButtonHandler()
- clickReplyDeleteButtonHandler()
- clickReplyLikeButtonHandler()
- clickReplyUnlikeButtonHandler()
- handleChange(e: event)
- clickConfirmButtonHandler() 
- clickCancelButtonHandler()
- handleClose()
***
- onLikeReply(replyId: dict)
- onUnlikeReply(replyId: dict)
- onEditReplyReview(reply: dict)
- onDeleteReplyReview(replyId: dict)
- onEditReplyCollection(reply: dict)
- onDeleteReplyCollection(replyId: dict)

**20. Review - ReviewCard**
- clickReviewCardLikeHandler()
- clickReviewCardUnlikeHandler()
***
- onLikeReview(reviewId: dict)
- onUnlikeReview(reviewId: dict)

**21. SideBar

**22. User - UserCard**
- clickFollowHandler()
- clickUnfollowHandler()
***
- onFollow(targetId: dict)
- onUnfollow(targetId: dict)

**23. User - UserEntry



### Frontend Algorithms - Redux Actions

#### NOTE: Every action function has its own sub-function, 'success' and 'failure' function. They are called by its main function after the main function get the response from backend. If the response contains successful result, 'Success' function will be called and stores response status and data. Otherwise, 'failure' function will be called and stores error status and code.

**1. Auth**

- signup: (user: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend API 'POST /api/user' to make a new account. If the process succeeds, call ‘signupSuccess’. Otherwise, call ‘signupFailure’.

- signin: (user: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/session' to log in. If the authentication succeeds, call ‘signinSuccess’. Otherwise, call ‘signinFailure’.

- signout: () => (dispatch: any) => Promise&lt;any&gt;:  Call backend api 'DELETE /api/session' to log out. If the process succeeds, call 'signoutSuccess'. Otherwise, call 'signoutFailure'.

- getMe: () => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/user/me' to get current user's information. If the process succeeds, call 'getMeSuccess'. Otherwise, call 'getMeFailure'.

- getNoti: (pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/notification' to get current user's notifications. If the process succeeds, call 'getNotiSuccess'. Otherwise, call 'getNotiFailure'.

- readNoti: (notificationId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'PUT /api/notification' to mark a notification as read. If the process succeeds, call 'readNotiSuccess'. Otherwise, call 'readNotiFailure'.

- getSubscriptions: (pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/subscription' to get current user's subscription feed. If the process succeeds, call 'getSubscriptionsSuccess'. Otherwise, call 'getSubscriptionsFailure'.

- getRecommendations: (pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/recommendation' to get the paper recommendation result for current user. If the process succeeds, call 'getRecommendationsSuccess'. Otherwise, call 'getRecommendationsFailure'.

- getKeywordsInit: (pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/keyword/init' to get popular keywords for newcomers in PapersFeed. If the process succeeds, call 'getKeywordsInitFailure'. Otherwise, call 'getKeywordsInitFailure'.

- makeTasteInit: (keywords: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/recommendation/init' to store selected keywords in Init page. If the process succeeds, call 'makeTasteInitSuccess'. Otherwise, call 'makeTasteInitFailure'.





**2. Collection**
- makeNewCollection: (collection: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'POST /api/collection' to make a new collection. If the process succeeds, call 'makeNewCollectionSuccess'. Otherwise, call 'makeNewCollectionFailure'.

- getCollectionsByUserId: (params: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/collection/user' to get all collections of a user. If the process succeeds, call 'getCollectionsByUserIdSuccess'. Otherwise, call 'getCollectionsByUserIdFailure'.

- getSharedCollectionsByUserId: (userId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/collection/user/shared' to get shared collections of a user. If the process succeeds, call 'getSharedCollectionsByUserIdSuccess'. Otherwise, call 'getSharedCollectionsByUserIdFailure'.

- getCollection: (collectionId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/collection' to get a collection. If the process succeeds, call 'getCollectionSuccess'. Otherwise, call 'getCollectionFailure'.

- getCollectionPapers: (collectionId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/paper/collection' to get papers of a collection. If the process succeeds, call 'getCollectionPapersSuccess'. Otherwise, call 'getCollectionPapersFailure'.

- getCollectionMembers: (collectionID: any, pageNum: any, includesMe?: boolean) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/user/collection' to get members of a collection. If the process succeeds, call 'getCollectionMembersSuccess'. Otherwise, call 'getCollectionMembersFailure'.

- setOwner: (collectionId: any, targetUserId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'PUT /api/user/collection' to change the owner of a collection. If the process succeeds, call 'setOwnerSuccess'. Otherwise, call 'setOwnerFailure'.

- acceptInvitation: (collectionId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'PUT /api/user/collection/pending' to accept an invitation to a collection. If the process succeeds, call 'acceptInvitationSuccess'. Otherwise, call 'acceptInvitationFailure'.

- dismissInvitation: (collectionId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'DELETE /api/user/collection/pending' to reject an invitation to a collection. If the process succeeds, call 'dismissInvitationSuccess'. Otherwise, call 'dismissInvitationFailure'.

- setTitleAndDescription: (collectionInfo: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'PUT /api/collection' to change the title and description of a collection. If the process succeeds, call 'setTitleAndDescriptionSuccess'. Otherwise, call 'setTitleAndDescriptionFailure'.

- addCollectionPaper: (collectionsAndPaper: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'PUT /api/paper/collection' to add a paper to the collection. If the process succeeds, call 'addCollectionPaperSuccess'. Otherwise, call 'addCollectionPaperFailure'.

- leaveCollection: (collectionId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'DELETE /api/user/collection/self' to leave a collection. If the process succeeds, call 'leaveCollectionSuccess'. Otherwise, call 'leaveCollectionFailure'.

- addNewMembers: (collectionId: any, userIdList: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'POST /api/user/collection' to add new users to the list of members of a collection. If the process succeeds, call 'addNewMembersSuccess'. Otherwise, call 'addNewMembersFailure'.

- deleteMembers: (collectionId: any, userIdList: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'DELETE /api/user/collection' to kick users off from a collection. If the process succeeds, call 'deleteMembersSuccess'. Otherwise, call 'deleteMembersFailure'.

- deleteCollection: (collectionId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'DELETE /api/collection' to delete a collection. If the process succeeds, call 'deleteCollectionSuccess'. Otherwise, call 'deleteCollectionFailure'.

- likeCollection: (collectionId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/like/collection' to like a collection. If the process succeeds, call 'likeCollectionSuccess'. Otherwise, call 'likeCollectionFailure'.

- unlikeCollection: (collectionId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/like/collection' to unlike a collection. If the process succeeds, call 'unlikeCollectionSuccess'. Otherwise, call 'unlikeCollectionFailure'.

- searchCollection: (searchWord: any, pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/collection/search' to get the list of collection search result. If the process succeeds, call 'searchCollectionSuccess'. Otherwise, call 'searchCollectionFailure'.

- getCollectionLike: (pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/collection/like' to get a list of collection current user has liked. If the process succeeds, call 'getCollectionLikeSuccess'. Otherwise, call 'getCollectionLikeFailure'.

- changeCollectionType: (collectionId: any, collectionType: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'PUT /api/collection/type' to change the type of a collection. If the process succeeds, call 'changeCollectionTypeSuccess'. Otherwise, call 'changeCollectionTypeFailure'.

- deleteCollectionPaper: (collectionAndPaper: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/paper/collection' to remove a paper from a collection. If the process succeeds, call 'deleteCollectionPaperSuccess'. Otherwise, call 'deleteCollectionPaperFailure'.





**3. Paper**
- getPaper: (paperId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/paper' to get a paper. If the process succeeds, call 'getPaperSuccess'. Otherwise, call 'getPaperFailure'.

- likePaper: (paperId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/like/paper' to like a paper. If the process succeeds, call 'likePaperSuccess'. Otherwise, call 'likePaperFailure'.

- unlikePaper: (paperId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/like/paper' to unlike a paper. If the process succeeds, call 'unlikePaperSuccess'. Otherwise, call 'unlikePaperFailure'.

- searchPaper: (searchWord: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/paper/search' to get the result of searching papers for given keyword. If the process succeeds, call 'searchPaperSuccess'. Otherwise, call 'searchPaperFailure'.

- getPaperLike: (pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/paper/like' to get the list of papers current user has liked. If the process succeeds, call 'getPaperLikeSuccess'. Otherwise, call 'getPaperLikeFailure'.





**4. Reply**
- getRepliesByCollection: (collectionIdAndPage: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/reply/collection' to get the list of replies on a collection. If the process succeeds, call 'getRepliesByCollectionSuccess'. Otherwise, call 'getRepliesByCollectionFailure'.

- getRepliesByReview: (reviewIdAndPage: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/reply/review' to get the list of replies on a review. If the process succeeds, call 'getRepliesByReviewSuccess'. Otherwise, call 'getRepliesByReviewFailure'.

- makeNewReplyCollection: (reply: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/reply/collection' to make a new reply on a collection. If the process succeeds, call 'makeNewReplyCollectionSuccess'. Otherwise, call 'makeNewReplyCollectionFailure'.

- makeNewReplyReview: (reply: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/reply/review' to make a new reply on a review. If the process succeeds, call 'makeNewReplyReviewSuccess'. Otherwise, call 'makeNewReplyReviewFailure'.

- editReplyCollection: (reply: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'PUT /api/reply/collection' to edit a reply on a collection. If the process succeeds, call 'editReplyCollectionSuccess'. Otherwise, call 'editReplyCollectionFailure'.

- editReplyReview: (reply: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'PUT /api/reply/review' to edit a reply on a review. If the process succeeds, call 'editReplyReviewSuccess'. Otherwise, call 'editReplyReviewFailure'.

- deleteReplyCollection: (replyId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/reply/collection' to delete a reply on a collection. If the process succeeds, call 'deleteReplyCollectionSuccess'. Otherwise, call 'deleteReplyCollectionFailure'.

- deleteReplyReview: (replyId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/reply/review' to delete a reply on a review. If the process succeeds, call 'deleteReplyReviewSuccess'. Otherwise, call 'deleteReplyReviewFailure'.

- likeReply: (replyId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/like/reply' to like a reply. If the process succeeds, call 'likeReplySuccess'. Otherwise, call 'likeReplyFailure'.

- unlikeReply: (replyId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/like/reply' to unlike a reply. If the process succeeds, call 'unlikeReplySuccess'. Otherwise, call 'unlikeReplyFailure'.





**5. Review**
- makeNewReview: (review: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/review' to create a new review. If the process succeeds, call 'makeNewReviewSuccess'. Otherwise, call 'makeNewReviewFailure'.

- getReviewsByPaperId: (paperId: any, pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/review/paper' to get reviews on a paper. If the process succeeds, call 'getReviewsByPaperIdSuccess'. Otherwise, call 'getReviewsByPaperIdFailure'.

- getReviewsByUserId: (userId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/review/user' to get reviews written by specific user. If the process succeeds, call 'getReviewsByUserIdSuccess'. Otherwise, call 'getReviewsByUserIdFailure'.

- getReview: (reviewId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/review' to get a review. If the process succeeds, call 'getReviewSuccess'. Otherwise, call 'getReviewFailure'.

- setReviewContent: (review: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'PUT /api/review' to edit the content of a review. If the process succeeds, call ' Success'. Otherwise, call ' Failure'.

- likeReview: (reviewId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'POST /api/like/review' to like a review. If the process succeeds, call 'likeReviewSuccess'. Otherwise, call 'likeReviewFailure'.

- unlikeReview: (reviewId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/like/review' to unlike a review. If the process succeeds, call 'unlikeReviewSuccess'. Otherwise, call 'unlikeReviewFailure'.

- deleteReview: (reviewId: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'DELETE /api/review' to delete a review. If the process succeeds, call 'deleteReviewSuccess'. Otherwise, call 'deleteReviewFailure'.

- getReviewLike: (pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/review/like' to get reviews that current user has liked. If the process succeeds, call 'getReviewLikeSuccess'. Otherwise, call 'getReviewLikeFailure'.






**6. User**
- getUserByUserId: (userId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/user' to get a user. If the process succeeds, call 'getUserByUserIdSuccess'. Otherwise, call 'getUserByUserIdFailure'.

- getFollowersByUserId: (userId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/user/followed' to get the list of followers of a user. If the process succeeds, call 'getFollowersByUserIdSuccess'. Otherwise, call 'getFollowersByUserIdFailure'.

- getFollowingsByUserId: (userId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'GET /api/user/following' to get the 1ist of users that follows the selected user. If the process succeeds, call 'getFollowingsByUserIdSuccess'. Otherwise, call 'getFollowingsByUserIdFailure'.

- addUserFollowing: (targetUserId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'POST /api/follow' to follow an user. If the process succeeds, call 'addUserFollowingSuccess'. Otherwise, call 'addUserFollowingFailure'.

- removeUserFollowing: (targetuserId: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'DELETE /api/follow' to unfollow an user. If the process succeeds, call 'removeUserFollowingSuccess'. Otherwise, call 'removeUserFollowingFailure'.

- editUserInfo: (newUserInfo: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api 'PUT /api/user' to change information of current user. If the process succeeds, call 'editUserInfoSuccess'. Otherwise, call 'editUserInfoFailure'.

- searchUser: (searchWord: any, pageNum: any) => (dispatch: any) => Promise&lt;any&gt;: Call backend api 'GET /api/user/search' to get the user search result for given keyword. If the process succeeds, call 'searchUserSuccess'. Otherwise, call 'searchUserFailure'.

- searchUserNotInCollection: (searchWord: any, collectionId: any, pageNum: any) => (dispatch: any) => Promise&lt;void&gt;: Call backend api '/api/user/search/collection' to get the user search result for given keyword, excluding users not in the certain collection. 


### Frontend Relations
The frontend relations between components and reduxes and between components, especially in relation to navigation are as follows.

![frontendrelations](https://user-images.githubusercontent.com/35531071/70972093-e8968680-20e5-11ea-980d-e02977eea1ed.png)

## Backend Design
Our backend design is based on RESTful API. But it is slightly different from the traditional principle. To get a specific object, its id is used as the parameter, not included in the path.

![api_table](https://user-images.githubusercontent.com/35535636/70988806-d2002780-2105-11ea-8e24-436737b60a8f.png)