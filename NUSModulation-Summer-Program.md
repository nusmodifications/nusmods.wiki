![NUSModulation Icon](http://i.imgur.com/4cxTTzM.png)

NUSModulation Summer Program
==

Summer is finally here! Are you looking for a meaningful way to spend your summer? Look no further! Be part of NUSModulation, a summer program where budding student developers can contribute to NUSMods by working on exciting NUSMods-related projects which are part of future iterations of NUSMods.

This page will be updated from time to time. Please check back often!

### How NUSModulation Works
1. Select a project from the suggested list of projects (or propose your own).
2. Complete the project over the summer.
3. Your projects will be used by NUS students starting next academic year.

### What is in it for you?
- Contribute to the largest non-official school-wide system to date.
- Opportunity to learn cutting edge web development technology under the guidance of the founding developers of NUSMods.
- Interaction with the NUSMods core team in the form of progress and code reviews
- Earn modular credits under CP3108 Independent Work (The NUSModulation project can be your Orbital project if you are part of Orbital programme).
- Increased street credibility, and an impressive boost to your portfolio! We regret to inform you that there's no stipend involved, but the opportunity to contribute to your school and leave your mark in NUSMods history far surpasses monetary benefits.
- NUSMods Swag.
- Certificate of completion.

### Cool! How do I apply?

Please email your resume/CV and preferences to NUSMods Team (nusmods@googlegroups.com), and introduce yourself, tell us why you are a good fit to work on your preferred projects, and a brief execution plan of the project. Shortlisted candidates will be contacted for an interview.

**Application Deadline: 18th May 2015 2359 hours.**

***

### List of Summer Projects

#### NUSFeed

Currently, [Bare Nusessities](https://www.facebook.com/bareNUS) is the only Facebook page [being featured](http://nusmods.com/bareNUS) on NUSMods. There are plans to aggregate the content from a few other NUS-related Facebook pages ([NUSWhispers](https://www.facebook.com/nuswhispers), [Nustyle](https://www.facebook.com/nusdiscount)) into one combined stream, named NUSFeed. This feed will pull content from the various Facebook pages and display them in chronological order. Also, users should be able to filter out content from specific source(s) which they are interested in, and bookmark posts.

The feed system should be easily configurable and extensible to add/modify the list of existing content sources. One potential way of doing this is to create a simple admin dashboard interface.

**Skills Required:**
- Basic knowledge of HTML/CSS, JavaScript and PHP.

**Difficulty:**
Medium

***

#### Flexbox Timetable

The current version of NUSMods timetable is built using tables. The downside of using tables is that they are not responsive and not viewable on devices of narrow screen width, such as mobile devices. The team has experimented with approaches such as the new CSS flexbox, and a responsive version of a timetable has been created. In this new version, the timetable layout changes to a vertical one beyond a certain screen width (view example [here](http://nusmods.com/venues/COM1-0113)). However, the downside of the current approach that uses CSS flexbox is that it does not allow modifying of the timetable cells. It should be possible to merge both approaches and create a timetable interface that is both responsive and modifiable.

This project entails a rewriting of the core timetable interface using CSS flexbox that is both responsive and adding/removing of timetable modules.

**Skills Required:**
- Good grasp of HTML/CSS and JavaScript.
- Pick up BackboneJS and MarionetteJS as modification of existing code base is unavoidable.

**Difficulty:**
Very Hard!

***

#### MODIVLE v2.0

As part of being a one-stop platform for an NUS student's module-related needs, it will be highly useful if IVLE's core functionalities can be integrated into NUSMods platform. [Michael Yong](https://github.com/ymichael) created [MODIVLE](http://modivle.ymichael.com) 3 years ago as a demonstration of how simple and elegant IVLE can be. It has been widely used by students but it is time for an upgrade.

MODIVLE 2.0 will be integrated deeply into the core of NUSMods, and on top of the basic features that the current MODIVLE provides, other helpful features such as bookmarking of announcements/forum posts, fast and simplified IVLE search, todo/deadline reminder can be added.

NUSMods currently uses BackboneJS + MarionetteJS as the front end MVC framework, but as a separate application, MODIVLE 2.0 does not have to use the same framework. AngularJS is recommended for its fast prototyping speed, but the student has the liberty to select other frameworks if they want to.

**Skills Required:**
- Good grasp of HTML/CSS and JavaScript.
- Familiarity and experience with front end MVC frameworks is a plus.
- Fast learning speed.

**Difficulty:**
Hard

***

#### NUSMods Wiki

NUSMods has a dedicated module page for each module where reviews, module information and timetables are shown. All of the current information (except reviews) is obtained from official NUS sources. Hence, the aim of NUSMods Wiki is to transform each module page into a Wikipedia page for modules and include more user-generated content that is editable by non-technical users. The end result will be that each module has a Wikipedia page where some static content is obtained from NUSMods API and other user-generated content created, maintained and updated by students/lecturers obtained from the NUSMods Wiki API.

Examples of new content that can be added to each module:
- Media: Module logo, Nice background photo relevant to module, Facebook page, Photos/Images/Videos related to the module
- Outstanding projects of the module: Users can submit links to images/videos with short description and team members
Others
- Useful links to: Lecturer’s website and other useful resources
- Teaching Staff: Past lecturers, Past tutors/TAs
- Possible module mapping with exchange universities
- Fun facts

**Skills Required:**
- Full-stack web development experience.

**Difficulty:**
Hard

***

#### Better Search

The current search bar implementation only shows a list of modules retrieved from NUSMods API. With the addition of more information into NUSMods, such as module data, venues, apps, projects, these information should also be accessible to the user via the search bar.

Front end search is possible but limited as the front end does not cache much of the data in memory. Therefore, a back end search is preferred. A search results page will have to be built, that renders search results obtained from the back end. The back end will consist of a database and can do a daily sync of data from the various API sources.

**Skills Required:**
- Basic knowledge about information retrieval: indexing, stemming, etc.
- Full-stack web development experience.

**Difficulty:**
Hard

***
#### Module Reviews Leaderboard

After every semester, student are encouraged to add reviews for the modules they have taken on NUSMods, for the benefit of future generations. Currently, the Disqus plugin is being used for the reviews section for each module. As part of incentivising people to contribute their reviews, a reviews leaderboard can be created to showcase the top reviewers and reviews. The Disqus API can be used to fetch information about the state of the reviews submitted on NUSMods, and processing can be done from there.

**Skills Required:**
- Familiarity with a server-side scripting language (JavaScript/PHP/Ruby/Python).
- Basic knowledge of HTML/CSS, JavaScript.

**Difficulty:**
Medium

***

Questions regarding NUSModulation can be directed to Yang Shun at [tay.yang.shun@gmail.com](tay.yang.shun@gmail.com). We look forward to your active participation!