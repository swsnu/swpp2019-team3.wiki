2019/12/17, version 1.12

### Document Revision History
> Rev. 0.10 2019-10-19 - beta version

> Rev. 0.20 2019-10-19 - add images of frontend components and relations

> Rev. 0.30 2019-10-19 - edit minor details

> Rev. 1.00 2019-10-19 - basically completed

> Rev. 1.10 2019-12-17 - frontend components & frontend relations photo change

> Rev. 1.11 2019-12-17 - frontend algorithm: components(on change)

> Rev. 1.12 2019-12-17 - Update API table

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
- __Condition__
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


**5. upper_bar**
- clickLogoHandler(): Redirect to main page.
- clickNotificationHandler(): Set a flag state which decides to render Notification component.
- clickUpperBarProfileHandler(): Set a flag state which decides to render Notification component.
- clickSearchButtonHandler(search_keyword: string): Call setSearchKeyword of Search Redux to search papers, collections and users for the string user entered, then redirect to ‘Search Result Page’.
***
- onGetProfileImage(): Call getUserByUserId of User Redux to get the profile image of current user. Called by componentDidMount. 

**5-1. notification**
- onGetNotifyItem(notify_id: string): Call getNotifyItem of Notify Redux, then redirect to the source of each item of ‘notify_list’.
- onGetNotifications(): Call getNotifyList of Notify Redux to get every active notification. Called by componentDidMount.


**7. side_bar**
- clickHistoryHandler : Redirect to ‘History Page’. 
- clickSubscriptionHandler : Redirect to ‘Main Page’.
- clickMyCollectionsHandler : Redirect to ‘Collection Page’.


 

**12-1. paper_add_to_collection**
- clickDoneHandler(paper_id:number, collection_id:number): If the user chooses one of the existing collections, call onAddPaper of PaperAddToCollection to add the paper to one of the existing collection. If the user fills 
'new_collection' input area and chooses to make a new collection, call onMakeNewCollection of PaperAddToCollection to make a new collection and add the paper to the new collection. Redirect to the related ‘Paper Detail Page’ or ‘Collection Detail Page’ depending on the choice from the user.
***
- onGetCollections(user_id): Call getCollectionsByUserId of Collection Redux to get the list of collections the user created. Called by componentDidMount.
- onAddPaper(paper_id:number, collection_id:number): Call addCollectionPapers of Collection Redux to add the selected paper to the selected collection.
- onMakeNewCollection(collection_name:string, paper_id:number): Call makeNewCollection of Collection Redux to make a new collection including the selected paper.

**18. collection_invite_member**
- clickUserHandler(user_id: number): Store the id of the selected user as a part of the state.
- clickSearchButtonHandler(): Call onGetUsers of CollectionInviteMember to get information of the searched users, and show them instead of the previous user list.
- clickAddMemberButtonHandler(): Call onAddCollectionMember of CollectionInviteMember and pass the user_id from clickUserHandler to it, to add the user as a member of the collection. Call getCollection to apply the change on the collection.
- clickDoneButtonHandler(): Close this popup.
***
- onGetFollowings(user_id: number): Call getFollowings of User Redux to get the followings of the user and show them on ‘users’. Called by componentDidMount.
- onGetUsers(user_name: string): Call getUsersByUserName of User Redux to get the searched users and show them on ‘users’.
- onAddCollectionMember(collection_id: number, user_id: number): Call addCollectionMember of Collection Redux to add the selected user to members of the collection.

**19. collection_edit**
- _Condition_
  - If a user is the owner of the collection, there should be ‘delete_collection’ button. Otherwise, there should be ‘leave_collection’ button instead.
  - If a user is the owner of the collection, there should be ‘transfer_ownership’ button. Otherwise, it shouldn’t.
***
- clickApplyButtonHandler(): Call onSetCollectionNameAndDescription of CollectionEdit and pass the name and description which the user wrote to it, to change the name and description of the collection. Redirect to ‘Collection Detail Page’ of the collection.
- clickManageMemberButtonHandler(): Open ‘Collection Manage Member’ popup.
- clickTransferOwnershipButtonHandler(): Open ‘Collection Transfer Ownership’ popup.
- clickDeleteCollectionButtonHandler(): Open ‘Warning’ confirm. If the confirm is true, call onDeleteCollection of CollectionEdit to delete the collection. Redirect to ‘Collection Page’ of the user.
- clickLeaveCollectionButtonHandler(): Open ‘Warning’ confirm. If the confirm is true, call onRemoveCollectionMember of CollectionEdit to remove the requesting user from members of the collection. Redirect to ‘Collection Page’ of the user.
***
- onSetCollectionNameAndDescription(name: string, description: string): Call setNameAndDescription of Collection Redux to change the name and description of the collection.
- onDeleteCollection(collection_id: number): Call deleteCollection of Collection Redux to delete the collection.
- onRemoveCollectionMember(collection_id: number, user_id: number): Call setMember of Collection Redux to remove the requesting user from members of the collection. 

