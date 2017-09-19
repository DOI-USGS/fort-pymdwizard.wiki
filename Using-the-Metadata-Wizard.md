## Sections
The Metadata Wizard is set up as set of forms/tabs you'll enter information into about your data set.  These sections are broken down categorically into sections that roughly correspond to the sections in an FGDC metadata record. 

* **Identification** : _What the data is, who created it, associated publications, when it was created, etc._
* **Data Quality** : _How was the data created (methodology), what sources were used, what quality control was used._
* **Spatial** : _Where is the data geographically, what spatial projection or reference is it in, how is it organized spatially._
* **Entity and Attribute** : _How is the data organized, what is in each of the columns, what units are they in, etc._
* **Distribution** : _How would someone obtain the data._
* **Metadata Reference** : _Who made the metadata record, when, what standard was used._

## Filling out a record
Cycle through each of the sections above by clicking on the blue labels across the top of the application.  On each one, enter appropriate content into the text boxes.  There are often hints above each that help to identify the appropriate content.  Items marked with an * are required and must be filled out.

Some items are hidden until you check the 'Yes' radio button next to the question asking if they are needed for that record.  For example, if your data is part of a series you will want to record the series name and number in the Citation on the Identification tab.  These will not be visible until you check Yes to the question 'Is this dataset part of a series?'.

![](https://github.com/usgs/fort-pymdwizard/blob/master/docs/SeriesYes.png)
<br><br>
<br><br>
Items that can be repeated multiple times such as authors, keywords, online linkages, etc., have buttons for adding additional sections or removing the last one.

![](https://github.com/usgs/fort-pymdwizard/blob/master/docs/AddOriginator.png)
<br><br>
<br><br>
Some elements contain convenience tools for populating their content which are launched by clicking the button in that section.  For example contact information for USGS users can populated by clicking the 'Import USGS Contact' button in a contact section, and entering their Active Directory username.

![](https://github.com/usgs/fort-pymdwizard/blob/master/docs/ImportContact.png)
<br><br>
<br><br>
Other tools include adding keywords from controlled vocabularies, populating a citation section from a active DOI, generating a taxonomy section from the Integrated Taxonomy Information Service (ITIS)