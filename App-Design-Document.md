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
Welcome/How to Screen, Log In Screen, Personal Information Screen, Home Screen (displaying groups), Create Group Screen, Communication/Article Sending Screen, File Organization Screen, Personal Archives Screen

#### External services
1. Firebase (for users)
2. Connection to news sites (Guardian, BBC, etc.)
   - https://rapidapi.com/package/Guardian
   - https://rapidapi.com/user/api2ninja/package/API2.NINJA%20-%20News%20Aggregator%20and%20Weather%20Data

3. Ability to highlight
#### Views, View Controllers, and other Classes

4. Maybe these?
https://rapidapi.com/user/twinword/package/Topic%20Tagging

* Views
Group Cell (display groups the user is currently in), File Cell (display articles saved)

* View Controllers
WelcomeViewController, LogInViewController, PersonalInfoViewController, HomeViewController CreateGroupViewController, CommunicationViewController, FileOrgViewController, PersonalViewController

#### Data models
1. User: stores user's groups, username, uid
2. File: stores tags (like hashtags) and reference to article

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
MONDAY

Creating layout structure, understanding the basics behind redirecting from websites, finding an efficient way to send articles, drawing out the view controllers

#### Week 2
_finishing a usable build_
Setting up a personal information storage and group creation functionalities

#### Week 3
Using APIs to create the group chat and highlighting article abilities

#### Week 4
Creating a database to save the articles in different tags, creating a personal archives database

#### Week 5
_starting the polish_
Make everything look good

#### Week 6
_submitting to the App Store_
Check to see if the app is as planned to be

[Back to top ^](#)