**19-1. collection_manage_member**
- clickInviteButtonHandler(): Open ‘Invite to the collection’ popup.
- clickRemoveMemberButtonHandler(user_id: number): Open ‘Warning’ confirm. If the confirm is true, call onRemoveCollectionMember of CollectionManageMember to remove the selected user from members of the collection.
- clickDoneButtonHandler(): Close this popup.
***
- onGetCollectionMembers(collection_id: number): Call getCollectionMembers of Collection Redux to get members of the collection and show them on ‘members’. Called by componentDidMount.
- onRemoveCollectionMember(collection_id: number, user_id: number): Call removeCollectionMember of Collection Redux to remove the selected user from members of the collection.

**19-2. collection_transfer_ownership**
- clickSetOwnerButtonHandler(user_id: number): Open ‘Warning’ confirm. If the confirm is true, call onSetCollectionOwner of CollectionTransferOwnership to change the owner of the collection. Close this popup.
- clickCancelButtonHandler(): Close this popup.
***
- onGetCollectionMembers(collection_id: number): Call getCollectionMembers of Collection Redux to get information of members of the collection. Called by componentDidMount.
- onSetCollectionOwner(collection_id: number, user_id: number): Call setOwner of Collection Redux to change the ownership of the collection.




### Frontend Algorithms - Subcomponents
**1. paper**

**2. review**

**3. collection**

**4. review_reply**
- _Condition_
  - If a user is the author of the reply, there should be 'edit' and 'delete' button. Otherwise, it shouldn’t.
  - If a user likes the reply, there should be 'unlike' button. Otherwise, there should be 'like' button.
***
- clickReplyEditButtonHandler(): Open 'Reply Edit' popup and if the user clicks confirm, call onSetReplyContent of ReviewReply.
- clickReplyDeleteButtonHandler(): Call onDeleteReply of ReviewReply.
- clickReplyLikeButtonHandler: Call onAddReplyLike of ReviewReply.
- clickReplyUnlikeButtonHandler(): Call onRemoveReplyLike of ReviewReply.
***
- onSetReplyContent(reply_id: number, title: string, content: string): Call setReplyContent of Review Reply Redux.
- onDeleteReply(reply_id: number): Call deleteReply of Review Reply Redux.
- onGetReplyLikesCount(reply_id: number): Call getReplyLikesCount of Review Reply Redux to get the number of the likes a reply gets.
- onGetReplyIsLiked(reply_id: number, user_id: number): Call getReplyIsLiked of Review Reply Redux to check if the user likes the reply or not.
- onAddReplyLike(reply_id: number, user_id: number): Call addReplyLike of Review Reply Redux to apply the like status of the reply.
- onRemoveReplyLike(reply_id: number, user_id: number): Call deleteReply of Review Reply Redux to delete a reply.

**5. collection_reply**
- _Condition_
  - If a user is the author of the reply, there should be 'edit' and 'delete' button. Otherwise, it shouldn’t.
  - If a user likes the reply, there should be 'unlike' button. Otherwise, there should be 'like' button.
***
- clickReplyEditButtonHandler(): Open 'Reply Edit' popup and if the user clicks confirm, call onSetReplyContent of CollectionReply.
- clickReplyDeleteButtonHandler(): Call onDeleteReply of CollectionReply.
- clickReplyLikeButtonHandler: Call onAddReplyLike of CollectionReply.
- clickReplyUnlikeButtonHandler(): Call onRemoveReplyLike of CollectionReply.
***
- onSetReplyContent(reply_id: number, title: string, content: string): Call setReplyContent of Collection Reply Redux.
- onDeleteReply(reply_id: number): Call deleteReply of Collection Reply Redux.
- onGetReplyLikesCount(reply_id: number): Call getReplyLikesCount of Collection Reply Redux to get the number of the likes a reply gets.
- onGetReplyIsLiked(reply_id: number, user_id: number): Call getReplyIsLiked of Collection Reply Redux to check if the user likes the reply or not.
- onAddReplyLike(reply_id: number, user_id: number): Call addReplyLike of Collection Reply Redux to apply the like status of the reply.
- onRemoveReplyLike(reply_id: number, user_id: number):  Call deleteReply of Collection Reply Redux to delete a reply.

