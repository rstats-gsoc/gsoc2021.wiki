# Background

The R language has a very large, active, and diverse global community that is the core of its
ecosystem. While many aspects of the R ecosystem are continuously expanding in popularity, the R language may have been adversely affected in language rankings because of underestimations of its use. The "[R Community Explorer](https://benubah.github.io/r-community-explorer/gsoc.html)" developed during Google Summer of Code 2019 offers a data-driven exploration of the R ecosystem that helps current and potential users accurately assess growth trends.

As more sub-communities and diverse members are added to the R community, and newer tools developed, continuous monitoring of developments within the R ecosystem will help potential contributors get involved.

Among the developments we would like to the "[R Community Explorer](https://benubah.github.io/r-community-explorer/gsoc.html)" are R packages, including the summary of those most frequently downloaded from CRAN. While the top packages are summarized on this [rdocumentation.org website](https://www.rdocumentation.org/trends), we would like to augment that summary with more elements and continue the pursuit of a central location for understanding the R ecosystem. Tracking topics of interest on Twitter among #rstats users will also facilitate engagement and understanding of usage growth patterns. Finally, tracking GitHub activity within the R ecosystem will advance this effort given its popularity as a host for open source projects.

# Related work

[R Community Explorer](https://github.com/benubah/r-community-explorer) began in 2019 as a GSoC project that focused on aggregating information about R User Groups, R-Ladies Chapters and R-GSoC projects. The dashboard's static dashboards render this information via interactive visualizations and data-widgets. However, R Community Explorer is still far from being a complete exploration of the R community. Many aspects of the R ecosystem including Twitter, GitHub, CRAN, Google Code-In, and R Events (e.g., conferences like [rstudio::global](https://global.rstudio.com/student/catalog)) remain valuable potential additions.

# Details of your coding project

1a. CRAN Exploration - Develop R scripts that extract CRAN logs and R package metadata, tidy and analyze the data, store them and produce visualizations. Track information like: total number of packages on CRAN, daily downloads, monthly downloads, yearly downloads, most depended-upon packages, top 50 downloaded packages in a time span, popular package keywords, popular package authors, most active authors (based on package update frequency), etc. Some visualizations: Frequency of Updated R Packages (monthly/yearly), Frequency of New R Packages (monthly/yearly), word-cloud of package keywords, etc. An exploratory idea: Could package authors see a network of dependencies around their packages, and possibly see which packages get affected if their package is removed from CRAN?

1b. CRAN Task Views - Write R code that reads and analyzes data from CRAN Task Views. Rank task view packages based on downloads and update frequency.

2. Twitter exploration of #rstats tweets via Twitter API based on `rtweet` R package.
  
Some coding expectations here are: extracting as many past #rstats tweets as possible, updating this archived data daily with the latest #rstats tweets, tidying this data and storing it, obtaining the frequency and average of #rstats tweets per day/week/month, trending #rstats topics per day/week/month, most popular #rstats Twitter accounts, etc. 

Possibly connect this data to a dashboard using JavaScript.

Please find some ideas here: https://gadenbuie.shinyapps.io/tweet-conf-dash/

3. GitHub Exploration of R repos via the GitHub API
   
   Some expectations here are: obtaining the total number of R packages/repos on GitHub, most starred repos, trending 
   repos per day/week/month, trending developers, etc. 
   Maintain an open log of data for all GitHub R repos for others to download and explore since it is not easy for everyone to download this data from the GitHub API easily.

   Possibly connect this data to a dashboard using JavaScript.

# Skills

R, JavaScript

# Expected impact

The importance of this project lies in the fact that several key players in the R ecosystem would function better if they had insights on what R users are most interested in over time.

Players such as the R Foundation, R Consortium, and organizations that build their portfolio around R services could be better 
informed on key areas of most interest to R users.

Almost every user or organization interested in the R language would likely be interested in understanding the popularity of the R language over time. Decision-making would be guided based on the decline or rise in popularity of aspects of the R language ecosystem. The same could be applicable to R Foundation sponsors and R Consortium members. This project hopes to build the framework for monitoring the popularity of R from several perspectives by tracking CRAN activity, global R events, R user group growth, Twitter, StackOverflow, and several others.

# Mentors

EVALUATING MENTOR: Ben Ubah (ubah.ben22@gmail.com) is the primary maintainer of R Community Explorer, an R package author, GCI mentor and has prior GSoC experience.

SECOND MENTOR: Rick Pack (rickeyhp@gmail.com) is a contributor to R Community Explorer, past mentor for this project and a data scientist at LabCorp.

# Tests

1. Create an R function that can run searches on the GitHub API and retrieve R language repos per month per year. The function should take one argument (year) and when called should return .rds files containing data for R language repos that were created in each month of that year. 

Create a second function that can read and combine the data from all .rds files acquired from the output above, saving them as (i) one CSV file and (ii) one JSON file.

An example of this system has been made available by Hadley Wickham here: https://github.com/hadley/r-on-github
You may only need to adapt the code appropriately

2. Design a way of downloading all tweets that contain the #rstats hashtag every day and stacking them day by day without losing tweets or having duplicate tweets. You may want to consider using a continuous integration tool like Travis to run a script daily that pulls the data and joins it to previously stored data.

3. Make a simple plot using any of echarts.js, d3.js and plotly.js

# Solutions of tests

Students, please write your name here, and send a link to your solution via email to avoid plagiarism.