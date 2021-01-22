# Software Requirements Specification
            for
## Movie Watching Website


### Prepared by:
           1. Tanzina Tazreen Meem - 1620199042
           2. Nishat Tabassum Prethebee - 1620127042
           3. Monira Mostakim - 1520232042

           North South University
           CSE327 section - 5
           Software Engineering


                  22 November, 2020






# Contents
1. Introduction 2
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2 Intended Audience and Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.3 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.4 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
2. Overall Description 4
2.1 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.2 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
3 Requirements 6
3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.2.1 Performance . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.2.2 Safety . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.2.3 Reliability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.2.4 Availability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.2.5 Usability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
3.2.6 Maintainability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
3.2.7 Portability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8



# Chapter 1
## Introduction
People love to watch movies in their leisure time. It is hard to find a person who doesn’t like movies. And to
watch movies in their own time, they need a website where they can watch them. Cause, the other way is TV, and
Tv’s have their own time to telecast. The person may stay busy at that time. so, To watch it one person’s own
time, people need a good website to watch movies. There are two ways to watch movies online - downloading
and streaming. Streaming is an alternative approach to file downloading. In the "downloading" process the
end-user obtains the entire file of the content before watching or listening to it. Both have their own benefits
and problems. Downloading is time-consuming. Streaming needs a high-speed internet connection, to watch
movies without buffering. A movie means a large file with a lot of data. An end-user (client) can use their
media player to begin to play the movie file before the entire file has been transmitted. The term "streaming"
was first used in the early 1990s as a better description for video on demand on IP networks. As of 2016,
streaming is generally e a user watches digital video content and/or listens to digital audio on a computer
screen and speakers over the Internet. With streaming content, the user does not have to download the entire
video or audio file before they start to watch/listen to it. There are challenges with streaming content on the
Internet. If the user does not have enough bandwidth in their Internet connection, they may experience stops
in the content known called “Buffering” and some users may not be able to stream certain content due to not
having compatible computer or software systems. Our website, “PopChill” where users can watch movies and
TV shows.
### 1.1 Purpose
This document is prepared to determine a software requirement specification for our website “PopChill”.
“PopChill” is a movie watching website on which people can watch the videos, and leave reviews/comments
on the videos, etc. The purpose of this website is:
• Users can watch as much as movies and TV series as and enjoy the entertainment world with very low/no
fee.
• Saves on bandwidth cost, often eliminating the cost, and watch movies and TV series through the
internet.
• Creating a commonplace for various language movies.
• Make a hassle-free experience where users can watch movies.
### 1.2 Intended Audience and Intended Use
Developers, testers, and project managers, stakeholders in other departments, including leadership teams, sales,
and marketing team in your organization and of course out client will have access to the SRS. they will use
Chapter 1: Introduction 3
it as a guideline doing their own work, in their own fields.
### 1.3 Product Scope
People love TV content, but they don’t love the linear TV experience, where channels present programs only
at particular times on non-portable screens with complicated remote controls. Now internet TV - which is
on-demand, personalized, and available on any screen - is replacing linear TV. Changes of this magnitude are
rare. Radio was the dominant home entertainment media for nearly 50 years until linear TV took over in the
1950’s and 1960’s. Linear video in the home was a huge advance over radio, and very large firms emerged to
meet consumer desires over the last 60 years. The new era of internet TV, which began a decade ago, is likely
to be very big and enduring also, given the flexibility and ubiquity of the internet around the world.
The name of our website is PopChill. PopChill aims to provide video to the users about their search and
subjects from various language industries and at a very low price. The users can watch as much as TV
shows, Movies, etc. They also leave reviews. By using this website people can get all the types of movies and
shows regarding life, business, hobbies, skill, etc. the most important problem occurs to students and young
people. They don’t have much money to spend on movie watching services. We can help to solve their problem
by providing the entertainment world to them at a very low/no price. Another problem is, most people of
Bangladesh don’t have credit/debit cards through which they can pay. So, we offer other electronic mediums
through which they can pay or no pay.
### 1.4 Risk Definition
As we will need a lot of server space to store the movies and TV series, so, the server may crash. Then the
users won’t be able to enjoy our streaming service. Moreover, if the number of users at a time increased
beyond the safety amount, our network may overload and crash or it may get slowed down that our users may get
annoyed for latency.

# Chapter 2
## Overall Description
The program is a new self-contained product. It has come about due to the demand for such a product being
identified in a series of studies. From these studies, we saw that the main activity people used movies found
online. These people would regularly spend periods of time searching websites to try and find the movies they
wanted to watch, either somewhere to stream the video or the files to download the video. Our system
will aim to speed up this process. and also the main problem is watching interesting programs in TV. if we
miss or we were somewhere else we need to watch TV on the Internet. moreover, there aren’t many movie
watching website in Bangladesh. On some site, people need to download first before watching, which is very
time and space consuming.
### 2.1 User Needs
The software should provide a good network. The website and the application provides a good interface
between the user and the server. It enables users to easily browse any media video which they require with
ease. They can sort the media according to their needs and enjoy the power of the internet for entertainment
purposes. Many people lack credit/debit cards to enjoy such streaming services. our website intends to remedy
that.
### 2.2 User Classes and Characteristics
There will be two levels of the user for our system.
• The first will be the general user or customers. users only interact with the website. they will be
using our website to find their Movies or TV series. It must be very easy for them to use the website.
They should get every possible trending T.V. shows other media on this website that are available in
the database to get entertained. They will only see the front end of the system.
• The second level will be the system developers. The developer interacts with the production industry
and expands the production of both television and web series. There are so many programmers/coders
working together to maintain the database and the internal functions that users can’t see. They will
be able to edit which sites the system will search, depending on whether they think the site is safe,
compatible with respective software, the speed at which the site can be searched, and how useful the site
is to users like how many results have come back from that site.