**6. user**

**7. user_row**
- _Condition_
  - If UserRow is in the CollectionInviteMember, there should be addCollectionMemberButton. Otherwise, it shouldn’t.
  - If UserRow is in the CollectionManageMember, there should be removeCollectionMemberButton. Otherwise, it shouldn’t.
  - If UserRow is in the CollectionTransferOwnership, there should be setCollectionOwnerButton. Otherwise, it shouldn’t.

**8. profile_summary**

**9. notify_item**

**10. subscribe_item**

**11. paper_card**
- _Condition_
  - If PaperCard is in the CollectionEdit and a user is the member of the collection, there should be ‘remove_collection_paper’ button. Otherwise, there should be ‘add_collection_paper’ button instead.
  - If a user likes the paper, there should be ‘unlike’ button. Otherwise, there should be ‘like’ button.
***
- clickPaperCardContentHandler(paper_id: number): Redirect to ‘Paper Detail Page’ of the selected paper
- clickPaperCardLikeHandler(paper_id: number, user_id: number): Change the like status between the user and the paper by calling onAddPaperLike of PaperCard.
- clickPaperCardUnlikeHandler(paper_id: number, user_id: number): Change the like status between the user and the paper by calling onRemovePaperLike of PaperCard.
- clickPaperCardReviewsButtonHanlder(paper_id: number): Redirect to ‘Paper Detail Page’ of the selected paper and go to the ‘reviews’ area.
- clickAddCollectionPaperButtonHandler(): open ‘Adding to Collection’ popup.
***
- onAddPaperLike(paper_id: number, user_id: number): Call addPaperLike of Paper Redux to add the user to the list of users who like the paper.
- onRemovePaperLike(paper_id: number, user_id: number): Call removePaperLike of Paper Redux to remove the user from  the list of users who like the paper.
- onGetPaperLikesCount(paper_id: number): Call getPaperLikesCount of Paper Redux to get the number of likes the paper gets. Called by componentDidMount.
- onGetPaperIsLiked(paper_id: number, user_id: number): Call getPaperIsLiked of Paper Redux to check if the user likes the paper or not. Called by componentDidMount.

**11-1. paper_card_content**

**11-2. paper_card_keyword**
- onSearchPaperCardKeyword(keyword : string): Redirect to 'Search Result Page', passing the keyword to its search keyword.

**12. review_card**
- _Condition_
  - If a user likes the review, there should be ‘unlike’ button. Otherwise, there should be ‘like’ button.
***
- clickReviewCardContentHandler(review_id: number):  Redirect to ‘Review Detail Page’ of the selected review.
- clickReviewCardLikeHandler(review_id: number, user_id: number): Change the like status between the user and the review by calling onAddReviewLike of ReviewCard.
- clickReviewCardUnlikeHandler(review_id: number, user_id: number): Change the like status between the user and the review by calling onRemoveReviewLike of ReviewCard.
- clickReviewCardRepliesButtonHanlder(review_id: number): Redirect to ‘Review Detail Page’ of the selected review and go to the ‘replies’ area.
***
- onAddReviewLike(review_id: number, user_id: number): Call addReviewLike of Review Redux to add the user to the list of users who like the review.
- onRemoveReviewLike(review_id: number, user_id: number): Call removeReviewLike of Review Redux to remove the user from the list of users who like the review.
- onGetReviewLikesCount(review_id: number): Call getReviewLikesCount of Review Redux to get the number of likes the review gets. Called by componentDidMount.
- onGetReviewIsLiked(review_id: number, user_id: number): Call getReviewIsLiked of Review Redux to check if the user likes the review or not. Called by componentDidMount.

**12-1. review_card_content**


**13. collection_card**
- _Condition_
  - If a user is the member of the collection, there should be ‘invite’ and ‘edit’ button. Otherwise, they shouldn’t.
  - If a user likes the collection, there should be ‘unlike’ button. Otherwise, there should be ‘like’ button.
