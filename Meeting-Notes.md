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