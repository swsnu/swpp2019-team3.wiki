2019/12/17, version 1.25

### Document Revision History
> Rev. 1.00 2019-10-05 - initial version

> Rev. 1.01 2019-10-05 - minor changes in format of user stories for readability

> Rev. 1.10 2019-10-19 - update UI design(equal to that of System Architecture)

> Rev. 1.20 2019-12-17 - Update User Stories - Main Page

> Rev. 1.21 2019-12-17 - UI specification updated

> Rev. 1.22 2019-12-17 - Update User Stories - Profile/Account Setting, Collection features

> Rev. 1.23 2019-12-17 - Update User Stories - Paper/Review(anonymous)/Reply features

> Rev. 1.24 2019-12-17 - Update User Stories - Public/Private Collections

> Rev. 1.25 2019-12-17 - Some UI photos added & changed


# PapersFeed: Requirements and Specification Document

# Project Abstract
PapersFeed is a web service which could help people explore the world of papers. It stores and exploits metadata of existing papers and paper-related activities of our users so that users could retrieve and react to them easily. Users could do more organized and efficient study with the help of PapersFeed, searching for papers, writing more reviews, creating their own collections, and getting paper-recommendations from the service. Also, PapersFeed helps them interact with other users as a social media. They might make ‘learning-mates’ interested in similar fields, but also get to know people in unfamiliar areas. Whoever they follow, users access their collections, reviews, and even make a nice collection together. So, it is definite that Papersfeed could help anyone who reads papers by bridging not only the gap between people and papers, but also the gap between people who study different fields.


# Customer
General customers of Papersfeed would be people who want to search for papers and save information, especially their thoughts or interpretations about papers as a form of collections or reviews. And specific customers of Papersfeed would be people who want to read and organize papers together with members of their research teams or for group projects. People who want to get information not only about a specific field, but also about many academic areas would also be specific customers.


# Competitive Landscape
One of potential competitors is ‘arxiv-sanity’. Arxiv-sanity is the service that attempts to deal with papers on ‘Arxiv’, the academic DB. It allows users to ‘search for papers, sort papers by similarity to any paper, see recent popular papers’, ‘add papers to a personal library, and get personalized recommendations’ of Arxiv papers. These features are included in goals PapersFeed seeks. However, PapersFeed is different and better at some important points.

**INTERACT**

We emphasize interactions between users about collections. In other words, our service focuses more on characteristics of social media. Unlike libraries of arxiv-sanity, our users can access collections of other users. They can subscribe and view activities of their followings all the time. Additionally, although discussion threads exist on detailed pages of papers in arxiv-sanity, users of it can write comment only in chronological order, between other comments. But on PapersFeed, users leave their own reviews on papers so that the reviews are independent of each other. This allows users to discuss multiple points in parallel about a single paper.

**ORGANIZE**

Unlike the single and static library of arxiv-sanity, collections of PapersFeed are created on demands of users. When they get interested in some topics, they can create a new collection, name it, and add descriptions to it. Users of PapersFeed also can create shared collections in which multiple users can manage included papers and share their thoughts about them.

**INTEGRATE**

Most services like arxiv-sanity and ScienceWISE only supports papers of specific academic DBs or specific fields. But there are more papers in the world than that. PapersFeed is based on meta information of papers which every academic DB provides. Although users can’t download some papers directly on our service, they can organize and share their academic experience without limitation, and get recommendations for all those papers.


# User Stories
## Intro Page (Sprint 2)
**1**
```
As a university student who visits PapersFeed for the first time to get some help for a report,
I want to sign up for PapersFeed
so that I can organize my study and get information about papers related to the report easily.
```

Acceptance test
```
Feature: Users can create an account of PapersFeed
Scenario: Sign up for PapersFeed
Given I am on ‘Intro Page’ 
And I have not signed up for this service
When I press ‘Sign up’ button
Then I should see ‘Sign Up’ popup
When I enter “kosumin”, “6755”, “kosumin98@snu.ac.kr” into  ‘ID’ , ‘Password’ and ‘email’ input areas 
And press ‘Sign Up’ button -(1), (2)
Then I should be a member of Papersfeed and see ‘Sign In’ popup

Exception (1): Have an account with the email entered already
Exception (2): Not fill the input areas completely, such as ‘ID’, ‘Password’ and ‘email’
```

**2**
```
As a professor who wants to use Papersfeed again,
I want to sign in to PapersFeed
so that I can access the web service and see my collections 
```

Acceptance test
```
Feature: Users can sign in to their account 
Scenario: Log in to PapersFeed
Given I am on ‘Intro Page’ 
And I have an account for PapersFeed already
When I press ‘Sign in’ button
Then I should see ‘Sign in’ popup
When I enter “dockim”, “1234” into  ‘ID’ and ‘Password’ input areas - (1)
And press ‘Sign in’ button 
Then I should be on ‘Main Page’ of PapersFeed

Exception (1): Not fill ‘ID’ and ‘password’ input areas correctly or completely
```

## Main Page / Search Result Page
### Upper bar: Logo (Sprint 3)
**1**
```
As a graduate student,
I want to go to main page at any time
so that I can see a review from my colleague posted just about a minute
```

Acceptance test
```
Feature: Users can go to main page from any page except for the intro page
Scenario: Go to main page from my profile page
Given I am on my profile page
When I click 'PapersFeed' logo
Then I should be on the main page
```

### Upper bar: Search (Sprint 3)
**2**
```
As an undergraduate planning to write a report,
I want to search papers related with the topic
so that I can get some help with my report
```

Acceptance test
```
Feature: Users can search papers in PapersFeed’s DB
Scenario: Get information of papers as results of searching 
Given I am on ‘Main Page’
When I type keywords or titles in ‘search’ on the ‘Upper bar’
And I press ‘Search’ button on the ‘Upper bar’ - (1)
Then I should be on ‘Search Result’ Page with ‘Paper’ tab
And I should see papers with the keywords or titles

Exception (1): search input is empty
```

**3**
```
As a graduate student of an university,
I want to find my lab’s collection related to “ML” in PapersFeed
so that I can see papers of the collection
```

Acceptance test
```
Feature: Users can search collections in PapersFeed
Scenario: Get information of collections as results of searching 
Given I am on ‘Main Page’
When I type “ML” in ‘search’ on the ‘Upper bar’
And I press ‘Search’ button on the ‘Upper bar’ - (1)
Then I should be on ‘Search Result’ Page with ‘Paper’ tab
When I press ‘Collection’ tab
Then I should be on ‘Search Result’ Page with ‘Collection’ tab
And I should see collections with keywords or a name related to “Machine Learning”

Exception (1): search input is empty
```

