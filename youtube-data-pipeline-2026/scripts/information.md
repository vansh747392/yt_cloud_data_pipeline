Bronze Bucket Name - yt.pipeline.test.bucket.2026
Silver Bucket Name - silver.yt.pipeline.test.bucket.2026
Gold Bucket Name - gold.yt.pipeline.test.bucket.2026

Scripts Bucket Name - scripts.yt.pipeline.test.bucket.2026

SNS ARN
arn:aws:sns:ap-southeast-2:076648863796:yt-data-pipeline-alerts


glue bronze - yt-pipeline-bronze
glue silver - yt-pipeline-silver
glue gold - yt-pipeline-gold

--bronze_database  yt-pipeline-bronze
--bronze_table  raw_statistics
--silver_bucket  silver.yt.pipeline.test.bucket.2026
--silver_database  yt-pipeline-silver
--silver_table  clean_statistics

--silver_database  yt-pipeline-silver
--gold_bucket  gold.yt.pipeline.test.bucket.2026
--gold_database  yt-pipeline-gold