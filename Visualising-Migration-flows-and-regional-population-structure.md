# Structured Abstract (250 words)
BACKGROUND
Understanding the size and composition of sub-national populations is essential for effective resource allocation and planning for demographic change. We present a method for visualising the size, age structure, dependency ratios and migration history for any area over time which is both easy to understand and visually appealing, providing a tool which can be used to convey these important demographic information to a wide range of users.  

OBJECTIVE
The study presents a method for presenting a multi-faceted demographic dataset in a way which conveys maximum information yet is still easy to interpret.

METHODS
We take publicly available data for UK regions which details the size and age breakdown of the population, along with the internal and international migration flows for the period 2002-2013. We visualise these data using a tiled array of images which each contain over 400 values, using the ggplot2 package in R.  

RESULTS
A large amount of information on demographic change over time at regional level is conveyed in a clear and accessible way using the method, and we argue that it can be easily applied to datasets from other countries and at different spatial scales. Analysis of our UK regional time-series shows that elderly dependency ratios are increasing, a trend which looks set to continue. 

CONCLUSIONS
When presenting demographic information, our method can be used to convey a complex and changing pattern to a wide audience.  

CONTRIBUTION
By taking multi-dimensional demographic data and presenting these in a way which is quick and easy to understand and interpret, we are providing a tool which can be used to convey a detailed message about change over time in a clear and concise way. These data are essential for a wide range of users, from academics to planners, and the code is fully reproducible with any dataset which contains the required demographic information.


# Introduction

Understanding population flows and population structure within regions and other small areas within a country is important for many reasons. For example knowing a region's current young adult population, and the associated fertility rates associated with different ages, can help with forecasting the number and age distribution of children in future years, with important implications for resource planning in terms of deciding the size and distribution of primary and secondary schools, for example. Likewise, knowing something about the number of older adults, just a few years short of retirement age, and their propensities to either migrate into or out of a region, can help to forecast how dependency ratios are likely to change over time; together with some knowledge about the ages at which older males and females tend to become 'elderly' and frail, and so increasingly dependent on health and social care facilities, can help regions to plan effectively to meet future health and social care needs. Understanding the population structure within the working age population, and how this is changing over time, can help planners better understand how much income and wealth is being generated within that region, and so to predict that amount of funding for services that is likely to be received now and in the future through regional taxation, and so whether this is likely to be sufficient to provide current and future public service needs. Similar concerns also face private sector and third sector organisations, whose customers, users and clients tend to be drawn from particular demographic groupings, and so knowledge of regional demographic structure is valuable for them as well. 

Much quantitative research within academic institutions is concerned with producing very precise, methodologically innovative and robust findings using advanced statistical models. Concerns about model-misspecification, variable endogeneity, and the statistical significance or otherwise of particular statistical model coefficients abound, and the process of addressing any real or perceived methodological failings within quantitative analyses, pre-judging and responding to comments and criticisms made within the peer review process, can take months if not years. Within this process, sometimes the benefits of simply presenting data 'as is', in ways that make intuitive sense to an audience and allow them to make their own judgements about about what the data are showing, is forgotten. Although data presented numerically, as tables of values, can quickly overwhelm our limits to comprehend, when the same data is presented graphically the cognitive limits to understanding are greatly reduced, and our capacity to be informed rather than overwhelmed by data is much increased as a result.

Within this paper, we detail a visual design process, a set of design decisions, and the reasons for them, that we made in order to visually present large amounts of regional data on population structure and migration flows within most UK regions from 2002 to 2013, in ways that allow complex changes in the population structure within UK regions, and differences and interdependencies between UK regions, to be understood intuitively and quickly by people from a wide range of backgrounds. The end result of this is what we call a 'data tableau', a tiled array of small images which each contain over 400 values split into five variables. In total, this data tableau presents more than 60,000 values, but in a way that it is hoped engages rather than overwhelmed. The data tableau is presented as a figure within this manuscript, but is also available to download as an online high resolution image. To make best use of the tableau, we recommend downloading and printing it out at A2 size or above. However, exploring the image online by zooming into and out of sections of it is also an effective way of exploring it. 

The structure of this paper is as follows: ....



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

The data used in the examples presented here are produced by the Office for National Statistics in England and Wales and the National Records of Scotland. Population estimates are published at mid-year intervals using the cohort-component method, with the base as the decennial census. Births are added to and deaths subtracted from the rolled forward population using the Civil Registration System. Internal migration is estimated using National Health Service data, where a migrant registers a change of address with their doctor. International migration is estimated using a sample survey of people entering and leaving via port or airport, with migrants being distributed sub-nationally based on their response to questions and a range of survey datasets. While vital registration data are considered to be very complete (it being a legal requirement to register a birth or death), migration data are considered less complete, a subject of considerable attention: see Lomax et al. (2013) for discussion of internal migration and Stillwell et al. (2010) for international migration.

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

![the data tableau](https://github.com/JonMinton/uk_migrant_demography/blob/master/figures/regions/uk_inflow_outflow_context.png)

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

#References
Lomax, N., Norman, P., Rees, P. and Stillwell, J. (2013) Subnational migration in the United Kingdom: producing a consistent time series using a combination of available data and estimates. Journal of Population Research 30(3): 265-288. DOI 10.1007/s12546-013-9115-z.http://link.springer.com/article/10.1007%2Fs12546-013-9115-z

Stillwell, J., Duke-Williams, O. and Dennett, A. (2010) Interaction data: definitions, concepts and sources. In Stillwell, J., Duke-Williams, O. and Dennett, A., eds. Technologies for migration and commuting analysis: spatial interaction data applications. New York: IGI Global, pp.1-30.
