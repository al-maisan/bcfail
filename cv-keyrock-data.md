# Muharem Hrnjadovic

[jobs@sink.tw](mailto:jobs@sink.tw) • [about me](https://al-maisan.github.io) • [github.com/al-maisan](https://github.com/al-maisan) • [linkedin.com/in/mhrnjad](https://www.linkedin.com/in/mhrnjad/)

**Data and backend engineer for financial data platforms.** Streaming and batch pipelines, large Postgres, financial reconciliation, and zero-incident operations in Python and Go.

Most recently backend team lead and top individual contributor at [Infrared Finance](https://infrared.finance/), the leading liquid-staking protocol on Berachain. Built and operated its data platform — ~470M indexed on-chain events into a 1.15 TB partitioned Postgres store — with **zero production incidents and no loss of user funds since mainnet launch**. Earlier at Kraken, reconciled on-chain, funding and trading data and replicated relational databases into Kafka for stream processing.

## Selected Impact

- **Data scale:** Authored an EVM event indexer (~470M events, ~90 event types) writing into a 1.15 TB partitioned Postgres database (~2.7B rows), with schema-level least-privilege isolation across ~14 services.
- **Streaming and batch:** At Kraken, built financial ETL and reconciliation pipelines plus live relational→Kafka replication and stream processing; Airflow-orchestrated batch jobs.
- **Data quality:** Reorg-safe, idempotent indexing keyed by transaction/log index with a reorg window; replay-vs-source count checks and freshness/gap alerting.
- **Reliability:** Incident-free operations since Feb 2025; RPC multi-provider failover with retryable-error classification; transaction-signing write path across 310 vaults (~55k ops/month).
- **Cost:** 56% AWS reduction ($8.6k → $3.8k/month, ~$58k annualized); RPC bill $3k → ~$300/month.

## Core Skills

- **Data:** Postgres (partitioning, indexing, I/O tuning at 2.7B-row scale), SQL, Kafka (live DB→Kafka replication, stream processing), Airflow, RabbitMQ, data modelling for streaming and batch, idempotent writes, reconciliation
- **Languages:** Python, Go; Rust (working knowledge); Elixir, SQL
- **Ops:** AWS, GCP, Terraform, Docker, Kubernetes, CI/CD, OTEL/Grafana, incident response, cost optimization
- **Finance/crypto:** On-chain/funding/trading data reconciliation, financial ETL, exchange and trading backends, EVM indexing, transaction signing/multisig
- **Leadership:** Hiring, mentoring, performance management, technical strategy

## Experience

### [Infrared Finance](https://infrared.finance/), remote — Backend Team Lead (*contract*)

*Oct 2024 – Present*

Backend team lead and top individual contributor for the leading liquid-staking protocol in the Berachain ecosystem. Delivered a new backend in 4 months for mainnet launch, with full operational ownership on AWS.

- Built and operated ~14 services over a **1.15 TB partitioned Postgres database holding ~2.7 billion rows**, with schema-level least-privilege isolation.
- Authored the Berachain/BSC event indexer, processing **~470 million on-chain events** across ~90 event types (~12.4M/month), with idempotent reorg-aware writes and replay-based data-quality checks.
- Owned the transaction-signing write path: harvesting across **310 vaults (~55k operations/month)**, dynamic fee adjustment, rebalancing, and iBERA/StakedIR withdrawals via multicall batching, nonce management and Safe-multisig automation.
- Designed RPC reliability and cost layer: multi-provider failover, retryable-error classification, cadence right-sizing; ~50% less sustained RPC volume.
- Drove a **56% AWS cost reduction** (~$8.6k → ~$3.8k/month, ~$58k annualized) through orphaned-resource teardown, VPC/NAT consolidation, Aurora I/O-Optimized migration, right-sizing and reserved-instance coverage.
- Hired two backend engineers and developed a junior engineer into primary owner of a production service; owned performance management. Sole engineer and operator since May 2026.

*Technologies:* Go, AWS, Terraform, Postgres

### [bloXroute Labs](https://bloxroute.com/), remote — team lead (*contract*)

*Apr 2024 – Oct 2024*

Built a backend that packages Solana transactions into bundles for [jito](https://www.jito.network/) searchers ([reference](https://github.com/jito-labs/searcher-examples)); the service generated $500k in profit before I left.

*Technologies:* Go, Solana, gRPC

### Pareto project, remote — lead dev (*contract*)

*Sep 2023 – Feb 2024*

System architecture and delivery of an open-source publishing platform for uncensorable investigative journalism, powered by Bitcoin/Lightning and Nostr; P2P backend design.

*Technologies:* Go, Postgres, Nostr

### [Helix Markets](https://github.com/Helix-ex/helix-markets), remote — CTO (*contract*)

*Jun 2022 – Jul 2023*

Hybrid-exchange system design with a decentralized funding subsystem on [ICP](https://internetcomputer.org/) and an off-chain trading engine; hired and advised the contract and backend team; represented the project to partners and investors.

*Technologies:* Go, Rust, Postgres, Vault, Kubernetes, ICP

### evrynet, remote — CTO (*contract*)

*Nov 2021 – Jun 2022*

Shaped product strategy into lean R&D: [floodgate](https://gitlab.com/Evrynet/floodgate/floodgate-api) (REST API for the Serum/OpenBook DEX), `sp1g0t` (trading bot), and goldrush (retail DEX UI). Hired and led the team that built them.

*Technologies:* Go, TypeScript, Postgres, Serum, Solana

### Relai AG, Zürich/remote — lead dev (*contract*)

*Apr 2021 – Nov 2021*

Designed a multi-exchange crypto broker with best-price guarantee, as reactive, message-driven services. Implemented the crypto service that constructs Bitcoin RBF transactions and pays out purchases.

*Technologies:* Go, Python, Postgres, Kubernetes, RabbitMQ

### Kraken, remote — senior software engineer

*Mar 2019 – Aug 2021*

- Reconciled financial streams and data sources (on-chain, funding and trading databases), investigating breaks and producing accounting-grade outputs.
- Built financial ETL for the accounting team, scheduled and monitored with Airflow.
- Replicated relational databases (MariaDB) live into Apache Kafka and processed the resulting streams for downstream consumers.

*Technologies:* Go, Python, MariaDB, Kafka, Airflow

### Earlier

- **Sygnum AG, Zürich — CTO / Technical Adviser** (*Jul 2018 – Jan 2019*): laid technical foundations; selected Elixir; drove the Warsaw development center; designed v1 architecture. *Elixir, MariaDB.*
- **Google, Zürich — Strategic Cloud Engineer** (*Nov 2016 – Jun 2018*): security-focused customer engineering in Google Cloud; contributions to Forseti. *Python, GCP.*
- **Monetas, Zug — CTO** (*Apr 2014 – Oct 2016*): built and managed a 20-person engineering team; delivered a crypto-transaction platform from scratch. *Go, Python, Postgres.*

## Open Source

- **[node-tracker](https://github.com/al-maisan/node-tracker):** Go service alerting on Bitcoin node lag and recovery, with debounced/no-loss alerts; packaged for Ubuntu PPA, Fedora COPR, Homebrew, `.deb` and container.
- **[gmt-mail](https://github.com/al-maisan/gmt-mail):** Go CLI for personalized bulk email over TLS-only SMTP, with validation, dry-run, retries and reconnects; packaged for Homebrew, PPA and COPR.

## Degree

Diplom-Informatiker (Univ.), University of Passau (master's in CS)

## Languages

- German — native / bilingual
- English — native / bilingual
