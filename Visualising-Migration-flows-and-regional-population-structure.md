# Introduction

...

## Demography

* Regional population structures
  * world cities and federal regions
  * social and economic implications

* Role of migration in shaping population structures
  * Migration means regions can 'age' at more or less than 1 year / year

* Difference between internal and international migration
  * Distance decay relationships in migration moves

## Data
* Methods for estimating population counts
* Ways of defining internal and international migration
* Uses of population count and migration flow data
  * Local authority resource planning
* Examples of such data
  * non-UK examples (who holds what data, from when, to when, what level of spatial and age disaggregation)
  * UK data

## Data visualisation
* A form of exploratory data analysis
* Part of a process alongside statistical modelling
* Aim is to turn data into insight

### History and Principles
* Tukey - exploratory data analysis
* Tufte
  * Uncluttered and minimal presentations
  * Small multiples
* Wilkinson
  * Grammar of Graphics
    * A method for clearly describing the process of mapping from data to graphical representations
* Wickham
  * ggplot2 - widely used implementation of grammar of graphics principles in R 
  * Also developer of series of packages for data science more generally 
* Importance of thinking about data visualisations as comprising a series of 'layers' 
  * Guide layer /background - the 'canvas'
  * data layer - result of consistently mapping data to geoms on the 'canvas'
  * annotation layer - additional support information added based on visualisation designers preferences rather than according to mapping rules
 
# Methods 
## The data
* UK Components of Change data 
* Who produces it?
* What does it contain?
* First few lines of the dataset
* Assumptions involved in its production (e.g. interpolation and estimation of population counts)

## Data preparation and tidying [possibly appendix]
* The format the data is produced in
* Tidied/rearranged format for effective data visualisation

# Developing a visualisation design

## Conceptualisation of the data
* High age resolution - counts by single age 
  * A histogram/barchart may appear too jagged given this, so a continuous polygon would be preferable
  * One of the axes should be age structure
  * best to use horizontal as we want to imagine population counts to be a 'function of' the age,
  * Although population pyramids swap the axes
* Need to be able to distinguish visually between internal and international migrations
  * People can't easily distinguish between shades that are very similar, but shades that are very different are easy to tell apart
  * light shades for internal migration, dark shades for international migration
* Need to distinguish visually, and in an intuitive way, between in-migration and out-migration
  * Suggests we should imagine in-migrations and out-migration as 'equal but opposite'
  * in migrations are above the zero line
  * out migrations are below the zero line
  * red and blue are generally considered 'equal but opposite' colours, suggesting these colours should be used
* Overall this defines four distinct colour/shading schemes to use to distinguish between these four variables
  * internal in-migration - light red
  * internal out-migration - light blue
  * international in-migration - dark red
  * international out-migration - dark blue


* Migration flows should be in context to overall population structure
  * But migration flows should be what draws the viewer's attention
  * population structure should appear 'as if' in the background, and migration flows 'as if' in the foreground
  * Grey or neutral colour for population structure

* Gender
  * With a population pyramids males and females are presented as if 'equal and opposite', mirrors of each other, with one gender's age structure to the left of a vertical zero line, and the other to the right
  * But we are already using the concept of 'equal but opposite' to represent the concepts of in-migration and out-migration, so we cannot map sex this way as well
  * And we are already presenting five variables - population structure, and four types of migration. Including gender would double this to ten variables, and make the image too complex
  * So we aggregate by sex
* We are also interested in the contribution of migration flows to dependency ratios
  * this suggests we should add some kind of 'annotation layer' to distinguish between working age and non-working age
  * But we should not make this annotation layer overwhelm the data itself, implying a fairly neutral colour and transparancy

* Year
  * We only have the years from 2002 onwards, a total of 12 years.
  * If we had to present many more years, there would be benefits to Lexis surface visualisations
  * But the relative sparseness of the number of years compared with the number of ages in single years means we can facet the years instead 

* Spatial aggregation/disaggregation
  * data are available by local authority
  * But population counts and migrant counts by age in single years is sparse at this level 
  * So we aggregate population counts up to regions so that all counts are sufficiently large
  * Including Scotland and Wales as if they are regions, we have a total of 11 regions
  * This is just about small enough that we can facet by region 

* Choice of faceting
  * Faceting is having a series of small figures embedded in a table, which has two axes (columns and rows)
  * One of the axes is year; the other is region
  * Time is naturally thought (in Western cultures) to 'move' from left to right, so that implies that the columns should be year
  * That means that the rows of the facets should be regions
  * We choose to organise the rows in a non-arbitrary way, from largest to smallest overall population size, in order to help users determine if overall population size is also related to relative population structure by age (i.e. implicitly we can present slightly more information using the same physical space)

## Simple illustration of final visual design used
* Small figure annotated to point out the different features

# Results

* Present the figure but strongly encourage people to print this out at A3 or larger size. 

## London and the rest
* Exposure to international migration makes it different to other regions
* There is a clear dependency /relationship between London and the South East, and South West, which we would expect given proximity. But we can also see evidence of people moving out from the former to the latter as they age - suburbanisation effect
 
## Universities 
* We can see sudden spikes inwards at age 18 and outwards around 21-22

## Ageing regions 
* 'The North' compared with 'the south'
* The transition of the baby boomers from before to after retirement age 

## Scotland and Wales as 'regions'
* Similarities to regions in 'The North'
* Differences from regions in 'The North

# Discussion 
## Summary
## Comparison with existing findings 
## Benefits of rapid comparison
* Humans as experts at pattern recognition
* importance of data vis for adding value to existing data
* importance of understanding these complex patterns for making correct regional planning decisions

## Further research
* Applicability of the code developed here to other migration and population count data
  * Examples of other datasets that could be used
  * reproducibility of code and re-usability of code to other data
* Applicability of general data visualisation and visual design principles for thinking about how best to represent extant datasets