**4**
```
As a researcher,
I want to find my co-worker in PapersFeed
so that I can see her/his activities or collections and have opportunities to follow her/him
```

Acceptance test
```
Feature: Users can search other users in PapersFeed’s DB
Scenario: Get information of “K”, one of my co-workers as results of searching 
Given I am on ‘Main Page’
When I type “K” in ‘search’ on the ‘Upper bar’
And I press ‘Search’ button on the ‘Upper bar’ - (1)
Then I should be on ‘Search Result’ Page with ‘Paper’ tab
When I press ‘People’ tab
Then I should be on ‘Search Result’ Page with ‘People’ tab
And I should see users with a name similar to “K”

Exception (1): search input is empty
```

### Upper bar: My account (Sprint 2)
**5**
```
As a researcher who studies papers long enough today using PapersFeed,
I want to sign out of this service
so that I can stop working and get some rest, protecting my account
```

Acceptance test 
```
Feature: Users can log out of PapersFeed
Scenario: Sign out of PapersFeed
Given I am logged in to PapersFeed,
When I press ‘My Account’ button on the ‘Upper bar’
Then I should see the expanded ‘My Account’ window
When I press ‘Log out’ button on the window
Then I should be logged out and on ‘Intro Page’
```

**6**
```
As an undergraduate student who prepare final reports,
I want to look over my collections and reviews
so that I can get some insights from my past activities
```

Acceptance test 
```
Feature: Users can get information about their accounts, such as personal descriptions, collections, reviews, and following information
Scenario: See information about a user’s own account, such as his personal description, collections, reviews, and following information
Given I am logged in to PapersFeed 
And I am on ‘Main Page’
When I press ‘My account’ button on the ‘Upper bar’
Then I should see the expanded ‘My Account’ window
When I press ‘My Profile’ button on the window
Then I should be on ‘Profile’ page 
And I see the information about my account
```

**7**
```
As an undergraduate student,
I want to change my information in PapersFeed
so that I can let other users know my new interest and tastes
```

Acceptance test 
```
Feature: Users can go to Account Setting Page
Scenario: Go to Account Setting page to change information about a user
Given I am logged in to PapersFeed 
And I am on ‘Main Page’
When I press ‘My account’ button on the ‘Upper bar’
Then I should see the expanded ‘My Account’ window
When I press ‘Account Setting’ button on the window
Then I should be on ‘Account Setting’ page
And I see the information about my account and activated buttons
```

**8**
```
As an undergraduate student,
I want to change my information in PapersFeed
so that I can let other users know my new interest and tastes
```

Acceptance test 
```
Feature: Users can go to Account Setting Page
Scenario: Go to Account Setting page to change information about a user
Given I am logged in to PapersFeed 
And I am on ‘Main Page’
When I press ‘My account’ button on the ‘Upper bar’
Then I should see the expanded ‘My Account’ window
When I press ‘Account Setting’ button on the window
Then I should be on ‘Account Setting’ page
And I see the information about my account and activated buttons
```

**9**
```
As a user who is new to this service,
I want to more information about how to use PapersFeed
so that I can learn more about PapersFeed
```

Acceptance test
```
Feature: Users can go to Tutorial Page
Scenario: Go to Tutorial Page to learn more about PapersFeed
Given I am logged in to PapersFeed 
And I am on ‘Main Page’
When I press ‘My account’ button on the ‘Upper bar’
Then I should see the expanded ‘My Account’ window
When I press ‘Tutorial’ button on the window
Then I should be on ‘Tutorial’ page
And I see the information about PapersFeed
```

### Upper bar: Notifications (Sprint 4)
**10**
```
As a student who interact with other users actively,
I want to receive notifications, such as new replies to my reviews and new invitations to shared collections
so that I can react to them easily
```

Acceptance test 
```
Feature: Users can get new notifications about new replies to the users’ reviews and new invitations to shared collections
Scenario: Get notifications about new replies to users’ reviews and new invitations to shared collections
Given I am on ‘Main page’ 
And I get some replies and invitations,
When I press ‘Notifications’ button on the ‘Upper bar’
Then I should see the expanded ‘Notifications’ window and lists of notifications
```

**11**
```
As a student who is often invited to shared collections,
I want to receive notifications of the invitations and get to pages of the collections
so that I can interact with other users immediately
```

Acceptance test 
```
Feature: Users can get new notifications about new invitations to shared collections
Scenario: Get notifications about a new invitation to a shared collection, “React”
Given I am on ‘Main page’
When I press ‘Notifications’ button on the ‘Upper bar’
Then I should see the expanded ‘Notifications’ window and lists of notifications
When I press the title, “React” on the notification list
Then I should be on ‘Collection’ page of “React” 
```

### Side bar: Main and Feed (Sprint 4)
**12**
```
As a university student who follows many users of Papersfeed,
I want to know new activities of the users that I follow 
so that I can get information for my further study
```

Acceptance test
```
Feature: Users can see new activities of other users they follow, such as making new collections, adding new papers to collections and creating reviews, and paper recommendations
Scenario: See new activities of other users I follow and paper recommendations from Papersfeed
Given I am logged in to Papersfeed,
When I press ‘Main’ button or ‘Logo’ button or do nothing right after login,
Then I should be on ‘Main Page’ 
And I see Subscription feed consisting of new activities from other users I follow and paper recommendations from Papersfeed
```

**13**
```
As a student who has to finish my report,
I want to see papers that other users who I follow have added to their collections
so that I can get help for my report
```

Acceptance test 
```
Feature: Users can access papers that other users who they follow have added to their collections on the feed
Scenario: Get information about a paper, “Faust” that a user, “YY” has added to one of her collections, “German Literature”
Given I am on ‘Main Page’ 
And I follow “YY”,
When I press the title of “Faust” on my feed
Then I should be on ‘Paper Page’ of “Faust”
```

**14**
```
As a student who follows “HJ”,
I want to see new collections of “HJ”
so that I can get help for my study
```

Acceptance test 
```
Feature: Users can access new collections of other users who they follow on the feed
Scenario: Get information about a new collection, “Energy Consumption” of a user, “HJ”
Given I am on ‘Main Page’ 
And I follow “HJ”,
When I press the name of “Energy Consumption” on my feed
Then I should be on ‘Collection’ page of “Energy Consumption”
```

**15**
```
As a graduate student who follows one of my professors, “E”,
I want to see the reviews of him on my feed
so that I can learn many things from him
```

