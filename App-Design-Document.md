## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
This app allows groups of people to send news articles to each other in a fast and efficient manner, as well as highlight and save select articles into specific tags for organizational purposes. 

#### Audience
This app mainly targets people who are interested in current events or who may use news articles in activities such as extemporaneous speaking or debate. It is suitable for most age groups ranging from teens to adults.

#### Experience
As a normal user, I want to be able to read articles and send interesting ones to my friends to be bookmarked and organized for later use. As a power user, I want to be able to read news articles in the morning and send them to all my 50 friends as they wake up, allowing them to know my thoughts on politics for the day. Similar apps would be a combination of communication apps and news source apps (like Guardian, CNN, etc.)

[Back to top ^](#)

---

### Technical

#### Screens
Welcome/How to Screen, Log In Screen, Personal Information Screen, Home Screen (displaying groups), Create Group Screen, Communication/Article Sending Screen, Tag Organization Screen, File Organization Screen, Personal Archives Screen

#### External services
1. Firebase (for users)
2. Connection to news sites (Guardian, BBC, etc.)
   - https://rapidapi.com/package/Guardian
   - https://rapidapi.com/user/api2ninja/package/API2.NINJA%20-%20News%20Aggregator%20and%20Weather%20Data

3. Ability to highlight
4. Maybe these?
   - https://rapidapi.com/user/twinword/package/Topic%20Tagging
   - https://rapidapi.com/user/drano/package/newsinapp.io
   - https://rapidapi.com/package/Stream
   - https://rapidapi.com/user/kynast/package/Newslookup.com%20Crawler%20Feeds

#### Views, View Controllers, and other Classes

* Views
Group Cell (display groups the user is currently in), File Cell (display articles saved)

* View Controllers
WelcomeViewController, LogInViewController, PersonalInfoViewController, HomeViewController CreateGroupViewController, CommunicationViewController, TagOrgViewController, FileOrgViewController, PersonalViewController

* Other Classes
UserService, FileService, GroupService

#### Data models
1. User: stores user's groups, username, uid
2. File: stores tags (like hashtags) and reference to article
3. Group: stores an array of articles and users

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
   - MONDAY (LAYOUT)
      - create prototype (2 hours)
      - choose and download APIs (1.5 hours)
      - create rough layout structure, label storyboards, view controllers, folders, etc. (3 hours)

   - TUESDAY (LOGIN + GROUP)
      - Firebase User setup (4 hours)
      - design and code Group model (2 hours)

   - WEDNESDAY (GROUP FEATURES)
      - create Home View Controller (which will display groups (3 hours)
      - design and code "Create New Group" and "Join New Group" for users (2 hours)

   - THURSDAY (COMMUNICATION)
      - work on Communication Screen (6 hours)

   - FRIDAY (FILE ORGANIZATION)
      - create File model (3 hour)
      - finish designing organizational structure for group file organization to be used for File Organization Screen (2 hours)

#### Week 2
_finishing a usable build_
   - MONDAY (TAG ORGANIZATION)
      - figure out how to tag articles + finish Tag Organization Screen (6 hours)

   - TUESDAY (FILE ORGANIZATION)
      - File Organization Screen (6 hours)

   - WEDNESDAY (COMMUNICATION + FILE)
      - add communication abilities in group chat if not done yet (4 hours)
      - finish up File Organization Screen (1.5 hours)

   - THURSDAY (ARTICLE FEATURES)
      - find out and implement highlight function for articles (3 hours)
      - find out and implement the ability to thumbs up and down articles (3 hours)

   - FRIDAY (MISCE)
      - finish up anything left unfinished (probably will be a lot - 6 hours)


#### Week 3
   - MONDAY (MISCE)
      - finish up anything left unfinished and any problems (probably will be a lot - 6 hours)

   - TUESDAY (USER)
      - create User model (3 hours)
      - start on the design and code for Personal Information View Controller and Screen (3 hours)

   - WEDNESDAY (PERSONAL INFO + SAVE FUNCTION)
      - finish Personal Information View Controller and Screen (3 hours)
      - create the ability to save articles (3 hours)

   - THURSDAY (PERSONAL ARCHIVES)
      - Personal Archives Screen and View Controller (6 hours)

   - FRIDAY (SEARCH)
      - implement Search Function in Home, File Org, and Personal Archives (6 hours)

#### Week 4
   - MONDAY (SUMMARY)
      - re-scope project (which features are realistic?) (3 hours)
      - start adding summary functionality to files (3 hours)

   - TUESDAY (SUMMARY + USER FEATURES)
      - finish adding summary function to files (2 hours)
      - add more features to user profile? (4 hours)

   - WEDNESDAY (AESTHETICS)
      - make everything look prettier (design-wise) (6 hours)

   - THURSDAY (APP DEVELOPER + GUIDELINES)
      - review App Store guidelines (2 hours)
      - check if app follows guidelines (1 hour)
      - create Apple developer account (3 hours)

   - FRIDAY (APP DESCRIPTION)
      - finish app Icon (3 hours)
      - finish app Description and Key Words (3 hours)

#### Week 5
   - MONDAY (WILL NOT BE HERE)

   - TUESDAY (APP DESCRIPTION)
      - take app screenshots (2 hours)
      - finalize description, key words, etc. (2 hours)
      - submit app (2 hours)

   - WEDNESDAY (SUBMIT)
      - submit app (6 hours)

   - THURSDAY (LEAVING AT NOON)
      - submit app (3 hours)

   - FRIDAY (WILL NOT BE HERE)

[Back to top ^](#)