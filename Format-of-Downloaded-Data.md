# Downloaded data

Downloaded Data (PeakData, PeakGroups, Fcirc) are formatted as TSV (Tab Separated Values).  The organization of downloaded data is always the same, regardless of any column filtering that may have been applied in the Advanced Search page.  This makes downloaded data amenable to other analysis tools outside of TraceBase.

Each row in any downloaded data includes:
1. \# Download Time
1. \# Advanced Search Query used to generate the downloaded data
1. \# Blank row
1. Column Names
1. data, where one row = 1 observation

Note that PeakGroup and Fcirc data for samples from infusions with multiple labeled elements may be split into a separate row for each element.

# Other downloaded tables

Summary tables found while browsing TraceBase can be downloaded (ie Studies, Animals, Tissues, Compounds, etc).  These are downloaded in the format selected by the user (csv, txt, MS-Excel) and the columns included are dependent on what the user has selected.