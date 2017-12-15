Welcome to the BME5320-project wiki!

This is a pipeline to "annotate" a proteome (or any .faa file list of proteins and their sequences). It does so by running BLASTP on each sequence, filtering the results to find the single best match based solely on BLASTP sequence comparisons and metrics, then annotate by retrieving the functional name of the best-matched target from the query-target match. This is all completed efficiently by using parallelization provided by the an HPC SGE cluster system. The result is a file containing all filter passing queries' accession ids, their best matched target accession ids, and the functional name of the target in a tab delimited format. Additionally, any completely filtered out queries are written to a separate file for review and post-processing. For detailed information, please see the rest of this wiki!

Please begin by proceeding through the steps below to understand how the pipeline works, understand some of the setting choices, and how to run it yourself (see start_pipeline.sh).

Thanks for your interest and I hope you enjoy!