Acceptance test 
```
Feature: Users can access reviews of users that they follow on the feed
Scenario: Get information about a review, “Good to read” on my feed, which “E” wrote
Given I am on ‘Main Page’ 
And I follow “E”,
When I press the title of “Good to read” on my feed,
Then I should be on ‘Review Detail’ of “Good to read” 
```

**16**
```
As a professor who needs something new to read,
I want to access papers which Papersfeed recommends to me
so that I can study more papers
```

Acceptance test 
```
Feature: Users can access papers that Papersfeed recommends to them on the feed
Scenario: Get information about a paper “Faust” on my feed, which Papersfeed recommends to me 
Given I am on ‘Main Page’,
When I press the title of “Faust” on my feed, which Papersfeed recommends to me
Then I should be on ‘Paper Page’ of “Faust”
```

### Side bar: Collection (Sprint 3)
**17**
```
As a student interested in many fields of study,
I want to look at my paper-collections
so that I can figure out exactly what I have studied
```

Acceptance test
```
Feature: Users can see their collections of papers
Scenario: Get a list of paper-collections
Given I am logged in to PapersFeed and on ‘Main Page’,
When I press ‘Collection’ button on the ‘Side bar’
Then I should be on ‘My Collection’ page 
And I see the list of my paper-collections
```

### Side bar: History (Sprint 3)
**18**
```
As an undergraduate student who needs to select a topic of study ,
I want to see the history of papers, reviews, and collections that I have liked
so that I can find out what I have been interested in recently
```

Acceptance test 
```
Feature: Users can look through their history related to papers, reviews, and collections
Scenario: See the history of papers that I have read and reviews that I have written
Given I am on ‘Main Page’
and I liked the 'A Semi-Supervised Approach to Detecting Stance in Tweets' paper,
When I press ‘History’ button on the ‘Side bar’
Then I should be on ‘History’ page with 'Paper' tab
And I see the list of papers that I have liked
```


## Profile Page / Account Setting Page
### Following/ Followed (Sprint 3)
**1**
```
As a student who is interested in machine learning
I want to follow "Prof. Alphago" who may be familiar with machine learning
so that I can check his or her paper collections.
```

Acceptance test
```
Feature: A user can add the other user's profile to his or her following list when he or she is watching the profile page
Scenario: Adding "Prof. AlphaGo"'s profile to my following list when I am on that user' profile page
Given I am on "Prof. AlphaGo"'s profile page
When I press "Follow" button
Then I should see "Unfollow" button
And I should see a popup which says "The user has been followed."
```

**2**
```
As a postgraduate student gathering information to write a thesis
I want to unfollow a user who has different interests with my own
so that I can focus on the information what I need
```

Acceptance test
```
Feature: A user can unfollow the other user
Scenario: Unfollow the other user and remove the user's profile from my following list
Given I am on the other user's profile page who I follow
When I press "Unfollow" button
Then I should see "Follow" button
And I should see a message that says "The user has been unfollowed."
```

**3**
```
As a student in a new class of "Professor X",
I want to see professor's profile page
so that I can see his profile photo.
```

Acceptance test
```
Feature: A user can see the other user's profile page that he or she follows
Scenario: Open the profile of "Professor X" from the list of people I follow
Given I am on my ‘Profile’ page
When I press ‘Following’ button
Then I see the list of people I follow
When I press the profile of "Professor X" from the list
Then I should be on ‘Profile’ page of “Professor X"
```

**4**
```
As a professor who opened a new lecture class,
I want to see the profile page of "Henry" who follows me
so that I can see how much papers he or she has read.
```

Acceptance test
```
Feature: A user can see the other user's profile page who follows him or her
Scenario: Open the profile page of "Henry" from the list of people who follows me
Given I am on my  ‘Profile" page
When I press ‘Follower’ button
Then I see the list of people who follows me
When I press the profile of "Henry" from the list
Then I should be on "Profile” page of “Henry"
```

**5**
```
As a researcher,
I want to see users followed by my co-worker
so that I can know her/his interests.
```

Acceptance test
```
Feature: Users can see users followed by other users
Scenario: View followings list of the user “Hyeonsoo”
Given I am on ‘Profile’ of the user “Hyeonsoo”
Then I should see number of followings on ‘Followings’
When I press ‘Followings’
Then I should be on ‘Followings List’
And I should see ‘Name’ and other brief description of users followed by “Hyeonsoo”
```

**6**
```
As a graduate student,
I want to see users following me
so that I can know who are interested in my academic experience.
```

Acceptance test
```
Feature: Users can see users following other users
Scenario: View followers list of the user her/himself
Given I am on my ‘Profile’
Then I should see number of followers on ‘Followers’
When I press ‘Followers’
Then I should be on ‘Followers List’
And I should see ‘Name’ and other brief description of users following me
```

### User information: Collections and Reviews (Sprint 3)
**7**
```
As a undergraduate,
I want to view collections of an scholar of the field I majoring in
so that I can know about recent issues of the field
```

Acceptance test
```
Feature: Users can see collections of other users in their profile
Scenario: View collections of the user “P.F.”
Given I am on ‘Profile’ of the user “P.F.”
Then I should see ‘Collections’ created by “P.F.”
When I press ‘more’ on ‘Collections’
Then I should be on ‘Collections (more)’
And I should see more collections created by “P.F.”
```

**8**
```
As a graduate student,
I want to check reviews of my professor
so that I can know her/his interests.
```

Acceptance test
```
Feature: Users can see reviews written by other users in their profile
Scenario: View reviews written by the user “Jimin”
Given I am on ‘Profile’ of the user “Jimin”
Then I should see ‘Reviews’ written by “Jimin”
When I press ‘more’ on ‘Reviews’
Then I should be on ‘Reviews (more)’
And I should see more reviews written by “Jimin”
```

**9**
```
As a new member of the lab, “301”
I want to read papers which "Jackson" has read
so that I can catch up with current issues of my lab.
```

Acceptance test
```
Feature: A user can open ‘Paper Page’ of a paper from the other user's collection
Scenario: Open ‘Paper Page’ of "The example of paper" from "Collection 1", which is in "Jackson"'s collection
Given I am on "Jackson”'s ‘Profile’ page
When I press ‘Collection’ tab button
Then I should see the list of public collections of "Jackson"
When I press "Collection 1" - (1)
Then I should be on ‘Collection’ page of "Collection 1"
When I press "The example of paper" from the list of papers
Then I should be on ‘Paper Page’ of "The example of paper" - (2)

Exception (1): The list of public collections is empty.
Exception (2): The list of paper in "Collection 1" is empty.
```

