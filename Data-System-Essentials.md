## Course Introduction

### Participant Introductions

Please introduce yourself and share your:

* Degree program
* Research topic (in general)
* Your particular research project
* The types of data or data systems you will be using
* What you hope to get out of this course

### Course Structure

* Meeting once a week for ten weeks
* Casual "guided" study-group approach
* Presentations, demos, hands-on exercises, discussions and "homework"
* Materials: A textbook, eBooks, websites, and online videos

## Presentation

### Types of data systems

* Different types
* Pluses and minuses
* Examples

### Sidebar: Data-driven Websites

Most interactive websites are "database-driven":

* [Google](http://research.google.com/archive/bigtable.html)
* [Facebook](http://www.techthebest.com/2011/11/29/technology-used-in-facebook/)
* [Twitter](http://www.computerweekly.com/news/1280093980/Twitter-gets-new-back-end-search-architecture)

### Cloud Databases

Some interactive "cloud" DBs where you can analyze and visualize data online...

* A timely demo: [Windows XP End-of-Support Countdown Clock](http://www.microsoft.com/en-us/windows/enterprise/end-of-support.aspx) > [Windows XP Market Share on Desktop Graph](http://www.netmarketshare.com/report.aspx?qprid=11&qpaf=&qpcustom=Windows+XP&qpcustomb=0&qpct=5&qpsp=158&qpnp=25&qptimeframe=M)

Some web applications where you can analyse your own data and those of others with sophisticated query languages and programming support:

* [eScience](https://escience.washington.edu/) [SQLShare](http://escience.washington.edu/sqlshare) - [slide presentation](http://www.slideshare.net/billhoweuw/research-data-managementi22012)
* [Google Fusion Tables](https://www.google.com/fusiontables) - [examples](https://sites.google.com/site/fusiontablestalks/stories)
* [YQL Data Tables](http://www.datatables.org/) - [intro screencast](http://developer.yahoo.com/yos/screencasts/yql_screencast.html)

*Think twice* about storing sensitive data in the cloud. If in doubt (and you *should* be), store your sensitive data in a secured environment, managed by your own organization, according to your specific security requirements, and those required by the funding agency, your research institution, and any applicable laws. 

### Databases versus Spreadsheets

#### Databases

* Manageable
* Organized
* Standardized
* Scalable
* Accessible

#### Spreadsheets

* Convenient
* Interactive
* Visual
* Flexible
* Portable

### Sidebar: File types and formats

* Line-endings (Windows: CRLF, Mac-OSX/Unix/Linux: LF)
* Human-readable and computer-readable formats
* Text editors versus word processors

## Hands-on Group Exercise

[Use Case Diagrams (Wikipedia)](http://en.wikipedia.org/wiki/Use_Case_Diagram) - focus on the "what" and not the "how"

Working as a group, make a list of the ways that you and others ("actors") will interact ("actions") with your data system. Draw a simple use case diagram with stick figures (actors) and circles (actions). All of the circles should be enclosed in a "system boundary" box, with the stick figures outside of the box. Lines should connect the actors to their actions. Label the lines with the information communication associated with them. 

Some examples that might appear in a (rather contrived) use case diagram for a research project: 

* Researcher proposes experimental design.
* Principal investigator approves experimental design.
* Researcher creates survey.
* Subject takes survey.
* Subject provides survey results.
* Researcher analyses statistical results.
* Researcher produces manuscript.
* Principal investigator reviews manuscript.

A [sample diagram](http://en.wikipedia.org/wiki/Use_Case_Diagram) will be shown on the projection screen.

### Discussion: We will project your drawings on the screen and discuss them.

## Action Items (readings, videos and tasks)

### Tasks

#### Database behind your favorite website

Find out through Internet research what database system (product name, database type, etc.) underlies your favorite or most-visited website. Examples might be a webmail, search, social, video/movie/music/store, blog, forum, or news website. (Since there are links to information about this on Facebook below, pick another site if that was your favorite.) If the site is popular, you will likely find a blog, news article or conference presentation mentioning the technology that the site uses, including it's back-end database system. Look up the database system product name in Wikipedia. Try to determine why that product was chosen over the other alternatives. Be ready to share this information in the next class session in a one-minute verbal presentation.

#### Limits to Excel as a database

Find out the actual limits on MS Excel (max. file size, number of rows, etc.) that would make it unusable as a database if those limits were exceeded. For the Excel experts (bonus points): How do you link spreadsheets by matching columns, control the allowed values which can entered in a column, protect cells which contain formulas from being changed, restrict who can modify or view certain spreadsheets, and access the linked spreadsheets from other applications (like websites or statistics programs) over a network?

#### Use case diagram for your project

Produce a Use Case Diagram for your research study data system. You will present this (for one minute) in the next class session.

#### Document your data sources in a wiki

Use your wiki in Redmine (or GitHub) to document the list of the data sources you will be working with in your project. Note the file names and locations, file types/applications, organizations/persons/processes they came from, and what you will use them for (i.e. what you will do to/with them). Estimate how much storage space your project will consume (megabytes, gigabytes?), how you will need to access your data (from campus, from off campus, from a mobile device, using what software?) and what sorts of security protections you will need (human subject identifiers?). The wiki language supports tables, which might be a good way to format the information in the wiki. Otherwise sections headings and lists might work okay too. Later you will use this wiki to further elucidate your "data dictionary". Be ready to verbally summarize this in the next session (1 minute presentation).

#### Get example files for textbook exercises

Download [Examples from the textbook](http://practicalcomputing.org/files/pcfb_examples.zip) and extract the example files from the "pcfb_examples.zip" file to the folder "pcfb". Put that folder in whichever environment you will be working. For now, this will probably be your "Documents" folder on your own computer or in your "home directory" on Plasmid. (We will discuss how to transfer files to and from Plasmid in class.)

### Readings

* Read:  In the PCfB textbook: "Before You Begin", pp. 1-6; Chapters 1-3, pp. 9-43; and Appendix 1, pp. 451-453 (for Windows and Linux users only). Work through the examples on your own computer (or Plasmid).
* Skim: [Data Management (Wikipedia)](http://en.wikipedia.org/wiki/Data_management)
* Skim: [Data System (Wikipedia)](http://en.wikipedia.org/wiki/Data_system)
* Explore: [ODK](http://opendatakit.org/)

### Watch

* Watch: [Database programming tutorial: What are databases? Video](https://www.youtube.com/watch?v=Ls_LzOZ7x0c)
* Watch (one or two): [ODK Videos](https://www.youtube.com/user/odkteam/videos?shelf_id=1&sort=dd&view=0)
* Watch (one or two): [Google Fusion Tables Example Videos](https://www.youtube.com/results?search_query=%22fusion+tables%22+example&sm=3)

## Quotes

> It is estimated that 40% of the defects that make it into the testing phase of enterprise software have their root cause in errors in the original requirements documents.

From: [Obamacare's Website Is Crashing Because Backend Was Doomed In The Requirements Stage (Forbes)](http://www.forbes.com/sites/anthonykosner/2013/10/21/obamacares-website-is-crashing-because-backend-was-doomed-in-the-requirements-stage/)

## See also 

* [Google and Facebook Team Up to Modernize Old-School Databases](http://www.wired.com/wiredenterprise/2014/03/webscalesql/)
* [WebScaleSQL: MySQL for Facebook-sized databases](http://www.zdnet.com/webscalesql-mysql-for-facebook-sized-databases-7000027814/)
* [What database actually FACEBOOK uses?](http://www.techworm.net/2013/05/what-database-actually-facebook-uses.html)
* [What database does Facebook use?](http://www.prodromus.com/2011/01/27/what-database-does-facebook-use)
* [NYT: Healthcare.gov Project Chaos Due Partly To Unorthodox Database Choice (Slashdot)](http://developers.slashdot.org/story/13/11/24/1437203/nyt-healthcaregov-project-chaos-due-partly-to-unorthodox-database-choice)
* [DailyViz Fusion Tables Examples](http://thedailyviz.com/tag/google-fusion-tables/)
* [Google Fusion Table map visualization tutorial Video](https://www.youtube.com/watch?v=ok7gz4nAnFE)
* [Google Fusion Tables Tutorial With Circle of Blue Video](https://www.youtube.com/watch?v=p0xnk9zFQpY)
* [Topics in Data Management](http://en.wikipedia.org/wiki/Data_management#Topics_in_Data_Management)
* [*That* information, *These* data?](http://en.wikipedia.org/wiki/Data#Usage_in_English)
* [Is "Data" Singular or Plural?](http://www.quickanddirtytips.com/education/grammar/is-data-singular-or-plural?page=all)