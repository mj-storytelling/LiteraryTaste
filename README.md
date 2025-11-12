# LiteraryTaste

This is a dataset of text reading preferences over 2000 pairs of creative writing snippets, collected from 60 annotators, where each annotated 100 pairs of text (*revealed preferences*). We also collected *stated preferences*, where annotators answered a survey about their reading preferences. This dataset is collected as a research project where the preprint could be found (TO_BE_ADDED).

The dataset is comprised of two files.

1. preference_tasks.csv

This csv file contains pairs of texts that we used for collecting preference annotations. Texts are originating from five sources, which are detailed in the manuscript. While there are many columns (hopefully they are self-explanatory), "text1" and "text2" are texts that are compared. Also, id is the column that is used to link the task and actual annotation results (in annotated_instances.csv)

2. annotated_instances.csv

This csv file contains annotation results from annotators, both for revealed and stated preferences. Results for revealed preference would have numerical "instance_id"s, which correspond to those in preference_tasks.csv. Based on the annotator's selection, one of "preference:::Text A", "preference:::Text B", and "preference:::I am not sure" is filled. For stated preference results, the "instance_id" is in string, and multiple columns other than "preference:::Text A", "preference:::Text B", and "preference:::I am not sure" should have been filled.

For details on how we collected and analyzed the dataset, please refer to the manuscript. 

If you find the dataset useful, please cite our manuscript.

`bib to be added`

