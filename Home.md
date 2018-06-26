Welcome to the GoVote wiki!

# Design
## MVP
### Landing Page
The landing page will have four buttons.
* Can I Vote?
* Where & When Can I Vote?
* Its Election Day, What Do I Do?
* Who are the Candidates?

### Can I Vote?
This page will ask the user for:
* Name
And will return a list of selectable addresses from the Board of Elections voter registration data.
The user will select their address. This will pull back their voter registration information. Two things can then happen:
1. User is Registered to Vote
2. User is NOT registered to Vote

The web app needs to have search functionality that allows the user to enter their name (first, last) and return a list of addresses from the NC Voter Registration database. The user will then be able to select their address (or a "My address is not listed" type of option) and then get a return of data that includes their voter registration status (e.g. "ACTIVE"). If the user record shows a status other than active, the application should return an instruction set (or a link to an instruction set) on how to register.

This information should somehow be tied to the map of the county where the user is registered to vote.

# Project Resources

## People
The project lead is [Sagar](https://github.com/SagarMishra). The tech leads are [Blake](https://github.com/BlakeGuilloud) and [Schaffer](https://github.com/SchaeStewart)--they review contributions and manage the repo. The contributors are [you](https://github.com/codeforgso/GoVote/blob/dev/.github/CONTRIBUTING.md)!

## Data Sources
Voter Registration data is from the NC Board of Elections [FTP Site](https://dl.ncsbe.gov/)  
The [City Council](http://data-greensboro.opendata.arcgis.com/datasets/829c58aaaf0c4bf0b59f93bfe3cb4c13_3) 
and [County Commissioner](http://data-greensboro.opendata.arcgis.com/datasets/1b60f15bb4dc4d8f96bd4831a8fbf063_5) map data come from the [Greensboro Open Data Portal](http://data-greensboro.opendata.arcgis.com/)