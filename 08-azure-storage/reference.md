# Episode 08: Azure Storage — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Azure Storage Account** | A container that groups Azure storage services (Blob, File, Queue, Table) under a single namespace. Provides a unique URL endpoint for accessing data |
| **Azure Blob Storage** | Object storage for unstructured data — files, images, videos, backups, logs. Organised into containers. Supports three access tiers |
| **Azure Files** | Fully managed file shares accessible via SMB or NFS protocols. Can be mounted on Windows, Linux, and macOS. Replaces on-premises file servers |
| **Azure Queue Storage** | A message queuing service for asynchronous communication between application components. Stores millions of messages, each up to 64 KB |
| **Azure Table Storage** | A NoSQL key-value store for semi-structured data. Stores large amounts of structured, non-relational data with a schemaless design |
| **Hot Tier** | Storage tier for data accessed frequently. Highest storage cost, lowest access cost |
| **Cool Tier** | Storage tier for data accessed infrequently (stored for at least 30 days). Lower storage cost, higher access cost than Hot |
| **Cold Tier** | Storage tier for rarely accessed data (stored for at least 90 days). Lower storage cost than Cool, higher access cost |
| **Archive Tier** | Storage tier for data rarely accessed (stored for at least 180 days). Lowest storage cost, highest access cost. Data must be rehydrated before reading (hours) |
| **LRS (Locally Redundant Storage)** | Replicates data 3 times within a single datacenter. Protects against drive/rack failure. Cheapest option |
| **ZRS (Zone-Redundant Storage)** | Replicates data across 3 availability zones in one region. Protects against datacenter failure |
| **GRS (Geo-Redundant Storage)** | Replicates data to a paired region (LRS in primary + LRS in secondary). Protects against regional failure |
| **GZRS (Geo-Zone-Redundant Storage)** | Combines ZRS in the primary region with LRS in the secondary paired region. Highest durability |
| **AzCopy** | Command-line utility for copying data to/from Azure Storage. Supports blob, file, and table transfers |
| **Azure Storage Explorer** | A desktop GUI application for managing Azure Storage data (blobs, files, queues, tables) |
| **Azure File Sync** | Synchronises Azure Files with on-premises Windows file servers, enabling cloud tiering and multi-site access |
| **Azure Migrate** | A hub for discovering, assessing, and migrating on-premises servers, databases, and applications to Azure |
| **Azure Data Box** | Physical device shipped to you for large-scale offline data transfer to Azure (up to 80 TB per device) |

## Official Microsoft Documentation

- [Describe Azure storage services](https://learn.microsoft.com/en-gb/training/modules/describe-azure-storage-services/) — MS Learn module for Episode 08
- [Azure Storage overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction) — Storage services documentation
- [Blob Storage access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) — Hot, Cool, Cold, Archive
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) — LRS, ZRS, GRS, GZRS
- [AzCopy documentation](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10) — Command-line data transfer
- [Azure File Sync overview](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-introduction) — Sync files to/from cloud
- [Azure Migrate overview](https://learn.microsoft.com/en-us/azure/migrate/migrate-services-overview) — Migration hub
- [Azure Data Box overview](https://learn.microsoft.com/en-us/azure/databox/data-box-overview) — Offline data transfer

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Blob Storage** | Core object storage for unstructured data |
| **Azure Files** | Managed SMB/NFS file shares |
| **Azure Managed Disks** | Block storage for VMs (not part of Storage Account) |
| **Azure Data Lake Storage Gen2** | Blob Storage with hierarchical namespace for big data analytics |
| **Azure CDN** | Caches blob content at edge locations for faster delivery |
| **Azure Backup** | Backs up VMs, databases, and files to Azure Storage |

## Exam Domain

**Azure Architecture and Services (35-40%)** — Describe Azure storage services
