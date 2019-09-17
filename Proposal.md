2019/09/17, version 1.0

### Document Revision History
> Rev. 1.0 2019-09-17 - initial version



# PapersFeed

## Introduction
There are many people who need to read papers. For example, undergraduates read papers to finish their essays and professors and graduates do so for their researches. However, due to lack of an appropriate service for articles, there is no obvious way to manage their studies and share their thoughts about papers they read with others. Another problem is that people have difficulty getting information about papers in other fields (or even slightly different from theirs) and what people in different areas read. This is a shame in that great innovations might come from multidisciplinary approaches and insights.

Therefore, we decided to design a web service which could solve these problems. As a kind of social media, PapersFeed would help people to organize their own collections of papers, share them with others and see their feeds consisting of friends’ comments, collections, and article-recommendations. And it might play an important role, leading users into productive and interesting research experiences. So, PapersFeed could help anyone who needs to read articles, such as researchers and (under)graduates. For more information, please see the following.


## Features
PapersFeed would provide opportunities for improving users’ studies or researches. This could be achieved through the essential and optional features as follows.

- **Explore**: PapersFeed stores and exploits metadata of existing papers and paper-related activities of our users so that users could retrieve and react to them easily.
  - Keyword: One of the most important metadata is keywords of papers. We can get some keywords from given metadata, but also can try extracting keywords from abstracts of articles by NLP.
  - Reference: In many cases, people track references of papers they have read before. It will be helpful to directly offer links or metadata of referenced papers.

- **Collect**: Users create accounts, rate articles, add comments about them and make their own collections.
  - Collections: A collection is a group of articles a user composes based on a specific topic or personal interest. Users can leave comments or interpretation on not only each paper but also their collection.
  - Paper history: Records of what a user has read and studied
  - Paper management support: The system for collecting and managing papers in well-organized way by topics, ratings, and reference

- **Socialize**: PapersFeed affords users chances to make ‘study-mates’ interested in similar fields or peek researches unfamiliar with them but interesting. Users could follow other users and access their collections, comments, and so on. Surely only activities which users allow to open are shared.
  - Subscription feed: Users can see recent activities of the users they’re following.
  - Other users’ perspectives: If a user makes a comment on a specific article, other users could read the                comment and interact with him/her by searching for the article.
  - Study group: If some people study or do researches together, they can create a ‘study group’ and share their comments in the ‘study group’ page.

- **Recommend**: PapersFeed recommends papers to read and other users to follow.
  - Similarity-based: By including papers in one’s collections or evaluating how interesting to oneself each paper is, each user’s interests are accumulated. Based on them and using ML, we can recommend other users who have similar interests or papers which might be interesting to each user.
  - Keyword-based: We can recommend other papers which users might be interested in, based on keywords of papers.


## Expected Effects
It is important for a web service to achieve something valuable through its features. This service, also, could improve our lives in many ways.

1. **Bridge**: To bring reviewing papers closer to people by applying the properties of social media, and to provide an easier way of accessing papers in various fields through subscription/recommendation feeds
2. **Organize**: To help users to manage and share their experiences related with reading papers in order to usefully assist their researches or collaborations
3. **Personalize**: To recommend papers to users based on their needs and tastes so they could choose what to read efficiently
4. **Encourage**: To give people a sense of accomplishment by building up their collections and comments and interacting with other people


## Demo & Test
PapersFeed would be used by some members of our university we would request. When they create their accounts, they would be asked to rate some articles so that the lists of recommended papers could be suggested immediately. Then the students would use the service for a week or so. The main features would be checked in detail by various types of users. We can show our demo in the classroom by creating new accounts, looking around our web and also logging in as the account used by one of testers.