**10**
```
As a researcher of “Professor X”’s team,
I want to read the review that "Professor X" wrote on ‘Paper Page’ of "Research on Anti-material”
So that I can see how "Professor X" thinks about that paper.
```

Acceptance test
```
Feature: User can read a review written by the other user via his or her profile page.
Scenario: See the review "My opinion on the paper" on "Research on Anti-material" written by "Professor X" via his profile.
Given I am on "Professor X'”s ‘Profile’ page
When I click ‘Reviews’ tab button
Then I should see the list of reviews written by "Professor X"
When I click "My opinion on the paper" from the list
Then I should be on ‘Review Detail’ of "My opinion on the paper" 
```

### Account Setting (Sprint 2)
**11**
```
As a new member of "lab zero"
I want to change my profile photo 
So that people can see my recent photo
```

Acceptance test
```
Feature: User can change his or her profile photo.
Scenario: Change my profile photo from "Image A" to "Image B"
Given I am on my ‘Profile’ page
Then I should see my profile image as "Image A"
When I press ‘Setting’ button
Then I should be on ‘Account Setting’ page
When I press one of photos in the ‘Edit profile photo’ section
When I press 'Apply’ button and 'Go to Profile' button
Then I should be on my ‘Profile’ page
And I should see my profile image as "Image B"
```

**12**
```
As a new member of "lab zero"
I want to change my profile description as "working in Lab Zero"
So that people can see that I am a member of "lab zero".
```

Acceptance test
```
Feature: User can change his or her profile description.
Scenario: Change my profile description from "text A" to "text B"
Given I am on my ‘Profile’ page
Then I should see my profile description as "text A"
When I press ‘Setting’ button
Then I should be on ‘Account Setting’ page
When I fill ‘Edit description’ with "text B" 
And I press ‘Apply’ button and 'Go to Profile' button
Then I should be on my ‘Profile’ page
And I should see my profile description as "text B"
```


## History Page (Sprint 4)
**1**
```
As a student who has to finish my report,
I want to see papers that I have read recently
so that I can check my understanding is correct
```

Acceptance test 
```
Feature: Users can access papers that they have read recently again
Scenario: Get information about one of recently-read papers, “Kant” 
Given I am on ‘History’ page,
When I press ‘Paper you have read’ tab 
And I press the name of “Kant”  from the list of papers that I have read
Then I should be on ‘Paper Page’ of “Kant”
```

**2**
```
As a professor who has written reviews about papers,
I want to see the reviews in detail 
so that I can see new replies to the reviews
```

Acceptance test 
```
Feature: Users can access reviews that they have written recently
Scenario: Get information about one of recently-written reviews, “Terrible”
Given I am on ‘History’ page,
When I press ‘Reviews you have written’ tab 
And the title of “Terrible” from the list 
Then I should be on ‘Review Detail’ of “Terrible”
```


## Collection Detail Page / Manage Collection Page
### Manage the collection list : access & add (Sprint 3)
**1**
```
As a student majoring in computer engineering,
I want to see the list of papers on my collection related to machine learning
so that I can figure out what I should study again to make a web service using ML
``` 

Acceptance test 
```
Feature: Users can see the list of papers included in one of their collections
Scenario: Get the list of papers from a collection, “Web and ML”
Given I have created some collections 
And I am on ‘My Collection’ page,
When I press “Web and ML” from the collection list
Then I should be on ‘Collection’ page of “Web and ML” 
And I see which papers are included in it
```

**2**
```
As a researcher who starts a new research in psychology,
I want to make a new collection about the topic
so that I can organize my study and manage papers conveniently
```

Acceptance test 
```
Feature: Users can make a new collection of papers
Scenario: Create a new collection, “Development Psychology”
Given I am on ‘My Collection’ page
When I press ‘New Collection’ button
Then I should see ‘New Collection’ popup
When I fill ‘Name’ and ‘Description’ input areas with “Development Psychology” and “For my new research” - (1)
And I press ‘Confirm’ button
Then I should be on ‘Collection’ page of “Development Psychology” 

Exception (1): Not fill the input areas for the name and description completely 
```

**3**
```
As a researcher who starts a new research in psychology,
I want to make a new private collection about the topic
so that I can organize my study and other users cannot see my study
```

Acceptance test 
```
Feature: Users can make a new private collection of papers
Scenario: Create a new private collection, “Development Psychology”
Given I am on ‘My Collection’ page
When I press ‘New Collection’ button
Then I should see ‘New Collection’ popup
When I fill ‘Name’ and ‘Description’ input areas with “Development Psychology” and “For my new research” - (1)
And I checked 'Make Invisible to everyone other than Members'
And I press ‘Confirm’ button
Then I should be on ‘Collection’ page of “Development Psychology”
And other users should not see the collection
And other users cannot access 'Collection' page of the collection

Exception (1): Not fill the input areas for the name and description completely 
```

**4**
``` 
As a professor who leads a project about physics,
I want to access papers in my collection, “Newton”
so that I can study related articles efficiently 
```

Acceptance test 
```
Feature: Users can access papers included in their collections
Scenario: Get information about papers in a collection, “Newton”
Given I am on ‘Collection’ page of “Newton”
When I press the name of a paper, “Newton’s gravity” from the list of papers
Then I should be on ‘Paper’ page of “Newton’s gravity”
```

### Invite a member to an existing collection (shared collection) (Sprint 4)
**5**
```
As an undergraduate student,
I want to invite "Emily" to my collection "CA"
So that she can read papers that I have read.
```

Acceptance test (1)
```
Feature: A user can invite other users to his or her collection when he or she is at ‘Collection’ page of the collection
Scenario: Invite "Emily" to my collection "CA" when I am on its ‘Collection’ page
Given that I am on "CA" ‘Collection’ page
When I press ‘Invite’ button
Then I should see ‘Invite to the collection’ popup
When I press "Emily" from the ‘user list’ -(1)
And I press ‘Invite’ button
Then I should not see "Emily" on the popup (because she has been invited)

Exception (1): The user "Emily" is not found.
```

