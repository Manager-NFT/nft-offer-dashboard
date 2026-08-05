# CounterPilot

CounterPilot is an internal tool for NFT collection analytics, trait analysis, marketplace monitoring, and controlled offer management workflows.

## Purpose

CounterPilot helps analyze NFT collections, inspect trait distribution, monitor marketplace data, and prepare offer automation workflows with strict user-defined safety limits.

The application is designed for controlled NFT market research and offer management on OpenSea. It focuses on reading current collection data, evaluating market conditions, and preparing bounded offer logic rather than bypassing marketplace protections or rate limits.

## Current Features

- Collection search and metadata lookup
- Collection statistics, floor price, top offer, listings, and volume monitoring
- NFT metadata, image, token ID, trait, and rarity-rank loading
- Trait catalog loading and trait distribution analysis
- Multi-trait NFT filtering with AND / OR modes
- Token ID include and exclude lists
- Direct links back to OpenSea for source collections and NFTs
- Local caching for relatively stable metadata and collection data
- Exact NFT targeting for Item Offer workflows
- Token Task workflows for selected NFTs, token ID ranges, and trait-filtered targets
- Rank Task workflows for rarity-rank based targeting inside a collection
- User-configurable rank zones for high-rarity and mid-rarity NFT groups
- Benchmark NFT selection for market signal analysis
- Item Offer, Trait Offer, and Collection Offer market-signal reading
- Median-based offer signal calculation with floor-price protection
- Public wallet and public offer observation
- Max Bid Scanner for controlled market-response analysis
- OpenSea Stream usage as a low-latency market signal
- Fresh REST verification before eligible trading actions
- Wallet-aware WETH balance and allowance checks
- Aggregate exposure checks
- Active-offer limits
- Local order hash tracking
- Off-chain cancellation of tracked offers
- Local activity history and audit logs
- Manual start, pause, resume, stop, edit, and delete controls for tasks
- Shared client-side request limiter, queues, deduplication, and retry handling
- Persistent STOP ALL safety control

## Planned / In Progress

- Read-only market intelligence panel for major NFT collections
- Historical market movement comparison
- Official collection news and security alert feeds
- Expanded read-only wallet inventory views
- Collection and trait offer submission workflows after additional safety validation
- Listing publication workflows after additional safety validation

## OpenSea API Usage

The application uses the OpenSea API to fetch collection metadata, NFT traits, listings, offers, NFT details, and marketplace data.

OpenSea API usage is intended to support:

- showing collection details, statistics, and market state;
- showing NFT metadata and trait information;
- monitoring listings and offers;
- preparing and managing controlled offer workflows for selected NFT targets;
- reconciling submitted or tracked offer state.

The app is designed to respect OpenSea API limits by using request throttling, caching, bounded queues, backoff, and rate-limit headers such as `X-RateLimit-*` and `Retry-After`.

## Safety Controls

Offer automation workflows are designed around explicit user limits, including:

- maximum offer price;
- hard cap;
- maximum active offers;
- floor stop;
- exposure cap;
- offer duration;
- outbid step;
- wallet balance checks;
- allowance checks;
- duplicate submission prevention;
- manual start and stop controls.

The project does not intend to rotate API keys, accounts, wallets, or IP addresses to bypass OpenSea rate limits.

## Status

This project is currently an internal alpha / active prototype. Core collection analytics, trait analysis, selected offer-management workflows, request limiting, local logging, and safety controls are implemented. Some collection-level, trait-level, listing, and market-intelligence modules remain read-only or in progress.
