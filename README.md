# Introduction
This repository demonstrates the use of Quarto for data analysis and documentation using R. I created a Quarto document that analyzes the COVID vaccine dataset to explore the relationship between vaccination status and mortality rates.

The assignment presents the statistical information using tables, Bar graphs, and an example image of covid vaccinations.


# Implementation
## Data Analysis
The COVID dataset was grouped by vaccination status to calculate the total number of observations, deaths, and mortality rates for each group. The results were then presented using formatted tables and data visualizations.

## Quarto Document
The Quarto document was configured to generate a PDF containing numbered sections, a table of contents, figures, tables, cross-references, and a code appendix.

## The YAML Header
I added key elements to the Quarto document to specify the metadata and output file specifications using the YAML Header.
like implementing the title and author of the document:
* title: "Assignment #4.1-Creating a Quarto Document"
* author: "Isaiah Cordon, Chuck Norris"

## R Packages
ggplot2 – Creates data visualizations.
dplyr – Performs data manipulation and summarization.
tidyr – Organizes and transforms data.
knitr – Generates formatted tables and incorporates R code output into the document.
kableExtra – Improves the appearance and formatting of tables.

## Tables and figures
Each code chunk has elements like labels and captions for each visualization like tables and figures. Each element can make the visualizations look organized, clean, and informative.

This code chunk gives a bar chart of vaccine status and age group applications, it uses labels, captions, alternative text, width, height, and position:
* {r}
* #| label: fig-population-by-age-vaccine
* #| fig-cap: "Study population by age group and vaccination status"
* #| fig-alt: " Bar graph showing the number of study records in each age group."
* #| fig-width: 7
* #| fig-height: 4.2
* #| fig-pos: "H"
* #Making bars to compare group sizes.
* ggplot(applications_vaccine_status_age, aes(x = age_group, y = Total, fill = vaccine_status)) +
  * geom_bar(stat = "identity", position = "dodge") +
  * labs(
       x = "Age Group", 
       y = "Frequency",
       fill = "Vaccine Status") +
  * theme_minimal()
  
## Challenges
One challenge I encountered during this assignment was trying to render the Quarto document into a PDF but failed to due to a lot of missing LaTeX packages. It was resolved by installing TinyTeX and rendering the document again.


# Conclusion

This assignment helped me learn how to make Quarto documents to present R scripts in a presentable format. Using tables and visualizations helped present the statistical information in a more understandable and organized way.

From this assignment I gained experience using Quarto to combine R code to make written explanations into a single reproducible PDF document. I also learned how to customize document formatting, create cross-references, and troubleshoot the PDF rendering issues.

These skills can be helpful for future data science projects, research papers, and professional reports that require clear, organized, and reproducible presentations of data and visualizations.

Here are the results from the bar graphs of the number of vaccinated and unvaccinated observations compared within each age group and the mortality rates within each age group compared with vaccinated and unvaccinated observations:
* <img width="608" height="356" alt="image" src="https://github.com/user-attachments/assets/35c60e65-e36c-4273-b6ea-532bcc9c07ac" />
* <img width="615" height="410" alt="image" src="https://github.com/user-attachments/assets/49e124fa-b463-48c1-8038-05e891a6d5b2" />

# Contact

**Isaiah Cordon**

For questions regarding this project, feel free to contact me through my Penn State email.

Email: ijc5256@psu.edu



