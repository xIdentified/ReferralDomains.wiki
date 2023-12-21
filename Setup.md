# ReferralDomains Wiki

## Getting Started
ReferralDomains allows players to create custom domains (based on their usernames) and invite new players. When new players join using these referral links and stay for a set amount of time, both the referrer and the new player receive rewards.

### Required!
- A domain for your server set up on Cloudflare.

## Step-by-Step Setup Guide

### Step 1: Cloudflare Configuration

Before you begin, ensure that your server is set up with a domain on Cloudflare. If you haven't done this yet, visit [Cloudflare](https://www.cloudflare.com) and follow their guides to set up your domain.

### Step 2: Finding Required Cloudflare Information

1. **API Key:**
   - Log in to your Cloudflare account.
   - Navigate to your profile and find the 'API Tokens' section.
   - Create a new API token with permissions to edit DNS settings.
   - Copy the generated API key.

2. **Zone ID:**
   - Go to your Cloudflare dashboard.
   - Select your domain.
   - Your Zone ID is listed in the right sidebar under 'API'.

### Step 3: Configuring `config.yml`

Edit the `config.yml` of the ReferralDomains plugin with the necessary details:

```yaml
cloudfare-api-key: 'Your_Cloudflare_API_Key'
zone-id: 'Your_Zone_ID'
server-ip: 'Your_Server_IP'
server-port: Your_Server_Port
server-domain: "yourdomain.com"

referrer-rewards:
  - 'give {player} diamond 5'
  - 'eco give {player} 1000'
  - 'say Thanks for referring a friend, {player}!'
referrer-random-reward: false

new-player-rewards:
  - 'give {player} iron_ingot 10'
  - 'eco give {player} 500'
  - 'say Thanks for joining from a referral, {player}!'
new-player-random-reward: false

required_online_minutes: 1
debug_mode: true
