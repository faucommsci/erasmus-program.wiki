## Update of the Information About Partner Universities

To ensure that the information about our partner universities is up to date, please review the data provided by the [International Relations Office at the FAU](https://ib.wiso.fau.de/outgo/wege-ins-ausland/partneruniversitaeten/erasmus/) at least once a year — preferably in the weeks leading up to the annual [International Day](https://www.wiso-international-day.fau.de/).

To do so, follow these steps:
1. Open and run the file [data-creation-scraping.qmd](https://github.com/faucommsci/erasmus-program/blob/main/automatic_information_exctraction/data-creation-scraping.qmd).
1. Compare the output of the chunk output-partners with the information currently displayed on the website.
1. If the information is incorrect, please update the relevant entries in the following datasets:
   - [universities-geo_locations_de.csv](https://github.com/faucommsci/erasmus-program/blob/main/data/universities-geo_locations_de.csv)
   - [universities-geo_locations_en.csv](https://github.com/faucommsci/erasmus-program/blob/main/data/universities-geo_locations_en.csv)