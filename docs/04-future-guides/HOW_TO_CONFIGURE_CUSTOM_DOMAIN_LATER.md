# How to Configure Custom Domain Later

## Purpose

This guide explains the conceptual path to attach a custom domain after your site has been generated.

## High-Level Steps

1. Purchase or use an existing domain from your registrar.
2. Open your Vercel project settings and add the custom domain.
3. Apply DNS records required by Vercel at your DNS provider.
4. Wait for DNS propagation and certificate issuance.
5. Set primary domain and redirect rules (for example, `www` -> apex or apex -> `www`).

## Recommended Canonical Strategy

Use one canonical host and redirect all alternatives to it. This improves URL consistency and SEO behavior.

## Common Pitfalls

- Missing or incorrect DNS record type.
- Conflicting existing records.
- Not configuring redirect between `www` and apex.
- Forgetting to update site metadata/canonical URLs.

## Post-Setup Verification

- Confirm the domain resolves over HTTPS.
- Verify redirect behavior matches canonical strategy.
- Check that deployment previews still function separately from production domain.
