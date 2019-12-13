### Team Wellness Identifying Mental Health Stressors In The Workplace

#### Project Get Better By Any Means Necessary

_Ryan Bogatez_  
_Samuel Christ_  
_Jove Calimlim_  
_Eugene Lim_  

_INFO-201: Technical Foundations of Informatics_  
_The Information School_  
_University of Washington_   
_Autumn 2019_  

#### 1.0 Introduction

###### 1.1 Problem Situation

Mental health has become an increasingly hot issue in the workplace. The mental health of employees is being negatively impacted by numerous factors within the workplace. Due to this, there is an increased strain on worker performance which is also negatively affecting company results. Currently, mental health is a stigmatized topic in the workplace, and as such, is an area of high confidentiality between employees and employers.

Some direct stakeholders are the employees themselves who are experiencing these mental health stressors and their employers whose business depends on the performance of these employees. Some indirect stakeholders include the families of these employees, who see the changes in the employee's mental health when they aren't working, and the communities these employees live in whose moods can potentially affect those around them when outside the workplace.

How we view mental health as a society is currently in play, as an increasing amount of people are beginning to see the importance of mental health in the United States. More and more people and organizations have taken a staunch position on promoting mental health and improving the factors within the workplace that impact it, such as how many hours we work in a week, job security, fair wages, etc.

The biggest stake in this issue is the livelihood of people not just in tech companies within the United States, but every single human being in the world. How we perform at work heavily depends on how we feel not only physically but mentally. Our jobs are what allow us to continue living the lifestyles that having a sustainable wage allows us, and having that at stake should make mental health a much bigger talking point in our society.

Currently, there are some policies being put in place by employers to help improve the wellbeing of their employees. For example, Nike has many employee benefits such as an Employee Assistance Program that provides their employees with professional counselors to talk about any personal or professional problems. Some countries like Japan have experimented with a four day work week instead of the traditional five day work week here in the United States.

Our group cares about this topic because we have heard of first-hand accounts of employees cracking under intense stress within tech companies like Amazon, and as young Informatics majors looking to go into the tech field, we want to help improve the environment we go into not just for ourselves, but for everyone.

###### 1.2 What Is The Problem?

Approximately half of millennial workers and 75% of Gen-Zers have quit their jobs due to mental health reasons according to a survey conducted by Mind Share Partners, SAP, and Qualtrics. About 46.6 million US adults are dealing with mental illnesses, including depression and anxiety disorders. The main factors contributing to this is money, work load, and a negative working environment.

###### 1.3 Why Does It Matter?

Employee turnover has a huge cost for businesses, including rehiring, severance pay, and workplace morale. For the individual employees, this can lead to further anxiety and stress in finding a new job and explaining their situation to others. For our group, this topic is important to us because we will all be graduating at some point and joining this particular workforce.

###### 1.4 How Will It Be Addressed?

We will first be looking at various data sets that look at employee stress levels in the tech industry and cross check them for any common factors or answers that could potentially contribute to worker stress. We will then look for methods to mitigate the risks of mental health in the workplace and propose some solutions to provide a healthier workplace environment.

#### 2.0 Research Questions

The research questions that are guiding us along our project are:

* What states of the United States seem to have a higher proportion of their tech workers affected by mental illnesses compared to other states?

* Within each state, what mental health illnesses/disorders are people in the tech field dealing with?

#### 3.0 Our Data Sets

