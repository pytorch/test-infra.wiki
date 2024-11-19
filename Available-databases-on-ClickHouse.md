## The default database
The `default` database that includes all GitHub events, for example `workflow_run`. These tables includes the same information as the webhook payload https://docs.github.com/en/webhooks/webhook-events-and-payloads.  The list includes:
  * [issues](https://docs.github.com/en/webhooks/webhook-events-and-payloads#issues)
  * [issue_comment](https://docs.github.com/en/webhooks/webhook-events-and-payloads#issue_comment)
  * [pull_request](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request)
  * [pull_request_review](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request_review)
  * [pull_request_review_comment](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request_review_comment)
  * [push](https://docs.github.com/en/webhooks/webhook-events-and-payloads#push)
  * [workflow_job](https://docs.github.com/en/webhooks/webhook-events-and-payloads#workflow_job)
  * [workflow_run](https://docs.github.com/en/webhooks/webhook-events-and-payloads#workflow_run)

It also includes several non-GitHub tables migrated there from Rockset.
  * `failed_test_runs` includes the information about failed tests. It's populated by [upload_test_stats.py](https://github.com/pytorch/pytorch/blob/main/tools/stats/upload_test_stats.py) script.
  * `job_annotation` is used in HUD to manually annotate a failure into several categories like INFRA_FLAKE, or BROKEN_TRUNK.
  * `merge_bases` contain the merge base of each pull requests. The information is populated by [TD](https://github.com/pytorch/test-infra/blob/main/tools/torchci/td/get_merge_base_info.py)
  * `merges` contains the information about merges from mergebot. This is used to compute the important % force merges KPI.
  * `queue_times_historical` stores the historical queue time by different runner types as populated by [updateQueueTimes.mjs](https://github.com/pytorch/test-infra/blob/main/torchci/scripts/updateQueueTimes.mjs) script.
  * `rerun_disabled_tests` is used by rerun disabled tests bot to confirm if a disabled test is still failing in trunk.
  * `servicelab_torch_dynamo_perf_stats` stores the internal service lab benchmark results. This should be on the benchmark database instead. Having it here is a mistake.
  * `test_run_s3` keeps the test time for individual tests on, well, S3. This information is used later to build CI features that depends on test times, for example marking slow tests.
  * `test_run_summary` aggregates the information in `test_run_s3` by test class and provide aggregated test time per class when computing CI test shards.

## The benchmark database
The benchmark database for all benchmark and metric data.
