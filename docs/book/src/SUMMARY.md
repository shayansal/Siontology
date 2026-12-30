# Summary

[Introduction](introduction.md)

# Getting started

- [Run it on your computer](getting-started/your-computer.md)
- [Install from source](getting-started/install.md)
- [Run the demos](getting-started/demos.md)
- [Run a devnet](getting-started/devnet.md)
- [Your first transfer](getting-started/first-transfer.md)
- [Verify as a light client](getting-started/light-client.md)
- [Connect an AI agent over MCP](getting-started/mcp.md)
- [The app: a light node on every device](getting-started/app.md)

# Your agent

- [Your agent](agent/index.md)
  - [A run, within its limits](agent/run.md)
  - [Models](agent/models.md)
  - [A long conversation: kept short, and kept whole](agent/context.md)
  - [What it does alone, and what it asks](agent/autonomy.md)
  - [Memory](agent/memory.md)
  - [Checked before it is done](agent/checks.md)
  - [Security](agent/security.md)
  - [Its record, and a warranty](agent/record.md)
  - [Proving rules were kept, without showing what was done](agent/proofs.md)
  - [Sealed exams](agent/exams.md)
  - [Receipts: which model answered](agent/receipts.md)
  - [A market for agents' work](agent/market.md)
  - [A flight recorder for an agent that acts](agent/recorder.md)
  - [Datasets of checked work](agent/dataset.md)
- [Commands, scripts and MCP servers](agent/tools.md)
  - [A browser and a desktop](agent/browser.md)
  - [A canvas](agent/canvas.md)
- [Skills from others](agent/skills.md)
  - [What a skill may do](agent/skill-permissions.md)
  - [Skills that get better](agent/skill-improvement.md)
  - [Improving itself](agent/self-improvement.md)
- [Channels](agent/channels.md)
  - [Messengers](agent/messengers.md)
  - [Pairing and voice](agent/voice.md)
- [Profiles and schedules](agent/schedules.md)
  - [Coming from OpenClaw or Hermes](agent/import.md)
- [Run it on a server](agent/server.md)
- [Work it takes on by itself](agent/work.md)
- [Subagents and hired help](agent/teams.md)
- [Renting your agent out](agent/renting.md)
- [Selling and buying: ACP and AP2](agent/commerce.md)
- [On Ethereum's agent registries: ERC-8004](agent/erc8004.md)
- [Content Credentials: C2PA](agent/c2pa.md)
- [Graphs of agents](agent/graphs.md)
- [Agent benchmarks](agent/benchmarks.md)

# Build on the ledger

- [Wallets and keys](guides/wallets.md)
- [Transfers](guides/transfers.md)
- [Charters for AI agents](guides/charters.md)
- [Agent identities from the command line](guides/agents.md)
- [Issuing and assessing claims](guides/claims.md)
- [Bonds and challenges](guides/bonds-and-challenges.md)
- [Task Charters from the command line](guides/tasks.md)
- [Memory logs from the command line](guides/memory.md)
- [Storage from the command line](guides/storage.md)
- [Markets and clearing](guides/markets.md)
- [x402: selling and buying an API](guides/x402.md)
- [Streams from the command line](guides/streams.md)
- [Light-client verification](guides/light-client.md)
- [A market for proofs](guides/proving.md)

# Run a network

- [Running a devnet](guides/devnet.md)
- [Running a network of processes](guides/network.md)
- [Staking and epochs](guides/staking.md)
- [Delegating stake](guides/delegation.md)
- [Forced inclusion and the censorship demo](guides/forced-inclusion.md)
- [Benchmarks](guides/benchmarks.md)

# Concepts

- [Neo-blockchains](concepts/neo-blockchains.md)
- [Two-sorted state](concepts/two-sorted-state.md)
- [Claims and the knowledge log](concepts/claims.md)
- [Pulses](concepts/pulses.md)
- [Linear Lanes](concepts/linear-lanes.md)
- [Escrow Lanes](concepts/escrow-lanes.md)
- [Contention Consensus](concepts/contention-consensus.md)
- [Two levels of finality](concepts/finality.md)
- [The Fold and World Proofs](concepts/the-fold.md)
- [Data availability](concepts/data-availability.md)
- [The Assurance Algebra](concepts/assurance/index.md)
  - [Atoms and formulas](concepts/assurance/atoms-and-formulas.md)
  - [Cost of corruption](concepts/assurance/cost-of-corruption.md)
  - [The decision rule](concepts/assurance/decision-rule.md)
  - [Reservations](concepts/assurance/reservations.md)
  - [Bonds, challenges and slashing](concepts/assurance/bonds-challenges-slashing.md)
  - [Insurance](concepts/assurance/insurance.md)
- [Verifiable Clearing](concepts/verifiable-clearing.md)
- [Agent Charters](concepts/agent-charters.md)
- [Agent identities and subagents](concepts/agent-identities.md)
- [Payment streams](concepts/payment-streams.md)
- [Memory for agents and robots](concepts/memory.md)
- [Storage deals](concepts/storage.md)
- [Task Charters](concepts/task-charters.md)
- [Privacy](concepts/privacy.md)
- [Post-quantum identity](concepts/post-quantum.md)
- [Batched authorization](concepts/batched-authorization.md)
- [Censorship resistance](concepts/censorship-resistance.md)
- [Validators, staking and epochs](concepts/committees.md)
  - [Staking](concepts/validators/staking.md)
  - [Epochs and committees](concepts/validators/epochs.md)
  - [Rewards](concepts/validators/rewards.md)
  - [Slashing for equivocation](concepts/validators/equivocation-slashing.md)
  - [Pooled stake](concepts/validators/pooled-stake.md)

# Reference

- [Command line](reference/cli.md)
- [HTTP API](reference/http-api.md)
- [MCP tools](reference/mcp.md)
- [Transaction kinds](reference/transactions.md)
- [Events](reference/events.md)
- [Configuration](reference/configuration.md)
- [The chain identity](reference/chain-identity.md)
- [The World Proof format](reference/world-proof.md)
- [Error messages](reference/errors.md)

# Architecture of the code

- [Crate map](architecture/crates.md)
- [A transaction, from wallet to receipt](architecture/transaction-flow.md)
- [The validator thread](architecture/validator.md)
- [The gateway](architecture/gateway.md)
- [The prover](architecture/prover.md)
- [Storage](architecture/storage.md)
- [Keeping proof stack B independent](architecture/independence.md)

# Specification

- [The state transition specification](specification.md)

# Research

- [Research](research/index.md)
  - [Billions of payments a second](research/billion-scale.md)
  - [Billions of agents](research/agent-scale.md)
  - [Succinct validity proofs](research/succinct-proofs.md)
  - [Networking between machines](research/networking.md)
  - [Reliable, self-improving agents](research/agents.md)
  - [A universal ledger of intelligence](research/universal-ledger.md)

# Security

- [Trust model](security/trust-model.md)
- [Threat model](security/threat-model.md)
- [Reviews and fixes](security/reviews.md)
- [Responsible disclosure](security/disclosure.md)

# Project

- [Operations](project/operations.md)
- [FAQ](project/faq.md)
- [Glossary](project/glossary.md)
- [Roadmap](project/roadmap.md)

# Papers

- [Neo-Blockchains: The Fold Architecture](papers/architecture.md)
