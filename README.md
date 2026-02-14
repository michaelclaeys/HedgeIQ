# HedgeIQ

Real-time options greeks analytics platform for cryptocurrency derivatives.

## Overview

HedgeIQ is a live analytics platform that tracks options greeks and gamma exposure (GEX) across crypto derivatives markets. It connects to exchange WebSocket APIs to process real-time options flow data, compute dealer positioning, and deliver actionable greeks analytics through an interactive dashboard.

## Key Features

- Live gamma exposure (GEX) profiling across strikes and expirations
- Real-time dealer positioning and inventory tracking from options flow
- Strike-level greeks aggregation (delta, gamma, vanna, charm)
- Options flow monitoring with trade-level granularity
- Interactive dashboard with real-time charts and heatmaps

## Architecture

- **Backend** ([hedgeiq-backend](https://github.com/michaelclaeys/hedgeiq-backend)): Python/FastAPI server with Deribit WebSocket integration, greeks computation, and REST API
- **Frontend** ([hedgeiq-frontend](https://github.com/michaelclaeys/hedgeiq-frontend)): Web dashboard for visualizing GEX profiles, dealer positioning, and options flow

## Data Source

Currently supports Deribit for BTC and ETH options data via their WebSocket API.

## License

MIT
