# Episode 8: Azure Storage - Flashcards

### Q: What is an Azure Storage account?
**A:** A storage account provides a unique namespace in Azure for your data, accessible from anywhere over HTTP or HTTPS. It serves as the container for all Azure Storage services (Blob, File, Queue, Table) and determines redundancy, performance tier, and access tier options.

### Q: What is Azure Blob Storage?
**A:** Blob Storage is optimised for storing massive amounts of unstructured data such as text, images, videos, and binary data. It supports three resource types: storage accounts, containers (similar to folders), and blobs (the actual data objects).

### Q: What are the three Azure Blob Storage access tiers?
**A:** Hot tier is optimised for data accessed frequently (highest storage cost, lowest access cost). Cool tier is for data accessed infrequently and stored for at least 30 days. Archive tier is for rarely accessed data stored for at least 180 days, with the lowest storage cost but highest access cost and retrieval latency.

### Q: What is Azure Files?
**A:** Azure Files provides fully managed file shares in the cloud accessible via SMB (Server Message Block) or NFS protocols. File shares can be mounted by cloud or on-premises deployments and are accessible from Windows, Linux, and macOS.

### Q: What is Azure Queue Storage?
**A:** Queue Storage is a service for storing large numbers of messages that can be accessed from anywhere via HTTP/HTTPS. Each message can be up to 64 KB, and a queue can contain millions of messages. It is commonly used to decouple components and create asynchronous processing pipelines.

### Q: What is Azure Table Storage?
**A:** Table Storage is a NoSQL key-value store for large amounts of structured, non-relational data. It provides fast, cost-effective access and is suitable for flexible datasets like user data for web apps, address books, or device information.

### Q: What are the Azure storage redundancy options?
**A:** LRS (Locally Redundant Storage) replicates data 3 times within one datacenter. ZRS (Zone-Redundant Storage) replicates across 3 availability zones. GRS (Geo-Redundant Storage) replicates to a secondary region using LRS in both. GZRS (Geo-Zone-Redundant Storage) combines ZRS in the primary region with LRS in the secondary.

### Q: What is AzCopy?
**A:** AzCopy is a command-line utility for copying blobs and files to and from Azure storage accounts. It supports uploading, downloading, copying between accounts, and synchronisation. AzCopy works in one direction per sync command.

### Q: What is Azure Storage Explorer?
**A:** Azure Storage Explorer is a standalone GUI application for managing Azure storage resources from your desktop. It uses AzCopy under the hood and provides a graphical interface to upload, download, move, and manage blobs, files, queues, and tables.

### Q: What is Azure File Sync?
**A:** Azure File Sync enables you to cache Azure file shares on an on-premises Windows Server, creating a local copy for fast access. It supports cloud tiering, which keeps frequently accessed files local while tiering infrequently accessed files to the cloud.

### Q: What is Azure Migrate?
**A:** Azure Migrate is a centralised hub for discovering, assessing, and migrating on-premises servers, databases, and applications to Azure. It provides tools for assessment and migration, as well as integration with third-party migration tools.

### Q: What is Azure Data Box?
**A:** Azure Data Box is a physical data transfer service for moving large amounts of data (up to 80 TB per device) to Azure when network transfer would be too slow or impractical. Microsoft ships a storage device to you, you load your data, and ship it back for upload to Azure.

### Q: What is the difference between GRS and GZRS?
**A:** GRS uses LRS (3 copies in one datacenter) in both the primary and secondary regions. GZRS uses ZRS (copies across 3 availability zones) in the primary region and LRS in the secondary region, providing higher availability in the primary region.