Acceptance test (2)
```
Feature: A user can invite other users to his or her collection when he or she is at the collection's ‘Manage sharing user’ page
Scenario: Invite "Emily" to my collection "CA" when I am on its ‘Collection’ page
Given that I am on "CA" ‘Collection’ page
And I am the owner of "CA" collection
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’ page
When I press ‘Manage Members’ button
Then I should see ‘Manage Members’ popup
When I press ‘Invite New Users’ button
Then I should see ‘Invite to the collection’ popup
When I press "Emily" from the ‘user list’ -(1)
And I press ‘Invite’ button
Then I should not see "Emily" on the popup (because she has been invited)

Exception (1): The user "Emily" is not found.
```

Acceptance test (3)
```
Feature: A user can invite other users to his or her collection by searching when he or she is at the collection's ‘Invite to the collection’ popup
Scenario: Invite "Emily" to my collection "CA" by searching when I am at ‘Invite to the collection’ popup
Given that I am on ‘Invite to the collection’ popup of "CA" ‘Collection’ page
When I fill ‘Input user name’ with "Emily" and press ‘Enter’ key
Then I should see "Emily" from the ‘user list’ -(1)
When I press "Emily" from the ‘user list’
And I press ‘Invite’ button
Then I should not see "Emily" on the popup (because she has been invited)

Exception (1): The user "Emily" is not found.
```

### Edit an existing collection (Sprint 4)
**6**
```
As a undergraduate student,
I want to see "Emily"'s profile who shares my collection "CA"
So that I can see what papers she has read.
```

Acceptance test
```
Feature: A user can open other user's profile page who shares his or her collection.
Scenario: Open "Emily"'s ‘Profile’ page who shares my collection "CA"
Given that I am on "CA" ‘Collection’ page
When I press ‘Members’ button
Then I should be on ‘Members List’ page
When I press "Emily" from the ‘Member list’
Then I should be on "Emily”'s ‘Profile’ page
```

**7**
```
As a undergraduate student,
I want to change the name of collection name from "Papers about computer" to "Deep Learning Collection"
So that I can make the subject of the collection clear.
```

Acceptance test
```
Feature: A user can change the name of collection that he or she owns.
Scenario: Change the name of collection from "Papers about computer" to "Deep Learning Collection"
Given I am on "Papers about computer" ‘Collection’ page
And I am the owner of "Papers about computer" collection page
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’
When I fill ‘Title’ with "Deep Learning Collection"
And I press ‘Apply’ button and 'Cancel' button
Then I should be on "Deep Learning Collection" ‘Collection’ page
```

**8**
```
As a undergraduate student,
I want to change the description of "Deep Learning Collection" collection page from "asdf" to "papers about deep learning"
So that I can make the subject of the collection clear.
```

Acceptance test
```
Feature: A user can change the name of collection that he or she owns.
Scenario: Change the description of "Deep Learning Collection" collection page from "asdf" to "papers about deep learning"
Given I am on "Deep Learning Collection" ‘Collection’ page
And I am the owner of "Deep Learning Collection" collection
Then I should see "asdf" as the description of "Deep Learning Collection" collection page
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’
When I fill ‘Description’ with "papers about deep learning"
And I press ‘Apply’ button and 'Cancel' button
Then I should be on "Deep Learning Collection" ‘Collection’ page
And I should see "papers about deep learning" as the description of "Deep Learning Collection" ‘Collection’ page
```

**9**
```
As an undergraduate student,
I want to transfer the ownership of "CA" collection to "Emily"
So that she can manage the collection pages.
```

Acceptance test
```
Feature: A user can transfer the ownership of the collection that he or she owns to the other user.
Scenario: Transfer the ownership of "CA" collection to "Emily"
Given I am on "CA" ‘Collection’ page
And I am the owner of "CA" collection
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’
When I press ‘Transfer Ownership’
Then I should see ‘Transfer Ownership’ popup
When I press "Emily" from ‘User List’ and 'Transfer To...' button
Then I should see ‘Warning’ popup
When I press ‘Confirm’ button
Then I should be on "CA" ‘Collection’ page (because you are not the owner of the collection now)
And I should see ‘Leave’ button instead of 'Manage' button
```

**10**
```
As an undergraduate student,
I want to kick out "Kent" from "CA" collection
So that he cannot edit the collection description at his will
```

Acceptance test
```
Feature: A user can kick out the other user from a collection that he or she owns.
Scenario: Kick out "Kent" from "CA" collection page
Given I am on "CA" ‘Collection’ page
And I am the owner of "CA" collection
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’ page
When I press ‘Manage Members’
Then I should see ‘Manage Members’ popup
When I press ‘Kick off...’ button
and select "Kent" from ‘User List’ and 'Confirm' button
Then I should see ‘Warning’ popup
When I press ‘Confirm’ button
Then I should see ‘Manage Members’ popup
And I should not see "Kent" from ‘user list’
```

**11**
```
As a graduate student,
I want to remove "qwer" collection 
So that I can clean up the collection that I don't need anymore.
```

Acceptance test
```
Feature: User can remove the collection that he or she owns.
Scenario: Remove "qwer" collection
Given I am on "qwer" ‘Collection’ page
And I am the owner of "qwer" collection 
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’ page
When I press ‘Delete Collection’ button
Then I should see ‘Warning’ popup
When I press ‘Confirm’ button
Then I should be on ‘My Collection’ page (because the collection doesn't exist now)
And I should not see "qwer" collection from the list of collections
```

**12**
```
As a graduate student,
I want to make 'secret project of our lab' collection private
So that others cannot see papers and replies in the collection
```

Acceptance test
```
Feature: Users can make the collection private
Scenario: Make 'secret project of our lab' private
Given I am on "secret project of our lab" ‘Collection’ page
And I am the owner of "secret project of our lab" collection 
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’ page
When I press ‘Private Collection’ button
Then I should see ‘Warning’ popup
When I press ‘Confirm’ button and 'Cancel' button
Then I should be on ‘Collection’ page of the collection
And I should see 'lock' icon meaning the collection is private
And other users should not see the collection
And other users cannot access 'Collection' page of the collection
```

**13**
```
As a graduate student,
I want to make 'excellent project of our lab' collection public
So that others can see our project and praise us
```

Acceptance test
```
Feature: Users can make the collection public
Scenario: Make 'excellent project of our lab' public
Given I am on "excellent project of our lab" ‘Collection’ page
And I am the owner of "excellent project of our lab" collection 
When I press ‘Manage’ button
Then I should be on ‘Manage Collection’ page
When I press ‘Public Collection’ button
Then I should see ‘Warning’ popup
When I press ‘Confirm’ button and 'Cancel' button
Then I should be on ‘Collection’ page of the collection
And I should not see 'lock' icon meaning the collection is private
And other users should see the collection
And other users can access 'Collection' page of the collection
```

