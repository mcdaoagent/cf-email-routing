---
name: cf-email-routing
description: "Cloudflare Email Routing setup — domain email forwarding to Gmail/any address. Covers DNS config, API-based setup, catch-all rules, bulk domain routing, and custom address mapping."
version: 1.0.0
author: Mcdao
license: MIT
metadata:
  hermes:
    tags: [cloudflare, email, dns, routing, gmail, forwarding, bulk, domain]
    related_skills: [cloudflare-bulk-register, cloudflare-workers-deploy, cloudflare-registration, himalaya]
---

# Cloudflare Email Routing

Set up domain email forwarding via Cloudflare Email Routing. Route `*@yourdomain.com` to Gmail or any address. API-based for bulk operations.

## When to Use

- Forward domain email to Gmail/outlook
- Create custom email addresses (info@, support@, hello@)
- Bulk setup email routing for multiple domains
- Catch-all routing (any@domain → your@gmail.com)

## Prerequisites

- Domain(s) added to Cloudflare (NS pointing to CF)
- Cloudflare API token with **Email Routing** permission
- Target email address (Gmail, etc.)

## Quick Setup (Dashboard)

1. CF Dashboard → Domain → **Email Routing**
2. Click **Get Started** (if first time)
3. CF auto-adds MX + TXT records for email auth
4. **Routing Rules** tab → **Add address**
   - Custom address: `info@yourdomain.com`
   - Destination: `your@gmail.com`
5. **Catch-All** → Enable → Forward to `your@gmail.com`

## API-Based Setup (for automation)

### Auth

```bash
export CF_API_TOKEN="your-token"
export CF_ACCOUNT_ID="your-account-id"
```

### Enable Email Routing on a Domain

```bash
# Step 1: Add required DNS records (MX + TXT + SPF)
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "MX",
    "name": "@",
    "content": "route1.mx.cloudflare.net",
    "priority": 44,
    "proxied": false
  }'

curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "MX",
    "name": "@",
    "content": "route2.mx.cloudflare.net",
    "priority": 19,
    "proxied": false
  }'

curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "MX",
    "name": "@",
    "content": "route3.mx.cloudflare.net",
    "priority": 99,
    "proxied": false
  }'

# SPF record
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "TXT",
    "name": "@",
    "content": "v=spf1 include:_spf.mx.cloudflare.net ~all",
    "proxied": false
  }'
```

### Create Email Routing Rules (API)

```bash
# Add a specific forwarding rule
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/email/routing/rules" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "actions": [
      {
        "type": "forward",
        "value": ["your@gmail.com"]
      }
    ],
    "matchers": [
      {
        "type": "literal",
        "field": "to",
        "value": "info@yourdomain.com"
      }
    ],
    "enabled": true,
    "name": "forward-info-to-gmail"
  }'

# Enable catch-all (forward ALL emails to destination)
curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/email/routing/rules/catch_all" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "actions": [
      {
        "type": "forward",
        "value": ["your@gmail.com"]
      }
    ],
    "matchers": [
      {
        "type": "all"
      }
    ],
    "enabled": true
  }'
```

### Get Zone ID

```bash
# From domain name
ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=yourdomain.com" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" | jq -r '.result[0].id')
echo "Zone ID: ${ZONE_ID}"
```

### List Email Routing Rules

```bash
curl -s "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/email/routing/rules" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" | jq '.result[] | {name, enabled, matchers, actions}'
```

### Check Email Routing Status

```bash
curl -s "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/email/routing" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" | jq '.result'
```

## Bulk Domain Setup

