Welcome to the DataAlchemy wiki!

DataAlchemy is a multi-agents AI system that could convert enterprise internal data, like documents, emails, meeting memo, jira, confluence pages, DBs, Backup Data, to reliable knowledge assistant through rough data cleaner (spark), fine clean, RAG, LoRA, and finalist.

This project is tailor-made for laptops with AMD AI Max+395 CPUs. Because this CPU architecture is relatively new, ROCm cannot perfectly support all its features. Furthermore, the developers are committed to a Windows + WSL development environment. Therefore, this project has become cross-platform, with GPU computing-related components running on Windows and other components, such as Spark, S3, and Redis, running on Kubernetes. The developers strive to create a pluggable and scalable system to meet the needs of true enterprise-level applications.

Currently, the personal preview release is ready.

# Architecutre
![DataAlchemy](https://github.com/user-attachments/assets/a43620de-9195-4400-8c5b-6f127ee85429)


# Road Map
## 1. Short term plan
1.1 ETL on linux (wsl), deploy spark cluster + k3d (wsl) to do rough data cleaning.

1.2 LoRA on WSL, Currently ROCm could only work on windows on my laptop. Maybe I will setup Olive in place of ROCm on WSL.

1.3 Deploy strong inference tools, like vLLM, to optimize the inference performance.

1.4 Improve inference capablity through multi roles AI agent mechanism.

1.5 Multi-Users interactive webUI.

## 2. Long term plan
2.1 Digital twins