### Leave a collection as a member (Sprint 6)
**14**
```
As a graduate student,
I want to leave "not serious" collection 
So that I don't see the unnecessary collection
```

Acceptance test
```
Feature: User can leave the collection that he or she owns.
Scenario: Leave "not serious" collection
Given I am on "not serious" ‘Collection’ page
And the collection is private
And I am the member(not owner) of "not serious" collection
When I press ‘Leave’ button
Then I should see ‘Warning’ popup
When I press ‘Confirm’ button
Then I should be on ‘My Collection’ page (because you are not a member of the private collection now)
And I should not see "qwer" collection from the list of collections
```


## Paper Detail Page / Review Detail Page / Create Review Page / Edit Review Page
### Detail page of a paper (Sprint 2)
**1**
```
As a graduate student of an university,
I want to read papers related with my projects
so that I can get some insights about the project.
```

Acceptance test
```
Feature: Users can access other web pages where they can download papers
Scenario: Access other web pages from ‘Paper Page’
Given I am on ‘Paper Page’ of the paper “A”
When I press ‘original web page’
Then I should be on the academic DB web site where I can download the paper “A”
```

**2**
```
As a professor who works at SNU
I want to express that I like papers that help me a lot
so that I can get better recommendations from Papersfeed
```

Acceptance test
```
Feature: User can ‘like’ papers helpful to them
Scenario: Like the paper, “Health”
Given I am on ‘Paper Page’ of “Health”
And “Health” gets 505 likes
When I press ‘Like’ button on the page
Then I should see ‘Unlike’ button
And the number of likes on “Health” should be 506
```

**3**
```
As an undergraduate student who studies cse
I want to cancel my like on the paper, “Hardware”
so that I can let Papersfeed know my exact taste
```

Acceptance test
```
Feature: User can cancel their ‘likes’ on papers
Scenario: ‘Unlike’ the paper, “Health”
Given I am on ‘Paper Page’ of “Health”
And “Health” gets 505 likes
When I press ‘Unlike’ button on the page
Then I should see ‘Like’ button
And the number of likes on “Health” should be 504
```

### Reviews on a paper (Sprint 3)
**4**
```
As a researcher of “lab 301”,
I want to write review on papers I have recently read
so that I can store my idea about them and let other people see it.
```

Acceptance test
```
Feature: Users can write reviews on certain papers
Scenario: Add reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
When I press ‘Add’ on ‘Reviews’
Then I should be on ‘Add Reviews’ page
And I should see ‘Paper Specification (Summary)’ about paper “A”
When I type my reviews in textarea of title and content
And I press ‘Review’
Then I should be on ‘Paper’ of the paper
And I should see the created review with my name
```

**5**
```
As an undergraduate of a university,
I want to cancel my review on papers when I am adding it
so that I don’t add the review and have more time to think about it
```

Acceptance test
```
Feature: Users can cancel the review when they are adding it
Scenario: Cancel adding reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
When I press ‘Add’ on ‘Reviews’
Then I should be on ‘Add Reviews’ page
And I should see ‘Paper Specification (Summary)’ about paper “A”
When I type my reviews
And I press ‘Cancel’
Then I should be on ‘Paper Page’ of the paper “A”
And I should not see the review I was typing
```

**6**
```
As an undergraduate of a university,
I want to edit my review
so that I can fix my typo
```

Acceptance test
```
Feature: Users can edit the review they writed
Scenario: Edit a review on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
Then I should see ‘Reviews’ about paper “A”
When I press “my comment” on ‘Reviews’
Then I should be on ‘Review Detail’ of the review
And I should see full contents of “my commnt”
When I press ‘Edit’
Then I should be on ‘Edit Reviews’ page
And I should see “my commnt” in textarea of title
When I type “my comment” in the textarea of title
And I press ‘Edit’
Then I should be on ‘Review Detail’ of the review
And I should see “my comment” as title of the review
```

**7**
```
As an undergraduate of an university,
I want to delete my review on the certain paper
so that other users can’t read it
```

Acceptance test
```
Feature: Users can delete the review they writed
Scenario: Delete a review on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
Then I should see ‘Reviews’ about paper “A”
When I press “shaming thing” on ‘Reviews’
Then I should be on ‘Review Detail’ of the review
And I should see full contents of “shaming thing”
When I press ‘Delete’
Then I should be on ‘Paper Page’ of the paper “A”
And I should not see “shaming thing’ on ‘Reviews’
```

**8**
```
As a graduate student,
I want to see reviews about a paper I have recently read
so that I can understand the paper better.
```

Acceptance test
```
Feature: Users can see reviews on certain papers
Scenario: Read reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
Then I should see ‘Reviews’ about paper “A”
When I press ‘more’ on ‘Reviews’
Then I should see other reviews on ‘Reviews’ instead of existing reviews
When I press “blahblah” on ‘Reviews’
Then I should be on ‘Review Detail’ of the review
And I should see ‘Username’ and other brief description of the writer of “blahblah”
And I should see ‘Num. of likes this review’
And I should see full contents of “blahblah”
```

**9**
```
As a graduate student of a university,
I want to add ‘like’ to certain reviews
so that I recommend the review to other users and signal the writer that I appreciated his/her review
```

Acceptance test
```
Feature: Users can ‘like’ reviews on papers
Scenario: ‘Like’ reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
Then I should see ‘Reviews’ about paper “A”
When I press “good comment” on ‘Reviews’
Then I should be on ‘Review Detail’ of the review
And I should see ‘Num. of likes this review’ is ‘93’
When I press ‘Likes’
Then I should see ‘Num. of likes this review’ is ‘94’ (if other users don’t like at the same time)
```

**10**
```
As a student majoring in Physics,
I want to ‘unlike’ the certain reviews that I liked before
so that I can let others stop thinking I like it
```

Acceptance test
```
Feature: Users can cancel their likes on some reviews
Scenario: Unlike the review, “WOW”
Given I am on ‘Review Detail’ of “WOW”
And “WOW” gets 14 likes
When I press ‘Unlike’ button
Then I should see ‘Like’ button
And the number of likes on “WOW” should be 13
```

**11**
```
As a professor,
I want to reply certain reviews on the certain paper
so that I give some rebuttal about it
```

Acceptance test
```
Feature: Users can reply to reviews on papers
Scenario: Reply reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
Then I should see ‘Reviews’ about paper “A”
When I press “bad comment” on ‘Reviews’
Then I should be on ‘Review Detail’ of the review
And I should see full contents of “bad comment”
When I type my reply in textarea of ‘Reply’
And I press ‘Reply’
And I should see the reply I added on ‘Replies’ of ‘Review Detail’
```

