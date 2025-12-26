# JCP Analytics API Library

## Description
API library for JCP Analytics metrics

## Setup

### Environment Configuration
Configure environments in `http-client.env.json`:
- `stgn` - staging environment, default
- `prod` - production environment is not properly supported yet

### Authentication
1. Run OAuth token request from `http-methods/oauth.http`
2. Token automatically saves to global variable `access_token`

## Usage

All HTTP requests use global variables:
- `{{base_url}}` - API base URL (from environment)
- `{{access_token}}` - OAuth token (from authentication)

### Available Endpoints

See `http-methods/` directory for request examples:
- `metrics/adoption.http` - User adoption metrics
- `metrics/effectiveness.http` - Effectiveness metrics
- `metrics/creditsUsage.http` - Credits usage metrics
- `oauth.http` - Authentication