### 2.3 Operating Environment
The system will be portable. This means it will work across different operating systems including Microsoft
Windows and Mac OS and a range of Linux platforms.
• Any device like desktop, laptop, Mobile, Tablet, etc.
• Any version of Google Chrome, Firefox, MS Edge, Safari, or Opera.
• Internet connection with at least 1.5+ Mbps.
### 2.4 Constraints
Server capacity is how many users can access or can be online at once. More is the number of users more will
be the network traffic and hence the service comes in a downstate. Personal firewall and updating is a tough
task, it should be such that it should not block the network traffic, making the system slower. The firewall of the
server should not collide with the firewall of the user system.
1. Validate Login Credentials:
• Validate Username
• Validate Password
2. Validate Server Request:
• Validate server can handle requests.
• Validate user can access or online.
• Validate server downstate.
3. Availability: The software and its resources must be available to the user at each and every point of time.
4. Security: The software must be secured enough to keep user’s details confidential.
5. Maintainability: The software must be maintained properly in order to avoid inconvenience to
### 2.5 Assumptions
In order to watch movies or tv series on our website - PopChill, the user should make sure that he/she has access
to the following system requirements:
• Users have laptop/desktop/smartphone.
• If Windows, then with latest updates installed.
• If Mac, then OS X 10.3 or higher.
• Windows with latest updates installed.
• Best browser.
• Broadband connection with high speed.
• Users are willing to provide their personal information.
• Users have their own email address.
• Users know how to browse through such websites.

# Chapter 3
## Requirements
## 3.1 Functional Requirements
## User Story
**1. As a user**

**I want to** provide my personal information to the website.
So that, I can create an account.

**Confirmation**
• The user will get some options to provide information.
• Information has to be given in the boxes.
• User can edit their information at any time they want.

**2. As a user**

**I want to** sign up with or without my social platform account.
So that, I can sign up without any hassle.

**Confirmation**
• User won’t need any Facebook account for signing up.
• User can sign up using Gmail.
• User can sign up using user id given by the website.

**3. As a user**

**I want to** browse through the website.
So that, I can choose the movie or series that I want to watch.

**Confirmation**
• User can go through the movies or series by genre or category.
• User can go through the list of recent movies or series.
• User can choose any movie or series from the website to enjoy.

**4. As a user**

**I want to** have a search bar available on the website.
So that, I can easily find the movie or series that I want to watch.

**Confirmation**
• User can find the search field on the top of the website.
• Search will start when the user clicks submit after typing the name.
• Search language is English.
• User can type no more than 200 symbols.
• The website doesn’t support special symbols.

**5. As a user**

**I want to** make payment through both Bkash and bank.
So that, I can pay easily without any hassle.

**Confirmation**
• User can use any payment method which are available in Bangladesh.
• User can use international accounts for payment as well.

**6. As a user**

**I want to** see another user’s review and write review as well.
So that, I can get a clear idea about any movie or series.

**Confirmation**
• User can easily write reviews.
• User can see other user’s reviews of movie or series.
• User can recommend any movies or series of similar genre.
• User can rate any movies or series.


## 3.2 Non Functional Requirements
### 3.2.1 Performance
The system must be interactive, with fewer delays involved. So in every action-response of the system, there
are no instant delays. There is a delay of much less than 2 seconds when opening windows forms, popping
error messages and saving settings or sessions, there is no delay when opening databases, sorting questions and
evaluation, and the process is done in less than 2 seconds for opening, sorting, computing, posting > 95 percent
of files. The delay is also focused on editing the distance between the 2 devices and the configuration between
them when connecting to the server, so there is a high chance that there will be a successful connection in less
than 20 seconds for good communication.
### 3.2.2 Safety
Information transmission should be safely transmitted to the server without any changes in information. This can
lead to account hacking and the unauthorized use of accounts.
### 3.2.3 Reliability
As the system offers the right resources for discussion, it must be assured that the system is accurate in its
operations and secures sensitive information to solve problems. The system provides automated switch-over
storage for all databases on redundant computers. The overall program’s reliability depends on the reliability
of the individual components. The key pillar of the system’s stability is the database backup that is regularly
monitored and updated to reflect the most recent modifications. Therefore the overall reliability of the system
depends on the stability of the container and the operating system underlying it.
### 3.2.4 Availability
The system should be available at all times, which ensures that the user may use a web browser to access
it, limited only by the downtime of the server on which the system is operating. A replacement page will be
shown in the event of a hardware error or database corruption. Often, database backups should be recovered
from the server and saved by the administrator in the event of a hardware malfunction or database corruption.
The service would then be rebooted. This implies 24 X 7 availability.
Chapter 3: Requirements 8
### 3.2.5 Usability
As the device is quick to manage and navigates without delays in the most awaited way. The machine program
responds accordingly in that case and transmits between its states quickly.
### 3.2.6 Maintainability
For the management of the database, a private database is used and the application server takes care of the
domain. A re-initialization of the software would be performed in the event of a malfunction.
### 3.2.7 Portability
The application is based on HTML and the language of scripting. The end-user aspect is therefore entirely
scalable and any device that uses any web browser should be able to use the system’s features, including
any hardware platform that is or will be available in the future. This framework is used on every OS by an
end-user, whether it is Windows or Linux or iOS. The device runs on computers, smartphones, cell phones
, and tablets, etc.