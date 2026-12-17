# Aviation Accident Analysis
# Aviation Accident Analysis

## Project Overview

This project analyses historical aviation accident data to identify aircraft manufacturers and models with comparatively lower rates of fatal or serious passenger injuries and aircraft destruction.

The analysis is intended to support an airline or aircraft insurance client in evaluating aircraft safety, with separate considerations for small and large aircraft.

The dataset covers aviation accidents recorded between 1948 and 2023. The analysis focuses on professionally manufactured aircraft models that could potentially still be active, using 1983 as the starting year based on an assumed maximum aircraft model lifetime of 40 years.

## Project Objectives

- Clean and prepare aviation accident data for analysis.
- Identify aircraft manufacturers and models with lower fatal and serious injury fractions.
- Compare aircraft destruction rates across manufacturers.
- Compare safety outcomes between small and large aircraft.
- Investigate how weather conditions and number of engines relate to accident outcomes.
- Provide evidence-based recommendations supported by statistical summaries and visualisations.

## Data Cleaning and Preparation

The original dataset was inspected and cleaned using Python and Pandas.

The cleaning process included:

- Inspecting the dataset structure, columns and missing values.
- Standardising manufacturer and aircraft model names.
- Handling missing and inconsistent values.
- Converting relevant columns into appropriate data types.
- Cleaning accident dates and filtering records from 1983 onwards.
- Creating unique aircraft type identifiers by combining manufacturer and model.
- Preparing injury and aircraft damage variables for analysis.
- Creating a cleaned dataset for further analysis.

## Exploratory Data Analysis and Findings

The analysis examined two important safety measures:

1. **Fatal/Serious Injury Fraction:** The proportion of occupants involved in an accident who suffered fatal or serious injuries.
2. **Aircraft Destruction Rate:** The proportion of recorded accidents in which the aircraft was destroyed.

### 1. Small Aircraft

CUB CRAFTERS INC recorded the lowest mean fatal/serious injury fraction among the selected small-aircraft manufacturers.

CUB CRAFTERS INC and EVEKTOR-AEROTECHNIK AS also recorded zero aircraft destruction rates in their respective valid damage records.

The analysis suggests that these manufacturers are worth further consideration.

### 2. Large Aircraft

Among large-aircraft manufacturers with sufficient injury records, MCDONNELL DOUGLAS recorded the lowest mean fatal/serious injury fraction, followed by BOMBARDIER INC and EMBRAER.

For aircraft destruction, EMBRAER recorded the lowest destruction rate (14.81%), followed by BOEING (17.07%) and AIRBUS (23.53%).

The Boeing 777 and Boeing 757 also recorded comparatively low mean fatal/serious injury fractions among the qualifying large aircraft models.

### 3. Weather Conditions

Weather conditions were associated with differences in accident outcomes.

- Accidents under Instrument Meteorological Conditions (IMC) recorded a mean injury fraction of approximately 65.35% and a destruction rate of 37.78%.
- Accidents under Visual Meteorological Conditions (VMC) recorded a mean injury fraction of approximately 27.61% and a destruction rate of 7.76%.

This suggests that accidents occurring under instrument meteorological conditions had more severe recorded outcomes in this dataset.

### 4. Number of Engines

The analysis also identified differences in accident outcomes across engine configurations.

- Single-engine aircraft recorded a mean injury fraction of approximately 30.29% and a destruction rate of 8.18%.
- Twin-engine aircraft recorded a mean injury fraction of approximately 32.87% and a destruction rate of 19.30%.

These findings show differences in recorded accident outcomes but do not establish that engine count alone determines aircraft safety.

## Visualisations

The analysis includes:

- Bar charts comparing injury fractions across aircraft manufacturers.
- Violin plots showing the distribution of injury fractions by aircraft manufacturer and model.
- Comparisons of aircraft destruction rates.
- Visual comparisons of small and large aircraft.
- Charts examining the relationship between weather conditions, engine configurations and accident outcomes.

## Recommendations

Based on the recorded accident outcomes:

- **Small aircraft:** CUB CRAFTERS INC is a promising manufacturer for further consideration based on its injury and destruction results.
- **Large aircraft:** MCDONNELL DOUGLAS is promising based on injury outcomes, while EMBRAER recorded the lowest destruction rate among the qualifying large-aircraft manufacturers.
- **Aircraft models:** Boeing 777 and Boeing 757 are promising candidates for further evaluation among larger aircraft.
- **Operational safety:** Greater attention should be given to operations under instrument meteorological conditions, given the higher injury fractions and destruction rates observed.

These recommendations should be considered alongside further operational, maintenance and exposure-based safety assessments.

## Limitations

- The dataset contains recorded accidents rather than total flight operations.
- Accident rates therefore cannot be interpreted as the probability of an accident occurring per flight.
- Some records contain missing injury, damage and aircraft information.
- Aircraft size was classified using recorded occupant numbers, with 20 occupants as the threshold, rather than certified seating capacity.
- Some manufacturers and aircraft models have relatively small sample sizes.
- The findings show associations and do not establish causation.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Notebooks

1. [Aviation Accidents Cleaning](Aviation_Accidents_Cleaning.ipynb)
2. [Aviation Accidents Data Analysis](Aviation_Accidents_Data_Analysis.ipynb)

---

**Conclusion**

This project demonstrates how data cleaning, exploratory data analysis, statistical summaries and visualisations can be used to investigate aviation accident outcomes.

The findings identify manufacturers and aircraft models that performed comparatively well in the recorded accident data while highlighting the importance of weather conditions and other operational factors in aviation safety.

Further investigation using flight-hour exposure and additional operational data would be necessary before making definitive aircraft safety decisions.
