Table of Contents
* [Installation](https://github.com/tejasavkhattar/StatisticalPlatform/wiki/Installation)
* [Google Summer Of Code ](#google-sumer-of-code)

## Google Sumer of Code
* [Overview ](#overview)
* [Work this Summer ](#work-this-summer)
* [Future Work ](#future-work)
* [Acknowledgements ](#acknowledgements)

### Overview

***
Data visualization is the visual representation of data in graphical form. This allows analyzing data from angles which are not clear in unorganized or tabulated data. R has many tools that can help in data visualization, analysis, and representation. Most statistical technologies require users to be familiar with the command line and/or some type of a higher level programming language, making statistics less accessible to those who are not familiar with these technologies. The goal of this project was to develop the final version of cross-platform web-based application that enables anyone to perform various statistical computations in an easy-to-use, interactive, and graphical manner.
### Work this Summer

***
#### Community Bonding Phase
> 24th April 2018 - 13th May 2018.

In this phase I got to know more about this project from my mentor's and about their expectations from me. They wanted me to add a User Authentication System and implement 5 new functions in R for analysis: 
1. Density Plot
2. Distribution Based Clustering
3. Density Based Clustering
4. Principal Component Analysis
5. Support Vector Machine

By the end of this phase I was able to setup my development environment 
#### Phase-I
> 14th May 2018 - 13th June 2018

At the start of this phase Mr.Achilles created a separate branch for me to push my code. I started with developing the User Authentication API using Django Rest Framework. I used django-allauth and django-rest-auth for this so that social media login could be easily integrated at a later stage if needed.(Commit [5d7b674](https://github.com/tejasavkhattar/StatisticalPlatform/commit/5d7b674f314e409cac9dddad6c0f7a777f2a76b4))
As of now you can signup with your email address and use this app. Since the code base was quite old it was using JSXTransformer library to convert JSX to Vanilla Javascript. So I configured Babel and Webpack for transpiling JSX to vanilla Javascript and integrated a demo React App with Django development server to see if everything was working.(Commit [54a2a2e](https://github.com/tejasavkhattar/StatisticalPlatform/commit/54a2a2e0fc0f662877074301b281557b888a32fc)) By the end of this phase I was also able to serve all the static file from the master branch to the main branch and install all the dependency packages using Node Package Manager.

#### Phase-II
> 14th June 2018 - 13th July 2018

The code base of this application was earlier written in React 13 so Mr.Achilles asked me to convert the whole code to React 16 and all the dependent libraries to their latest version. I started exploring React-Code-Mod to convert the code but that wasn't helpful for this project. So I started converting each component individually.(Commit [f296291](https://github.com/tejasavkhattar/StatisticalPlatform/commit/f296291ecc8356ae834f7853488e76545d66f4f8))

#### Phase-III
> 14th June 2018 - 13th July 2018

### Future Work

***

### Acknowledgements

***



