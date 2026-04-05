# Episode 08: Azure Storage — Cheatsheet

## One-Page Summary

Azure Storage accounts group four core services: Blob (objects), Files (SMB/NFS shares), Queue (messages), and Table (NoSQL key-value). Blob Storage offers four access tiers (Hot, Cool, Cold, Archive) that balance storage cost against access cost. Redundancy options range from LRS (3 copies in one datacenter) to GZRS (zone-redundant in primary region + geo-redundant copy). For migration, AzCopy handles command-line transfers, Storage Explorer provides a GUI, Azure File Sync bridges on-premises file servers, Azure Migrate handles server/app migration, and Data Box handles large offline transfers.

## Key Facts

- A **storage account** name must be globally unique, 3-24 characters, lowercase letters and numbers only
- **Blob Storage** organises data into containers (like folders). Each blob gets a unique URL
- **Azure Files** supports both **SMB** (Windows/Linux/macOS) and **NFS** (Linux/macOS) protocols
- **Queue Storage** messages can be up to 64 KB each; queue can hold millions of messages
- **Hot** = frequent access, highest storage cost, lowest access cost
- **Cool** = infrequent access, minimum 30-day storage, early deletion penalty
- **Cold** = rare access, minimum 90-day storage
- **Archive** = almost never accessed, minimum 180-day storage, requires rehydration (hours to read)
- LRS protects against **drive/rack failure** (single datacenter)
- ZRS protects against **datacenter failure** (3 availability zones)
- GRS protects against **regional failure** (paired region, LRS + LRS)
- GZRS = **highest durability** (ZRS + LRS in paired region)
- **AzCopy** is CLI-based, ideal for scripting and automation
- **Data Box** supports up to 80 TB per device for offline transfer

## Storage Services Comparison

| Service | Data Type | Protocol | Use Case |
|---------|-----------|----------|----------|
| **Blob Storage** | Unstructured (files, images, video) | REST/HTTP | Media, backups, logs, static websites |
| **Azure Files** | File shares | SMB, NFS | Replace on-prem file servers, shared config |
| **Queue Storage** | Messages | REST/HTTP | Async communication between app components |
| **Table Storage** | Semi-structured (key-value) | REST/HTTP | IoT data, user profiles, metadata |

## Access Tiers Comparison

| Tier | Min Storage Duration | Storage Cost | Access Cost | Retrieval Time | Use Case |
|------|---------------------|-------------|-------------|----------------|----------|
| **Hot** | None | Highest | Lowest | Instant | Frequently accessed data |
| **Cool** | 30 days | Lower | Higher | Instant | Infrequent access, short-term backup |
| **Cold** | 90 days | Lower still | Higher | Instant | Rarely accessed, compliance data |
| **Archive** | 180 days | Lowest | Highest | Hours (rehydrate) | Long-term archival, legal holds |

## Redundancy Options

| Option | Copies | Regions | Protects Against | Durability |
|--------|--------|---------|-----------------|------------|
| **LRS** | 3 | 1 datacenter | Drive/rack failure | 11 nines |
| **ZRS** | 3 | 3 zones, 1 region | Datacenter failure | 12 nines |
| **GRS** | 6 | 2 regions (LRS + LRS) | Regional failure | 16 nines |
| **GZRS** | 6 | 2 regions (ZRS + LRS) | Zone + regional failure | 16 nines |

## Migration Tools Decision Framework

| Tool | Use When |
|------|----------|
| **AzCopy** | Scripted, repeatable data copy (blobs, files) |
| **Storage Explorer** | Ad-hoc GUI-based data management |
| **Azure File Sync** | Keeping on-prem file servers in sync with Azure Files |
| **Azure Migrate** | Assessing and migrating VMs, databases, and apps |
| **Azure Data Box** | Large-scale offline transfer (slow internet or huge data volume) |