***
- clickCollectionCardContentHandler(collection_id: number): Redirect to ‘Collection Detail Page’ of the selected collection.
- clickCollectionCardLikeHandler(collection_id: number, user_id: number): Change the like status between the user and the collection by calling onAddCollectionLike of CollectionCard.
- clickCollectionCardUnlikeHandler(collection_id: number, user_id: number): Change the like status between the user and the collection by calling onRemoveCollectionLike of CollectionCard.
- clickCollectionCardRepliesButtonHanlder(collection_id: number): Redirect to ‘Collection Detail Page’ of the selected collection and go to the ‘replies’ area.
***
- onAddCollectionLike(collection_id: number, user_id: number): Call addCollectionLike of Collection Redux to add the user to the list of users who like the collection.
- onRemoveCollectionLike(collection_id: number, user_id: number): Call removeCollectionLike of Collection Redux to remove the user from the list of users who like the collection.
- onGetCollectionLikesCount(collection_id: number): Call getCollectionLikesCount of Collection Redux to get the number of likes the collection gets. Called by componentDidMount.
- onGetCollectionIsLiked(collection_id: number, user_id: number): Call getCollectionIsLiked of Collection Redux to check if the user likes the collection or not. Called by componentDidMount.

**13-1. collection_card_content**

**14. profile_card**
- clickProfileContentHandler(target_user_id: number): redirect to the ‘Profile Detail Page’ of the selected profile.
***
- onProfileCardFollow(current_user_id: number, target_user_id: number): Call addUserFollower of User Redux to add the current user to the list of followers of the owner of the profile page.
- onProfileCardUnfollow(current_user_id: number, target_user_id: number): Call removeUserFollower of User Redux to remove the current user from the list of followers of the owner of the profile page.

**14-1. profile_card_content**



### Frontend Algorithms - Redux
**1. user_redux**
- getUserByUserId(user_id: number) -> Promise<{status: number, data: User}>: Call backend api to get a user.
- getUsersByUserName(user_name: string) -> Promise<{status: number, data: User[]}>: Call backend api to get users with the matched name.
- getFollowersByUserId(user_id: number) -> Promise<{status: number, data: User[]}>: Call backend api to get followers of a user.
- getFollowingsByUserId(user_id: number) -> Promise<{status: number, data: User[]}>: Call backend api to get followings of a user.
- addUserFollowing(user_id: number, user_id: number) -> Promise<{status: number, data: User}>: Call backend api to add a new following to a user’s following list.
- removeUserFollowing(user_id: number, user_id: number) -> Promise<{status: number, data: User}>: Call backend api to delete a user from the following list of other user. 
- addUserFollower(user_id: number, user_id: number) -> Promise<{status: number, data: User}>: Call backend api to add a new follower to a user’s follower list.
- removeUserFollower(user_id: number, user_id: number) -> Promise<{status: number, data: User}>: Call backend api to delete a user from the follower list of other user. 
- setUserProfile(user_id: number, description: string, photo: number) -> Promise<{status: number, data: User}>: Call backend api to apply the change on a user’s profile.

**2. collection_redux**
- makeNewCollection(user_id: number, title: string, description: string) -> Promise<{status: number, data: Collection}>: Call backend api to make a new collection.
- getCollectionsByUserId(user_id: number) -> Promise<{status: number, data: Collection[]}>: Call backend api to get collections of a user.
- getCollection(collection_id: number) -> Promise<{status: number, data: Collection}>: Call backend api to get collection.
- getCollectionPapers(collection_id: number) -> Promise<{status: number, data: Paper[]}>: Call backend api to get papers of the collection.
- getCollectionMembers(collection_id: number) -> Promise<{status: number, data: User[]}>: Call backend api to get members of the collection.
- getCollectionReplies(collection_id: number) -> Promise<{status: number, data: Reply[]}>: Call backend api to get replies of the collection.
- setOwner(collection_id: number, user_id: number) -> Promise<{status: number, data: User}>: Call backend api to change the owner of the collection.
- setNameAndDescription(collection_id: nubmer, title: string, description: string) -> Promise<{status: number, data: Collection}>: Call backend api to to change the name and description of the collection.
- addCollectionPaper(collection_id: number, paper_id: number) -> Promise<{status: number, data: Collection}>: Call backend api to add the paper to the collection.
- removeCollectionPaper(collection_id: number, paper_id: number) -> Promise<{status: number, data: Paper}>: Call backend api to remove the paper from the collection.
- addCollectionMember(collection_id: number, user_id: number) -> Promise<{status: number, data: User}>: Call backend api to add the user to members of the collection.
- removeCollectionMember(collection_id: number, user_id: number) -> Promise<{status: number, data: User}>: Call backend api to remove the user from members of the collection.
- deleteCollection(collection_id: number) -> Promise<{status: number, data: Collection}>: Call backend api to delete the collection.
- getCollectionLikesCount(collection_id: number) -> Promise<{status: number, data: number}>: Call backend api to get the number of users who like the collection.
- getCollectionIsLiked(collection_id: number, user_id: number) -> Promise<{status: number, data: boolean}>: Call backend api to check if the user likes the collection.
- addCollectionLike(collection_id: number, user_id: number) -> Promise<{status: number, data: Collection}>: Call backend api to add the user to the list of the users who like the collection.
- removeCollectionLike(collection_id: number, user_id: number) -> Promise<{status: number, data: Collection}>: Call backend api to remove the user from the list of the users who like the collection.
 