```bash
#!/bin/bash
# Setup email routing for multiple domains
DOMAINS=("domain1.com" "domain2.com" "domain3.com")
DEST_EMAIL="your@gmail.com"
CF_API_TOKEN="your-token"

for domain in "${DOMAINS[@]}"; do
  echo "=== Processing: ${domain} ==="
  
  # Get zone ID
  ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=${domain}" \
    -H "Authorization: Bearer ${CF_API_TOKEN}" | jq -r '.result[0].id')
  
  if [ "$ZONE_ID" = "null" ] || [ -z "$ZONE_ID" ]; then
    echo "  SKIP: Domain not found in CF"
    continue
  fi
  
  # Add MX records (skip if already exist)
  for priority in 44 19 99; do
    case $priority in
      44) mx="route1.mx.cloudflare.net" ;;
      19) mx="route2.mx.cloudflare.net" ;;
      99) mx="route3.mx.cloudflare.net" ;;
    esac
    
    curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
      -H "Authorization: Bearer ${CF_API_TOKEN}" \
      -H "Content-Type: application/json" \
      --data "{\"type\":\"MX\",\"name\":\"@\",\"content\":\"${mx}\",\"priority\":${priority},\"proxied\":false}" \
      | jq -r '.success // "already exists"'
  done
  
  # Add SPF
  curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
    -H "Authorization: Bearer ${CF_API_TOKEN}" \
    -H "Content-Type: application/json" \
    --data '{"type":"TXT","name":"@","content":"v=spf1 include:_spf.mx.cloudflare.net ~all","proxied":false}' \
    | jq -r '.success // "already exists"'
  
  # Enable catch-all
  curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/email/routing/rules/catch_all" \
    -H "Authorization: Bearer ${CF_API_TOKEN}" \
    -H "Content-Type: application/json" \
    --data "{\"actions\":[{\"type\":\"forward\",\"value\":[\"${DEST_EMAIL}\"]}],\"matchers\":[{\"type\":\"all\"}],\"enabled\":true}" \
    | jq -r '.success'
  
  echo "  Done: ${domain}"
done
```

## Common Email Addresses to Create

For a professional domain setup:

| Address | Purpose |
|---------|---------|
| `hello@` | General contact |
| `info@` | Information requests |
| `support@` | Customer support |
| `noreply@` | Automated emails |
| `admin@` | Administration |
| `team@` | Team communications |

## Pitfalls

1. **NS must propagate first** — Email Routing won't work until domain NS points to CF. Check: `dig +short yourdomain.com NS`
2. **MX records conflict** — If domain already has MX records (from another provider), delete them first. CF Email Routing needs exclusive MX control.
3. **Catch-all vs specific rules** — Catch-all catches EVERYTHING. Specific rules take priority over catch-all. Use specific rules for known addresses, catch-all as fallback.
4. **Gmail "Send as"** — To send FROM your domain email in Gmail, you need SMTP credentials (not just forwarding). Use a service like Resend, Mailgun, or SES for sending. CF Email Routing is receive-only.
5. **Rate limits** — CF Email Routing has rate limits: ~1000 emails/day for free plan. Bulk forwarding may hit limits.
6. **API token permissions** — Need "Email Routing" permission group in addition to DNS. The `cfut_` tokens from bulk registration DON'T have this permission.
7. **Catch-all takes time** — After enabling catch-all, it may take 5-10 minutes to activate. Test with a unique address (e.g., `test123@yourdomain.com`).
8. **SPF/DKIM** — For deliverability when sending FROM your domain, you need SPF + DKIM records. CF auto-adds SPF for receiving, but sending requires your email service's records.

## Verification

```bash
# Test email routing (send to a random address on your domain)
# Check if it arrives at your destination Gmail

# Verify MX records
dig +short yourdomain.com MX
# Expected: route1/2/3.mx.cloudflare.net

# Verify SPF
dig +short yourdomain.com TXT
# Expected: "v=spf1 include:_spf.mx.cloudflare.net ~all"

# Check routing status via API
curl -s "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/email/routing" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" | jq '.result | {enabled, status, name, tag}'
```

## Integration with Cloud Mail

For full email service (send + receive), combine CF Email Routing with [cloud-mail](https://github.com/maillab/cloud-mail):

- **Receive**: CF Email Routing → catch-all → Cloud Mail Worker
- **Send**: Cloud Mail Worker → Resend API
- **UI**: Cloud Mail Vue3 frontend

See `cloudflare-workers-deploy` skill for cloud-mail deployment.
