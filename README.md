# TERA Project Data Visualization Project

## Contents
* Introduction
  * Project Background
  * Project Goals
  * Contents of the Box Folder
* Definitions and Architecture
  * Data Location
  * File types
  * Virtual/Data Tags
* Visualization Technologies and Tutorials
  * Tableau
  * Tableau Prep
  * Other Scripts
* Lessons Learned

## Introduction

### Project Background
For ten years from 2006-2016, the US EPA Global Climate Change Research Facility performed a grassland warming experiment in Corvallis, Oregon. The research team built enclosed terrariums that were designed to exactly mimic the humidity, light, and temperature conditions outside with the exception that the terrariums would have a controlled temperature. 

The purpose of this project is to provide visualization of that data to support researchers in communicating their findings on the effects of warming on grasslands in scientific papers and increase access for researchers to create their own visualizations. The database from this experiment contains over one hundred variables and billions of rows, as hundreds of variables were tracked to the minute for ten years. Since the start of the project, the data has been migrated from a mySQL database into a series of [Tableau Workbooks](https://oregonstate.app.box.com/folder/156322405395) for easier access by the research team and visualization.  While the Tableau interface is more user-friendly for creating visualizations, it is not a true relational database management system, so there are a variety of factors that inhibit the accessibility of the data.  The database may not be clean, Tableau isn't as optimized to process so many rows, the current workbooks contain more data than is required, and so on. Generally, opening a workbook or changing settings for visualization takes minutes to hours to process.

[Further background can be found in these slides.](https://oregonstate.box.com/s/idh91uyq9q3hre1v82fajsektbr6pz9z)

### Project Goals
The overarching goal is **to improve accessibility of the data from the database**. This can be done in three key areas:
1. Make updates to the Tableau Dashboard to improve speed and include more data tags.
   * Increase the speed of Tableau for assessing data
   * Import additional tags from the database - especially the altered soil data
   * Catalog the extent of present and missing data
      * potentially create workarounds for missing data

2. Add functionality to Tableau Graphs (error bars, double-y plots, etc.).
   * Create and add Virtual Tags
      * Why are there separate Tabs for Virtual Data? Can be consolidated?
      * Change virtual to calculated?
   * Compare multiple parameters with:
      * x/y plots (e.g. SYM and ASYM temperatures versus AMB temperatures)
   * Add error bars to Bar and Line graphs
      * Change time intervals seamlessly
   * independent axes (double y plots)
      * (e.g. CER and temperature both plotted through time)
   * Add error bars to Bar and Line graphs
      * Change time intervals seamlessly

3. Extract, analyze, and create visualizations for data that could be included in scientific papers.
   * Assess chamber climate control precision
   * Compare controls efficiency (energy used) before and after key changes in operations to increase sustainability and minimize costs.
   * Analyze some of the ecosystem responses in the experiment. This would include consideration of models to backfill missing data.
      * ecosystem carbon or water budget responses

One of the main challenges to these goals is that the size of the database makes it so holding all of the data in a single workbook for user-friendly manipulation makes that workbook very slow.  There are a few ways to work around this limitation, including splitting the workbooks into years, splitting them by terracosm (which are numbered 2-7, 9-14), aggregating data to hourly or daily (where appropriate), or accessing data from the SQL database or through hyperfiles and using other technologies to create visualizations.  Of course, that last step requires coding knowledge.

### Contents of the [Box Folder](https://oregonstate.app.box.com/s/o3qsx8yhpe68p7vxjhrtf1zsl8ms5l3z)
This is the layout of the project Box file. Critical folders are listed in **bold**.

* README: This file and other documentation that serve as a good introduction to the project.
* EcoView: This was the original C# application through which the researchers would access the SQL database. At this point, it is mostly not in use and archival.
* Error Bar Documentation: A previous member provided documentation on how to include error bars in a Tableau workbook.
* Example data Outputs: A few examples of what particular data look like.
* **Final Reports**: This holds the final reports of all previous data visualization project teams. 
* Graphs: Contains graphic representations that have already been created.
* **RS Tags Export**: This contains a list and explanation of every virtual tag.
* Seirra Wolfe 2024: Tasks performed by Seirra Wolfe in 2024.
* Soil moisture -data to import
* Soil moisture TDR data - original
* **Tableau Workbooks**: This is where the Tableau Workbooks live, containing all of the data that have been migrated. You can access the data from the twbx files with Tableau's Hyper API. One can also access the SQL database on the TERA computer with permissions from the Gregg research team (see instructions in the .
* Team Viewer files: EMPTY
* TERA Files: contains one backup Tableau workbook.
* TERA_Potential_Backup: contains a possible zipped backup of the full TERA DB

## Definitions and Architecture

### Data Location
#### SQL Database
The SQL database lives on a remote desktop located in Corvallis, OR. Access can be gained by contacting Dr. Jillian Gregg and graduate student Seirra Wolfe (as of Fall 2024).  Instructions can be found in the [Project Tutorials and Walkthroughs](https://oregonstate.box.com/s/0ftuabzejcb3m0ovtpmisj21rcsojlvf) document.

A graphic form of the database schema can be found [here](https://oregonstate.box.com/s/5qbj8zoaol45exy47oe4k40focytaghg)

#### Tableau Workbook
The data can also be accessed in a series of [Tableau Workbooks](https://oregonstate.app.box.com/folder/156322405395) that contain configurations to visualize a number of data tags (more below). The data can be directly accessed through Python with Tableau's [Hyper API](https://www.tableau.com/developer/tools/hyper-api)

### File types
* .csv (Comma-separated values): spreadsheets containing data that can be extracted from SQL or entered into Tableau
* .twb (Tableau Workbook): An XML file that contains the instructions for generating the content of your workbook.
* .twbx (Tableau Workbook w/ data): A packaged workbook that includes the data, hyperfiles, etc.
* .py (Python): can be used to access, manipulate, or move data between locations
* .sql (SQL): queries made to access or manipulate the data in the database

### Virtual/Data Tags
The phrases "virtual tags" and "data tags" are used almost interchangeably across this project, with the key difference that data tags exist hard-coded in the database and the virtual tags either correspond to a data tag or to some derived value from multiple data tags. In the database, data are organized into a series of tables with various titles that have a naming convention of \[title\]FloatTable, \[title\]Tags, and \[title\]TagTable. The FloatTables contain the actual measurement values and are very large, largest tables contain over a billion rows. Each row contains a value and a tag index, that can be identified in the "TagTable" or "Tags" tables.

## Visualization Technologies and Tutorials
Visualization workflows and walkthrough information can be found in the [Project Tutorials and Walkthroughs](https://oregonstate.box.com/s/0ftuabzejcb3m0ovtpmisj21rcsojlvf) document.

### Tableau
Tableau is a user-friendly data visualization tool that, once configured, can create graphs from data sources with limited to no coding.
### [Tableau Prep](https://www.tableau.com/products/prep)
Tableau Prep is a tool that can be used to prepare data within Tableau. It hasn't been used extensively in this project so far, but it might be leveraged to pivot or otherwise optimize data without requiring code.
### Other Scripts
Other technologies have been used to create visualizations over the course of the project. These methods require greater coding knowledge but can be more deft in creating a set of visualizations given the limitations of Tableau as it stands.

## Lessons Learned:
* Only one person can access the remote desktop with the database at a time and team members must actively disconnect between uses
* Tableau Prep Builder may be a tool to organize data in a more effective manner for analysis