**3. review_redux**
- makeNewReview(paper_id: number, user_id: number, content: string) -> Promise<{status: number, data: Review}>: Call backend api to make a new review.
- getReviewsByPaperId(paper_id: number) -> Promise<{status: number, data: Review[]}>: Call backend api to get reviews on the selected paper.
- getReviewsByUserId(user_id: number) -> Promise<{status: number, data: Review[]}>: Call backend api to get reviews written by the selected user.
- getRecentReviewsByUserId(user_id: number) -> Promise<{status: number, data: Review[]}>: Call backend api to get reviews which the user recently viewed.
- getReview(review_id: number) -> Promise<{status: number, data: Review}>: Call backend api to get the selected review
- setReviewContent(review_id:number, review_title: string, review_content: string) -> Promise<{status: number, data: Review}>: Call backend api to apply the title and content change of a review
- addReviewLike(review_id:number, user_id:number) -> Promise<{status: number, data: Review}>: Call backend api to add the user to the list of the users who like the review.
- removeReviewLike(review_id:number, user_id:number) -> Promise<{status: number, data: Review}>: Call backend api to remove the user from the list of the users who like the review.
- deleteReview(review_id:number) -> Promise<{status: number, data: Review}>: Call backend api to delete the review.
- getReviewLikesCount(review_id) -> Promise<{status: number, data: number}>: Call backend api to get the number of users who like this review.
- getReviewIsLiked(review_id:number, user_id:number) -> Promise<{status: number, data: boolean}>: Call backend api to check if the current user likes the review.
- consumeReview(review_id: number, user_id: number) -> Promise<{status: number, data: Review}>: Call backend api to log the user viewed the review.

**4. review_reply_redux**
- makeNewReply(review_id: number, user_id: number, content: string) -> Promise<{status: number, data: Reply}>: Call backend api to make a new reply.
- getRepliesByReviewId(review_id: number) -> Promise<{status: number, data: Reply}>: Call backend api to get replies related to the selected review.
- setReplyContent(reply_id: number, content:string) -> Promise<{status: number, data: Reply}>: Call backend api to set the content of the selected reply.
- addReplyLike(reply_id: number, user_id:number) -> Promise<{status: number, data: Reply}>: Call backend api to add the user to the list of the users who like the reply.
- removeReplyLike(reply_id: number, user_id:number) -> Promise<{status: number, data: Reply}>: Call backend api to remove the user from the list of the users who like the reply.
- deleteReply(reply_id: number) -> Promise<{status: number, data: Reply}>: Call backend api to delete the reply.
- getReplyLikesCount(reply_id) -> Promise<{status: number, data: number}>: Call backend api to get the number of users who like this reply.
- getReplyIsLiked(reply_id:number, user_id:number) -> Promise<{status: number, data: boolean}>: Call backend api to check if the current user likes the reply.

**5. collection_reply_redux**
- makeNewReply(review_id: number, user_id: number, content: string) -> Promise<{status: number, data: Reply}>: Call backend api to make a new reply.
- getRepliesByReviewId(review_id: number) -> Promise<{status: number, data: Reply}>: Call backend api to get replies related to the selected review.
- setReplyContent(reply_id: number, content:string) -> Promise<{status: number, data: Reply}>: Call backend api to set the content of the selected reply.
- addReplyLike(reply_id: number, user_id:number) -> Promise<{status: number, data: Reply}>: Call backend api to add the user to the list of the users who like the reply.
- removeReplyLike(reply_id: number, user_id:number) -> Promise<{status: number, data: Reply}>: Call backend api to remove the user from the list of the users who like the reply.
- deleteReply(reply_id: number) -> Promise<{status: number, data: Reply}>: Call backend api to delete the reply.
- getReplyLikesCount(reply_id) -> Promise<{status: number, data: number}>: Call backend api to get the number of users who like this reply.
- getReplyIsLiked(reply_id:number, user_id:number) -> Promise<{status: number, data: boolean}>: Call backend api to check if the current user likes the reply.

