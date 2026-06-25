# NFT Offer Dashboard

NFT Offer Dashboard is an internal tool for NFT collection analytics, trait analysis, and controlled offer management.

## Purpose

The project helps analyze NFT collections, inspect trait distribution, monitor marketplace data, and prepare offer automation workflows with safety limits.

## Planned Features

- Collection metadata lookup
- Trait catalog loading and trait distribution analysis
- Listings and offers monitoring
- Rank and rarity-based targeting
- Draft and simulation offer tasks
- Controlled item, trait, and collection offers
- Request caching and rate-limit aware API usage
- Safety controls for offer automation

## OpenSea API Usage

The application uses the OpenSea API to fetch collection metadata, NFT traits, listings, offers, and marketplace data.

The app is designed to respect OpenSea API limits by using request throttling, caching, and rate limit headers.

## Safety Controls

Offer automation workflows include:

- Maximum offer price
- Hard cap
- Maximum active offers
- Floor stop
- Exposure cap
- Offer duration
- Outbid step

## Status

This project is currently in the planning and prototype stage.