**12**
```
As a professor,
I want to edit my reply on the certain review
so that I can fix my typo
```

Acceptance test
```
Feature: Users can edit to reviews on papers
Scenario: Reply reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
Then I should see ‘Reviews’ about paper “A”
When I press “bad comment” on ‘Reviews’
Then I should be on ‘Review Detail’ of the review
And I should see ‘Replies’ of “bad comment”
And I should see “my rply” on ‘Replies’
When I press ‘Edit’ of “my rply”
Then ‘Edit Reply’ popup should be opened
And I should see “my rply” in textarea of the reply
When I type “my reply” in the textarea of the reply
And I press ‘Edit’
Then ‘Edit Reply’ popup should be closed
And I should see “my reply” on ‘Replies’
```

**13**
```
As a professor,
I want to delete my reply on the certain review
so that the writer of the review doesn’t feel bad
```

Acceptance test
```
Feature: Users can edit to reviews on papers
Scenario: Reply reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
Then I should see ‘Reviews’ about paper “A”
When I press “bad comment” on ‘Reviews’
Then I should be on ‘Review Detail’ of the review
And I should see ‘Replies’ of “bad comment”
And I should see “hurtful reply” on ‘Replies’
When I press ‘Delete’ of “hurtful reply”
And I should not see “hurtful reply” on ‘Reviews’
```

**14**
```
As a intern of “lab 301”,
I want to write an anonymous review on papers I have recently read
so that I can express my opinion without my name
```

Acceptance test
```
Feature: Users can write anonymous reviews on certain papers
Scenario: Add anonymous reviews on paper “A”
Given I am on ‘Paper Page’ of the paper “A”
When I press ‘Add’ on ‘Reviews’
Then I should be on ‘Add Reviews’ page
And I should see ‘Paper Specification (Summary)’ about paper “A”
When I type my reviews in textarea of title and content
And I checked 'Write it anonymously'
And I press ‘Review’
Then I should be on ‘Paper Page’ of the paper
And I should see the created review with my name (because the author of anonymous reviews can see her or his name)
And Other users should see the created review without my name
```

### Add a paper to collections (Sprint 3)
**15**
```
As a undergraduate writing graduate paper,
I want to add some papers to one of my collections
so that I store papers about the topic in organized way
```

Acceptance test
```
Feature: Users can add papers to their collections
Scenario: Add paper “paper about computers” to the collection “computers”
Given I am on ‘Paper Page’ of the paper “paper about computers”
When I press ‘Add to Collection’
Then ‘Scrap popup’ should be opened
And I should see the list of collections I have
When I press “computer” collection
Then I should see the message “Scrap to ‘computers’ completed!” instead of the list of collections
When I press ‘Return to the paper’ (surely I can press ‘Check my Collection’)
Then ‘Scrap popup’ should be closed
```

**16**
```
As a graduate student,
I want to add a paper to a new collection
so that I start to store papers with topic in which I am newly interested thanks to the paper.
```

Acceptance test
```
Feature: Users can add papers to newly added collection
Scenario: Add paper “Generative grammar” to newly added collection “Linguistics”
Given I am on ‘Paper Page’ of the paper “paper about computers”
When I press ‘Add to Collection’
Then ‘Scrap popup’ should be opened
And I should see the list of collections I have
When I press ‘New Collection’
Then I should see ‘New Collection popup’
When I fill  ‘Name’ as “Linguistics” and type ‘Description’ of the collection
And I press ‘Confirm’
Then ‘New Collection popup’ should be closed
and I should see the message “Scrap to ‘Linguistics’ completed!” instead of the list of collections
When I press ‘Check my collection’ (surely I can press ‘Return to the paper’)
Then ‘Scrap popup’ should be closed
And I should be on ‘Collection’ of the “Linguistics” collection
And I should see the paper “Generative grammar” is the only item of ‘Paper List’
```

## Iteration Plan
At sprint 2, writing ‘Design and Planning Document’, we will design tables of users and papers and start to implement features about ‘Sign Up’, ‘Sign In’, ‘Profile Page’, and the frame of ‘Main Page’ on the division of labor.

Plans after sprint 2 are written next to subtitles of features in the user story section, so see the above please for more details. The user story could also be updated when a new feature should be added. 


