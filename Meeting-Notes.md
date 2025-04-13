## Meeting 02/16
#### Participants: Ashwini Jha, Zoe Brentzel, Divya Palasamudram
### Agenda: Find two datasets 

#### Key Discussion Points
* Found animal shelter datasets, these were rejected due to lack of numerical columns and difficulty with date time conversions to create “age of animal” column. 
* Found global electricity datasets, these were rejected due to too much whitespace in the datasets which makes merging too difficult.
* Found datasets regarding sleep and lifestyle data, these were rejected since these datasets talk about different people and different variables. 
* Found global emissions and global development datasets, these were approved. However, we need to make sure to add missing values in these datasets (as they are currently too clean) and filter out a portion of the dataset (as they are currently too large.)

## Meeting 02/25
#### Participants: Ashwini Jha, Zoe Brentzel, Divya Palasamudram
### Agenda: Cleaning, wrangling, and merging the datasets

#### Key Discussion Points
* Used a command provided by Dr. AM to 'dirty' (add null values to several numeric columns) each dataset.
* Cleaned the dataset by removing any rows with null values.
* Combined 'Country' or 'Country.Name' column with 'Year' column to create one column 'Country_Year'. This is in place of an ID.
* Removed extra 'Year' and 'Country' columns after merging.
* Removed extra 'Data.Health.Total Population' column, as there was already a 'Country.Population' column.
* After 'dirty'ing, cleaning, and merging, we are left with 786 total rows. We had discussed choosing either certain countries or certain years to study, but since our dataset is significantly smaller than it was originally, we no longer need to do that.

## Meeting 03/02
#### Participants: Ashwini Jha, Zoe Brentzel, Divya Palasamudram
### Agenda: PowerPoint presentation and accompanying PDF

#### Key Discussion Points
* Create a new Google Slides presentation with all required information to present for the midterm (to be converted to PowerPoint if necessary).
* Create a new Google Doc file to write all necessary information about the project so far to submit alongside the presentation.
* Discuss team roles and guidelines to make sure everyone is clear on their particular tasks.
* Consolidate all information on our process so far and discuss next steps.
* Begin preparations for exploratory analysis.

## Meeting 03/26
#### Participants: Ashwini Jha, Zoe Brentzel, Divya Palasamudram
### Agenda: Figure out Homework 6 requirements and divide work among group members

#### Key Discussion Points
* We need to decide on an overarching question regarding global development factors and how it relates to global carbon emissions.
* We are thinking of splitting it three ways: emissions vs agricultural land, emissions vs urban land, and emissions vs telephone usage.
* We will plan to work on our individual portions over the next few days, then meet up on Sunday to write the analysis sketch.
* We took brainstorming notes regarding what we would each be focusing on for this portion of the semester project.

## Meeting 03/31
#### Participants: Ashwini Jha, Zoe Brentzel, Divya Palasamudram
### Agenda: Finish up Homework 6 and write the analysis sketch and plan for next time

#### Key Discussion Points
* We originally planned to meet yesterday, but some of us had other commitments and we ended up meeting today instead.
* We met in person and worked together to make sure each of our individual pages looked good and had the correct information.
* We decided to focus on predicting emissions for a country given certain data on different factors of development over the next few weeks, weighted based on its correlation to emissions.
* We also decided to work on a way to predict emissions over time for a country over the next few weeks.

## Meeting 04/08
#### Participants: Ashwini Jha, Zoe Brentzel, Divya Palasamudram
### Agenda: Discuss Homework 7 and how we will use the final week before presentations to finish up the analysis

#### Key Discussion Points
* We originally planned to meet yesterday, but because of other commitments we could not meet until today
* There is an eight-page limit, so with our three-person group, we will allocate 2 pages per person to include all steps of Homework 7 and allow space for images and tables
* We decided an individual goal for each group member to focus on over the next week:
    * Divya will focus on determining which factors have the highest correlation with emissions
    * Ashwini will focus on determining if development over time for a given country leads to a change in emissions
    * Zoe will focus on predicting trends for emissions in a particular country in upcoming years
* We plan to meet this Saturday to discuss our individual findings and work on the group portion of the homework

## Meeting 4/13
#### Participants: Ashwini Jha, Zoe Brentzel, Divya Palasamudram
### Agenda: Discuss individual analysis, finish the group portion of the Homework 7 writeup, and begin working on the presentation

#### Key Discussion Points
* We originally planned to meet yesterday, but analysis took longer than expected
* We finished each of our individual goals as well as the business goal