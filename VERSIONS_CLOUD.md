# Cloud Environment Version Lock

## Kaggle (main environment — batch processing)
- CPU cores: 4
- RAM total: 33.7 GB
- /kaggle/working disk: 21.0 GB
- Python: 3.13.18
- PySpark: 4.0.0 (to be installed later)
- delta-spark: 4.0.0 (to be installed later)
- Java: to be verified/installed later

## Google Colab (streaming demo only — Kafka)
- CPU cores: 2
- RAM total: 13.6 GB
- Disk /content: 115.7 GB (temporary)
- Python: 3.13.18
- Java: 21.0.13.1 (installed; Spark 4.0.x is tested on Java 17 — to be handled at install time)
- Kafka: 3.6.2 (to be installed later)
- PySpark: 3.5.x (to be installed later)

## Key constraints
- Kaggle session ends after 12 hours or 20 minutes idle.
- Kaggle /kaggle/working persists (21 GB). Everything else is temporary.
- Colab session ends after 12 hours max; idle stops it earlier.
- Colab /content is temporary. Google Drive persists.
- Kafka in Colab lives only for the session. No persistence.

## Open compatibility questions (to resolve at install time)
- Python 3.13 is newer than PySpark 4.0.0 officially supports (3.9–3.11). Test at install.
- Colab has Java 21, not Java 17. Test or install Java 17 at Spark setup.