# User Interface Requirements
## Overall UI and Storyboard
![UI_draft_4_2](https://user-images.githubusercontent.com/54832818/70988796-cb71b000-2105-11ea-9a9b-24008562c329.png)

## UI details
### 1. Intro
![PapersFeed - Chrome 2019-12-17 오후 12_37_28](https://user-images.githubusercontent.com/54832818/70970886-f0086080-20e2-11ea-81c8-380e8bcdec22.png)

### 1-1. Signup
![PapersFeed - Chrome 2019-12-17 오후 12_37_35](https://user-images.githubusercontent.com/54832818/70970900-fa2a5f00-20e2-11ea-863c-f1dc12252424.png)

### 1-2. Signin
![PapersFeed - Chrome 2019-12-17 오후 12_37_42](https://user-images.githubusercontent.com/54832818/70970931-0d3d2f00-20e3-11ea-9b45-d5166befacf0.png)

### 2. Tutorial
![PapersFeed - Chrome 2019-12-17 오후 12_38_01](https://user-images.githubusercontent.com/54832818/70971215-cc91e580-20e3-11ea-9f8b-221a702ef0eb.png)

### 3. Init
![PapersFeed - Chrome 2019-12-17 오후 12_38_09](https://user-images.githubusercontent.com/54832818/70971240-dae00180-20e3-11ea-9476-c4a6a0c5efd6.png)

### 4. Main Page
![PapersFeed - Chrome 2019-12-17 오후 12_38_17](https://user-images.githubusercontent.com/54832818/70971344-167acb80-20e4-11ea-8514-7b549ea3470e.png)

### 4-1. Notification
![PapersFeed - Chrome 2019-12-17 오후 12_40_05](https://user-images.githubusercontent.com/54832818/70971353-1c70ac80-20e4-11ea-835f-ede06f1ff742.png)

### 4-2. My Account
![PapersFeed - Chrome 2019-12-17 오후 12_40_08](https://user-images.githubusercontent.com/54832818/70971359-21cdf700-20e4-11ea-8726-41d51b66347a.png)

### 5. Search Result
![PapersFeed - Chrome 2019-12-17 오후 12_41_11](https://user-images.githubusercontent.com/54832818/70971390-314d4000-20e4-11ea-9f8b-93dda980c7fe.png)

### 5-1. Add a paper to collections
![PapersFeed - Chrome 2019-12-17 오후 12_41_30](https://user-images.githubusercontent.com/54832818/70971518-86895180-20e4-11ea-89bb-8e4684d1e253.png)

### 5-2. Collection Updated
![PapersFeed - Chrome 2019-12-17 오후 3_46_45](https://user-images.githubusercontent.com/54832818/70971509-7ffada00-20e4-11ea-84d0-8180f1df7711.png)

### 6. Profile Detail(my)
![PapersFeed - Chrome 2019-12-17 오후 3_50_09](https://user-images.githubusercontent.com/54832818/70971723-f0a1f680-20e4-11ea-967c-440ad5c25be4.png)

### 6-1. Profile Detail(other user's)
![PapersFeed - Chrome 2019-12-17 오후 3_49_32](https://user-images.githubusercontent.com/54832818/70971734-f697d780-20e4-11ea-9079-06fb4bbe8405.png)

### 7. Follower List
![PapersFeed - Chrome 2019-12-17 오후 3_51_23](https://user-images.githubusercontent.com/54832818/70971805-1d560e00-20e5-11ea-970f-f4fdcfad0c94.png)

### 8. Following List
![PapersFeed - Chrome 2019-12-17 오후 3_51_19](https://user-images.githubusercontent.com/54832818/70971826-23e48580-20e5-11ea-9599-c6b58dc70f2b.png)

### 9. Account Setting
![PapersFeed - Chrome 2019-12-17 오후 12_40_22](https://user-images.githubusercontent.com/54832818/70971847-319a0b00-20e5-11ea-9624-f7ab3bb83a8c.png)

### 10. History
![PapersFeed - Chrome 2019-12-17 오후 12_44_09](https://user-images.githubusercontent.com/54832818/70971867-4aa2bc00-20e5-11ea-9bf0-d941981dd123.png)

### 11. My Collections
![PapersFeed - Chrome 2019-12-17 오후 12_40_40](https://user-images.githubusercontent.com/54832818/70971896-61e1a980-20e5-11ea-82c5-02f4aa0f0c50.png)

### 11-1. Create a new collection
![PapersFeed - Chrome 2019-12-17 오후 12_44_36](https://user-images.githubusercontent.com/54832818/70972008-b7b65180-20e5-11ea-8d9b-b99db6271e01.png)

### 12. Collection Detail (public/owner)
![PapersFeed - Chrome 2019-12-17 오후 12_42_12](https://user-images.githubusercontent.com/54832818/70971940-86d61c80-20e5-11ea-9d53-48913c60a5a9.png)

### 12-1. Invite users to a collection
![PapersFeed - Chrome 2019-12-17 오후 12_40_57](https://user-images.githubusercontent.com/54832818/70971989-ab31f900-20e5-11ea-8f7c-a319b5675a6c.png)

### 12-2. Invited to a private collection
![PapersFeed - Chrome 2019-12-17 오후 11_44_00](https://user-images.githubusercontent.com/54832818/71005727-88283900-2127-11ea-813b-9231762b3512.png)

### 12-3. Accept an invitation and now the contents are visible
![PapersFeed - Chrome 2019-12-17 오후 11_44_05](https://user-images.githubusercontent.com/54832818/71005752-924a3780-2127-11ea-8885-fbbb52b51bd9.png)

### 12-4. Leaving collection
![PapersFeed - Chrome 2019-12-17 오후 11_43_11](https://user-images.githubusercontent.com/54832818/71005705-7cd50d80-2127-11ea-91cd-3d82ecb32126.png)

### 13. Collection Members
![PapersFeed - Chrome 2019-12-17 오후 3_57_05](https://user-images.githubusercontent.com/54832818/70972081-e3393c00-20e5-11ea-8d04-72a2a830f9d3.png)

### 14. Manage Collection
![PapersFeed - Chrome 2019-12-17 오후 12_42_18](https://user-images.githubusercontent.com/54832818/70972094-eaf8e080-20e5-11ea-8e62-ecae29cca1d0.png)

### 14-1. Manage members of the collection
![PapersFeed - Chrome 2019-12-17 오후 12_47_18](https://user-images.githubusercontent.com/54832818/70972617-2647df00-20e7-11ea-8cb0-1a2f3887ca1c.png)

### 14-2. Manage members - kick off users: Warning
![PapersFeed - Chrome 2019-12-17 오후 4_08_57](https://user-images.githubusercontent.com/54832818/70972859-b71eba80-20e7-11ea-9127-d1ab030d2d0e.png)

### 14-3. Set the collection as private: Warning
![PapersFeed - Chrome 2019-12-17 오후 4_08_45](https://user-images.githubusercontent.com/54832818/70972842-acfcbc00-20e7-11ea-8905-0afd35a24024.png)

### 14-4. Transfer Ownership of the collection
![PapersFeed - Chrome 2019-12-17 오후 12_48_07](https://user-images.githubusercontent.com/54832818/70972662-38c21880-20e7-11ea-83db-c77c37ef6243.png)

### 14-5. Transfer Ownership: Warning
![PapersFeed - Chrome 2019-12-17 오후 4_10_44](https://user-images.githubusercontent.com/54832818/70972881-cb62b780-20e7-11ea-8122-41e0c7371a56.png)

### 14-6. Delete Collection: Warning
![PapersFeed - Chrome 2019-12-17 오후 12_48_12](https://user-images.githubusercontent.com/54832818/70972700-4d9eac00-20e7-11ea-999c-4022e90bd089.png)

### 15. Paper Detail
![PapersFeed - Chrome 2019-12-17 오후 11_40_37](https://user-images.githubusercontent.com/54832818/71005235-a2ade280-2126-11ea-89db-bc7022083a86.png)

### 16. Review Create
![PapersFeed - Chrome 2019-12-17 오후 11_39_04](https://user-images.githubusercontent.com/54832818/71005251-b0fbfe80-2126-11ea-86d7-e52bf1577078.png)

### 17. Review Detail
![PapersFeed - Chrome 2019-12-17 오후 11_39_25](https://user-images.githubusercontent.com/54832818/71005271-ba856680-2126-11ea-9df4-77d8d5f8ae9d.png)

### 18. Review Edit
![PapersFeed - Chrome 2019-12-17 오후 11_39_25](https://user-images.githubusercontent.com/54832818/71005303-ca04af80-2126-11ea-8d52-3fd5f54c41ab.png)