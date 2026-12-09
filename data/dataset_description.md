# Description of the dataset

## Access
The original, raw dataset was data exported from my personal Dailyo account, 2nd of November 2026. The dataset is a comma-separated file, containing journal posts from 13th of January 2024, until 1st of November 2026 (1025 rows).

The raw and cleaned datasets are not published online due to sensitive information about my physical and mental health and everyday activities. If you want the dataset, you can send me an [email](mailto:tru017@uit.no).

## Columns and variables
The raw dataset contains the following variables:
* Date, weekday and time of the recording
* Mood: a scale 1-5, where 1 is terrible and 5 is fantasic. I have used this as an overall rating of how I have felt that day.
* Energy: a scale 1-10, where 1 is "no energy" and 10 is "full energy".
* Activities: a long string with all the other recorded variables. In the Dailyo app, the variables are sorted into 8 categories; feelings, sleep, health/lifestyle, hobbies, social, weather, work/study, self-care.

    *  Feelings: happy, excited, grateful, relaxed, proud, tired, headache, apathy, boredom, confusion, nervous, angry, stressed, sad, desperate, disappointment, scared.
    * Sleep: good sleep, average sleep, poor sleep, slept a lot or just few hours. I have not recorded the number of hours slept, only my subjective opinion of the amount of sleep that night.
    * Health/lifestyle: workout, eat healthy food, drink water, walk (to the supermarked, to the bus), take a walk (only for the purpose of walking, getting some air), bike, yoga/stretching, do an activity to wind down and relax, menstruation, stomach cramps.
    * Hobbies: watch TV, read (or listen to audiobook), sing, dance, social media, make food (or bake, from scratch), journal (write by hand in a physical book), podcast, travel, knit.
    * Social: met new people, seen people, party, spent time with family/friends/collegues/boyfriend/acquaintances.
    * Weather: sunny, clear sky but no sun (polar night), cloudy, rain, snow, sleet, storm, wind, warm (temperature), icy/slippery.
    * Work: lecture, read, homework, exam, group project, meeting, write (thesis), practical (lab, programming), work (labour or internship).
    * Self-care: haircut, beauty (activities such as shave, face mask, exfoliating, etc.), manicure, pedicure.
* Notes: free-text. It varies what I write, but the topics are often;
    * more detailed description of the day,
    * elaboration of the variables I have assessed,
    * interesting observations, 
    * mindblowing knowledge I have aquired that day.

The column with notes contained a lot, so I deleted that column early in the process.
* code:
    * import pandas as pd
    * df=pd.read_csv("daylio_export_2026_11_02.csv")
    * df=df.drop(columns=["note_title","note","time"])
    * df.to_csv("daylio_data.csv", index=False)

The dataset was then cleaned, using the [Datacleaning](https://github.com/tuva-er-kul/Habits_and_moods/blob/main/scripts/Datacleaning.ipynb) script.

The cleaned dataset contain the following columns and variable classes:
* Full date as datetime.
* Year, month, day as integers.
* Weekday as object because it takes less storage than string.
* Mood and energy scale as integers.
* Sleep quality (good, average, poor) and amount (plenty, little) as strings.
* Weather as string
* Boolean variables, indicating whether the variable occured in the "activities" string:
    * Headache
    * Social media (abbreviated some)
    * walk
    * work