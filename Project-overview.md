Welcome to the wiki! Eventually I want to move this to ReadTheDocs, but for now this is better than nothing.

Here is a rough outline of the various parts of this project:

# Scraping data
This is probably the messiest part of the project.
Each website has its own interface for downloading their data, so each scraping script is different.
It can also get really hacky.

# Analyzing data
Ideally, this would be independent from the "scraping data" part of the project.
That is, the data analysis code only interacts with the scraping data part of the code by receiving its output.

# Drawing plants
This is really unrelated to the code part of the project, but it's worth planning it out here, too.