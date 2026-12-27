
# Phase 3 — Comparison Writeup

## 1. Facts from your runs

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->29.8<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.015<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->4.9<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->7<!--/answer--> |

**Explain the timings.**

<!--answer:timing_explanation-->
The local single-process word count was fastest at 0.015 seconds because it ran in one process without network or cloud orchestration overhead. Cloud MapReduce took 29.8 seconds for the same word-count operation, including task scheduling, Cloud Run calls, storage operations and workflow coordination. Spark took 4.9 seconds for the heavier TF-IDF computation, which includes two reduceByKey operations and a join. The local and cloud word-count timings are the like-for-like comparison. Spark's lower time suggests that cloud orchestration and communication account for a substantial part of the MapReduce time.
<!--/answer-->

**What the counts tell you.**

<!--answer:counts_interpretation-->
The Spark job had 4 stages and 3 shuffle boundaries. The shuffles were caused by the two reduceByKey operations in term_freq and doc_freq, and by join. In the chaos run, 7 of the 16 logical map and reduce tasks were retried (43.75%). This is plausible with --chaos 0.3 because random failures do not guarantee exactly 30% retries.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.**

<!--answer:transformations_vs_actions-->
The pipeline uses flatMap, map, reduceByKey and join as transformations. They create new RDDs lazily without immediately executing the computation. build_tfidf_rdd constructs the RDD lineage but does not execute the full job. collect is an action: it triggers execution of the required stages and returns the resulting TF-IDF records to the driver. The Spark timeline recorded 4 stages and 12 tasks.
<!--/answer-->

**Lineage and recovery.**

<!--answer:lineage_recovery-->
If a worker holding an output partition of the first reduceByKey died, Spark would use the RDD lineage to recompute the lost partition. It could reuse completed shuffle outputs from other partitions if they were still available. Recovery would start from the first reduceByKey shuffle boundary, recomputing the necessary upstream map and shuffle work for the lost partition instead of restarting the whole application.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role:

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Google Cloud Workflows, using workflow.yaml to coordinate map and reduce tasks, wait for parallel tasks and retry failed calls.<!--/answer-->

- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->The second-generation Cloud Run function named mr-worker, which executes the map and reduce worker code.<!--/answer-->

- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Google Cloud Storage, which stores input splits, intermediate shuffle files and final output files.<!--/answer-->

- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->The partitioning logic in mapreduce.py, which assigns each key to a reducer partition.<!--/answer-->

**The barrier.**

<!--answer:barrier_location-->
The barrier is provided by the Workflows parallel for construct: the workflow waits for all parallel map iterations to finish before proceeding to the reduce phase.
<!--/answer-->

**Idempotence.**

<!--answer:idempotence-->
The worker is safe to retry because it overwrites the shuffle output for a given map task instead of appending to it. Running the same task again therefore produces the same file contents without duplicating records. If run_map appended its pairs, a retry could write the same pairs twice, causing duplicate counts and an incorrect final word count.
<!--/answer-->

**The chaos run.**

<!--answer:chaos_observations-->
With --chaos 0.3, the execution log showed 4 map retries and 3 reduce retries, for 7 retries in total. The workflow recovered from the failed attempts and finished successfully. The final cloud result contained 2,221 distinct words and matched the local reference. This demonstrates that the retry mechanism and idempotent worker outputs allowed the job to recover from simulated failures.
<!--/answer-->

