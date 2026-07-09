# CF Email Routing Skill

Cloudflare Email Routing setup — domain email forwarding to Gmail/any address.

## Features

- DNS config (MX + SPF records)
- API-based setup for automation
- Catch-all rules (any@domain → Gmail)
- Custom address mapping (info@, support@, etc.)
- Bulk domain routing
- Integration with Cloud Mail

## Quick Start

```bash
# Set your Cloudflare API token
export CF_API_TOKEN="your-token"

# Get zone ID for your domain
ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=yourdomain.com" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" | jq -r '.result[0].id')

# Enable catch-all forwarding to Gmail
curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/email/routing/rules/catch_all" \
  -H "Authorization: Bearer ${CF_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "actions": [{"type": "forward", "value": ["your@gmail.com"]}],
    "matchers": [{"type": "all"}],
    "enabled": true
  }'
```

## Documentation

See [SKILL.md](SKILL.md) for full documentation including:
- Dashboard setup guide
- API-based automation
- Bulk domain setup script
- Common pitfalls
- Verification steps

## License

MIT
