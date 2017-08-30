In an FGDC record the Taxonomy section is used to record information about the species (or other level) being studied.

## Finding the taxonomy section
Because it part of the Biological Data Profile it will not be available within the Metadata Wizard unless 'FGDC Biological Data Profile of the CDGSM' is selected in the Metadata Standard Name on the Metadata Reference Tab.

To add a Taxonomy section to a record select 'Yes' to expand the Taxonomy box on the Identification Tab (halfway down on the left).
![](https://github.com/usgs/fort-pymdwizard/blob/master/docs/taxonomy_no.png)

## Using the taxonomy section builder
Within the Metadata Wizard it is intended that users will be auto-generating a Taxonomy Section using the built in tool which pulls data from webservices hosted by the [Integrated Taxonomic Information System (ITIS)](https://www.itis.gov/)

To launch the Taxonomy builder click the button 'Add Items from ITIS' 
![](https://github.com/usgs/fort-pymdwizard/blob/master/docs/launch_taxonomy_builder.png)


A form for searching and selecting taxonomic items to include in the record will pop up:
![](https://github.com/usgs/fort-pymdwizard/blob/master/docs/taxonomy_builder.png)
1. Start by entering a scientific or common name into the 'Search Term' box. The term used can be from any level of the scientific heirarchy (order, family, species, sub-species, etc.).  
2. Make sure that 'Search Type' either 'Scientific Name' or 'Common Name' matches the term used.
3. Click 'Search ITIS' to get a list of search results which will be displayed below.
4. Select one or more items from this list.
5. Click 'Add Selection' to add the selected item to the list of taxonomic items that will be included.
6. Steps 1-5 can be run as many times as needed to complete the list of items to include.  If any item needs to be removed from this list, select the item and click the 'Remove Selection' button below.
7. If you would like to include the common names in your taxonomy section check this box.
8. Click the 'Generate Taxonomy Section' button to create a taxonomy section based on the the list in the 'Items to include:' box above.

## Limitations
**Be aware that currently the Taxonomy section in the Metadata Wizard does not contain the 'Taxonomic System' section of the standard, nor is it intended to allow for creating a record manually from scratch.**