[Open Sourcing Mental Illness's (OSMI) Yearly Mental Health In Tech Survey](https://osmihelp.org/research)
 1. These data sets were created by a non-profit organization called Open Sourcing Mental Illness. Their mission is "to raise awareness, educate, and provide resources to support mental wellness in the tech and open source communities [[About OSMI](https://osmihelp.org/about/about-osmi)]". This data is gathered through a yearly survey that OSMI conducts, and then compiles these survey results into data sets.
 2. These data sets were created to help OSMI with their research in finding out what factors within tech and open source communities have an effect on someone's mental health.
 3. We accessed this data through OSMI's official website, where they host their data sets on Kaggle, free and available for anyone to use.
 4. An observation within this data set is a single individual's responses to the entire survey. Each individual is presumed to be a tech worker or involved in the open source community.
 5. Each observation's variables are all answers to a question on the survey, which could be a number (their age, how many employees are in their company, etc.), a custom string of text (what mental issue are you dealing with?), a binary response (are you self-employed?), or a a nominal response (how willing would you be to share with friends and family that you have a mental illness?). The following are some categories (survey questions) that are used (27 in total in each survey):
    * age
    * gender
    * phys_health_interview
    * tech_company
    * care_options
    * family_history
 6. We are using three data sets from OSMI. Each data set is a year that the survey was conducted, which in our case are 2016, 2017, and 2018. Each data set has 27 variables, which represent the 27 survey questions. For the 2016 data set, there are over 1400 responses. For the 2017 data set, there are over 756 observations. For the 2018 data set, there are over 400 responses.
 7. In these dat sets, tech workers and open source community members are represented in this data set, as that is the target audience. This data set does not include employees of other fields, such as business, retail, food workers, etc.

#### 4.0 Info Visualizations

![Figure 1 of Eugene's Interactive Map in R](https://github.com/jovecalimlim/AE_TeamWellness/blob/master/images/Eugene_Viz_1.png)
_Figure 1._ We decided to create an interactive map that displays the state statistics of how many people are dealing with a mental illness currently. We plan to also show the three biggest mental illnesses in each state and the percentage of male to females as well. In this manner, the visual would line up with our research questions.

![Figure 2a of Sam's Various Bar Charts](https://github.com/jovecalimlim/AE_TeamWellness/blob/master/images/Sam_Viz_1.png)
_Figure 2a._ This bar chart displays the amount of people that felt comfortable talking to their supervisor about their mental health in the workplace.

![Figure 2b of Sam's Various Bar Charts](https://github.com/jovecalimlim/AE_TeamWellness/blob/master/images/Sam_Viz_2.png)
_Figure 2b._ This bar chart displays the amount of people that felt comfortable talking about their physical health during their job interview.

![Figure 2c of Sam's Various Bar Charts](https://github.com/jovecalimlim/AE_TeamWellness/blob/master/images/Sam_Viz_3.png)
_Figure 2c._ This bar chart displays the amount of people that felt comfortable talking about their mental health during their job interview.

With all variations of Figure 2, we plan on using these bar charts to get an insight into why mental health is such a stigmatized topic in the workplace, and to display some factors that contribute to mental health in the workplace (with visualizations that we will be creating further, not just with the ones we have here).

#### 5.0 Technical Description of our Shiny application

1. For our Shiny app, we are loading our .csv files into our Analysis.R files, and then using the source() command within our app.R file to load our Analysis.R files to access the data, variables, and plots that we've created.
2. The major libraries that we used for our analysis and Shiny app were
   * dplyr
   * shiny
   * leaflet
   * ggplot
   * plotly
   * knitr
   * tigris
3. For organizing our files, we stored our files on Github. We have our .csv files in a /data folder in the root of our Github repo. Any images for our reports are stored in a /image folder in the root of our Github repo. Our Shiny app is stored in a /p2_shinyapp folder in the root of our Github repo, which also contains our Analysis.R files where we wrangled the data and did our cleaning and analysis.

#### 6.0 Conclusion

1. Some strengths of our project are that we use a data set that specifically targets the user base we were hoping to focus on when we were brainstorming our project. We also are lucky to have reliable and mostly clean data sets to work with that explain what the variables within the data set mean and how to interpret them. Some weaknesses of our project is that although we are using 3 data sets, they all come from a single source, which could introduce bias from the types of users that reliably fill out the survey year to year. Also, an observation of my own about our data sets is that I've noticed the number of responses to the survey as the years go on seem to dwindle, with over 1400 responses in 2016 to just over 400 in 2018.
2. So far, the main lessons that we've learned are how to find data sets, how to clean these data sets, using various R libraries to wrangle, clean, and visualize data, and how to collaborate with others using Github and handling merge conflicts.
3. The future work that can be done on our project would be to possibly create surveys of your own to answer questions that you are specifically interested in, and not just relying on an organization like OSMI to gather the data for you. You can then use this data to support or refute any of the findings that we have found with OSMI's data.

###### References

1. America’s mental health disparities. (2018, December 10). Retrieved November 4, 2019, from Counseling Today website: https://ct.counseling.org/2018/12/americas-mental-health-disparities-2/

2. Hoffower, H. (n.d.). 50% of millennials have left a job for mental-health reasons, a new study found—And it speaks to some of the biggest problems plaguing the entire generation. Retrieved November 4, 2019, from Business Insider website: https://www.businessinsider.com/half-of-millennials-left-jobs-for-mental-health-reasons-2019-10

3. Open Sourcing Mental Illness - Changing how we talk about mental health in the tech community - Stronger Than Fear. (n.d.). Retrieved from https://osmihelp.org/

4. WHO | Mental health in the workplace. (n.d.). Retrieved November 4, 2019, from WHO website: http://www.who.int/mental_health/in_the_workplace/en/

5. WHO | Project Atlas. (n.d.). Retrieved November 4, 2019, from WHO website: http://www.who.int/mental_health/evidence/atlasmnh/en/

### Appendix 1: Data Dictionary

Since we have over 20 columns of variables, we will only include the ones that we have used so far.

| Variable Name                                  | Description                                                                                   | Data Type |
|------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------|
| what.country.do.you.live.in                    | What country do you live in?                                                                  | Nominal, Character   |
| what us.state.or.territory.do.you.live.in      | If in the US, what state/territory do you live in?                                            | Nominal, Character   |
| do.you.currently.have.a.mental.health.disorder | Do you currently have a mental health disorder?                                               | Nominal, Character   |
| gender                                         | What is your gender?                                                                          | Nominal, Character   |
| phys.health.interview                          | Do you feel comfortable talking about your physical health in a job interview?                | Nominal, Character   |
| mental.health.interview                        | Do you feel comfortable talking about your mental health in a job interview?                  | Nominal, Character   |
| supervisor                                     | Do you feel comfortable talking to your supervisor about your mental health in the workplace? | Nominal, Character   |

### Appendix 2: Reflection

Jove:
As we've worked on this project, we've become more and more proficient in using R. I feel comfortable searching for data sets and being able to clean, wrangle, and produce meaningful analysis from data to answer any kind of question that I can think of from the data sets that I work on. I've found joy in creating visualizations that help paint a better picture of what certain aspects of a data set tell us, and overall have been really enjoying the class so far. For the future, I would recommend anyone taking INFO 201 to try to get a head start on your assignments so you don't end up working late nights like I have. 

Ryan:
Specifically to the project report, I found it really interesting to explore the insights that were generated. I learnt that Maryland and Massachusetts had the highest levels of mental illness recorded in the US. I went further to research why and apparently the state of Maryland has been intentionally limiting the number of psychiatric beds in hospitals. This may be one of the factors that we identified and I personally found quite interesting. This presents opportunities to lobby government in these states to assist with the issue of mental health, especially in the workplace.

Samuel:
Until this point, I learned a lot about how to collect and analyze data. I am satisfied with the ability of how I am able to summarize a huge data set into just the data that we need to answer our primary questions using R (dplyr). I also learned how to create a bar chart for the information visualization part by using the ggplot function. I feel better in this second group assignment compared with the first one because I felt that I did a great job in doing my part on this assignment. From this project, it shapes me to become a better thinker and innovator because I have to be a critical thinker before I summarize the data set. This also shape me to become a person who is more responsible to myself and the team; submitting my part on time. I will improve myself and do better in the next assignment as a data set compiler and analyst.

Eugene:
The project so far has been very eye-opening for me. I came to realize that there is no one correct way to wrangle data and display a visualization. Additionally, it was hard to create an interactive map when the data set itself didn’t have latitude and longitude coordinates. I did a lot of independent research to create the map. I learned to be comfortable not knowing everything and open myself to online forums for help. Overall, I believe this project has helped me become confident in analyzing and working with data.

### Appendix 3: Use of Envisioning Cards

We used the envisioning cards to help guide how we wanted to perform analysis on our data sets and what questions we could potentially ask that would guide our work further. For example, we used the "Long-Term Health and Well-Being" card to see what kind of mental effects our analysis and Shiny app would have on people who we're impacted by mental illness, as we did not want to stress people out further but to raise awareness.