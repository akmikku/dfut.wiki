#### Design and develop a simple yet powerful text (ASCII) data processing and manipulation tool that meets following requirements:
1. The system shall provide a graphical user interface (GUI) to open one or more text data files. NOTE: The first version of the tool only handles ASCII text data files (no excel, or word or any other binary files need to be handled).
1. UI is menu driven - open data file(s), close data file(s), manage data file(s), Save, Save As. Close will prompt the user for close with the options of saving, saving as, or without saving.  If the option is without saving then the system shall warn the user of losing unsaved work.
1. The system shall support change history (undo, redo) up to 25 most recent changes.
1. The system shall display each data file as a 2D data table in its own tab.
1. The system shall visualize selected data columns from an open file as x-y plot (scatter plot, line plot); Pie Chart; Bar Chart; and Box Plot.
1. The system shall support descriptive statistics operations on entire or selected sub-set of the data. The system shall also support basis mathematical operations on the selected data.
1. The system shall allow sorting of any open dataset either by rows or columns.
1. The system  shall allow searching within or across datasets. Search option must include partial word search, exact word search (case sensitive or case insensitive), wild-card/regular-expression search.
1. The system shall support splitting a data file into two or more files based on user defined criteria. Criteria could be specified in terms of exact word match, partial word match, wild-card/regular-expression, or conditional expression (e.g. if A=? and B=? OR C=? then X else Y). The split could be either row-wise sub-setting and/or column-wise sub-setting.
1. The system shall support pivoting a data table (just like excel or JMP or R).
1. The system shall support transposition of data table (row <-> column).
1. The system shall support basic mathematical set operations on any two data columns from same or different dataset. The set operations to be supported are - union, difference, and intersection. This feature should also support comparison of the datasets on the fly i.e. copy paste of the data from the system clipboard.
1. The system shall allow merging/joining of two or more datasets. The merge/join criteria shall be user defined. The system shall further provide the option to save the intermediate merged data file.
1. The system shall also provide a utility tool to rename all files in a directory with a user defined pattern.
1. The system shall also provide a utility tool to apply same (user defined simple operations like adding a new data column) to all files in a directory with a user defined pattern.
1. The system shall allow removal of duplicates from selected column/s.