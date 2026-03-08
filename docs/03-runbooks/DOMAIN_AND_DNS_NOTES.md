# Domain and DNS Notes

## Domain Target

Primary domain: `gastong256.dev`

## Recommended Canonical Setup

- Canonical host: `gastong256.dev` (apex)
- Secondary host: `www.gastong256.dev`
- Redirect: `www.gastong256.dev` -> `gastong256.dev` (permanent redirect)

This avoids duplicate host indexing and keeps one stable public URL.

## Practical DNS Guidance

- Point apex domain to frontend hosting target (Vercel-recommended record type for apex).
- Point `www` to frontend target, then apply redirect rule to apex.
- Verify HTTPS certificates for both hosts.
- Validate that canonical tags in frontend reference apex URLs.

## Validation Checklist

- [ ] `https://gastong256.dev` loads correctly.
- [ ] `https://www.gastong256.dev` redirects to apex.
- [ ] Browser certificate is valid on both hosts.
- [ ] Search metadata reflects apex canonical URLs.