**6. paper_redux**
- getPaper(paper_id: number) -> Promise<{status: number, data: Paper}>: Call backend api to get the selected paper.
- getRecentPapersByUserId(user_id: number) -> Promise<{status: number, data: Paper[]}>: Call backend api to get papers which the user recently viewed.
- addPaperLike(user_id: number, paper_id: number) -> Promise<{status: number, data: Paper}>: Call backend api to add the user to the list of the users who like the paper.
- removePaperLike(user_id: number, paper_id: number) -> Promise<{status: number, data: Paper}>: Call backend api to remove the user from the list of the users who like the paper.
- getPaperLikesCount(paper_id) -> Promise<{status: number, data: number}>: Call backend api to get the number of users who like this paper.
- getPaperIsLiked(paper_id:number, user_id:number) -> Promise<{status: number, data: boolean}>: Call backend api to check if the current user likes the paper.
- consumePaper(paper_id: number, user_id: number) -> Promise<{status: number, data: Paper}>: Call backend api to log the user viewed the paper.

**7. auth_redux**
- signInRequest(user_id: string, user_pw: string) -> Promise<{status: number, data: User}>: Call backend api to log in. If the authentication succeeds, call ‘sign_in_succeed()’ and redirect to the main page. Otherwise, call ‘signInFail()’.
- signInSucceed() -> Promise<{status: number, data: User}>: Stores the state that indicates the user has been logged in. Not supposed to be called alone, only used by ‘signInRequest’. 
- signInFail() -> Promise<{status: number, data: User}>: Stores the state that indicates the login request has been failed. Not supposed to be called alone, only used by ‘signInRequest’.
- signUpRequest(user_id: string, user_pw: string) -> Promise<{status: number, data: User}>: Call backend api to make a new account. If the process succeeds, call ‘signUpSucceed()’ and redirect to the main page. Otherwise, call ‘signUpFail()’.
- signUpSucceed() -> Promise<{status: number, data: User}>: Stores the state that indicates the new user account has been made and the user has been logged in. Not supposed to be called alone, only used by ‘signInRequest’. 
- signUpFail() -> Promise<{status: number, data: User}>: Stores the state that indicates the new user failed to make a new account. Not supposed to be called alone, only used by ‘signInRequest’. 
- signOut(user_id: string) -> Promise<{status: number, data: User}>: Stores the state that indicates the user has been logged in and call backend api to log out.

**8. notify_redux**
- getNotifyList(user_id: string) -> Promise<{status: number, data: NotifyItem[]}>: Call backend API to get all unchecked notification items for the user.
- getNotifyItem(notify_id: string) -> Promise<{status: number, data: NotifyItem}>: Call backend API to make a notification item as read and redirects to the source page of the item.

**9. subscribe_redux**
- getSubscriptions(user_id: string) -> Promise<{status: number, data: SubscribeItem[]}>:: Call backend API to get all subscription items for the user.

**10. search_redux**
- getPaperSearchResults(keyword: string) -> Promise<{status: number, data: PaperCard[]}>:  Call backend API to get the list of a paper search result.
- getCollectionSearchResults(keyword: string) -> Promise<{status: number, data: CollectionCard[]}>: Call backend API to get the list of a paper search result.
- getProfileSearchResults(keyword: string) -> Promise<{status: number, data: ProfileCard[]}>: Call backend API to get the list of a paper search result.
- setSearchKeyword(keyword: string) -> Promise<{status: number, data: string}> : set the ‘keyword’ state in reducer as ‘keyword’ argument.

### Frontend Relations
The frontend relations between components and reduxes and between components, especially in relation to navigation are as follows.

![frontendrelations](https://user-images.githubusercontent.com/35531071/70972093-e8968680-20e5-11ea-980d-e02977eea1ed.png)

## Backend Design
Our backend design is based on RESTful API. But it is slightly different from the traditional principle. To get a specific object, its id is used as the parameter, not included in the path.

![api_table](https://user-images.githubusercontent.com/35535636/70988806-d2002780-2105-11ea-8e24-436737b60a8f.png)