# Be Everything — authorized media conversion

This repository contains the GitHub Actions media-processing runner used by Be Everything (BE).

## Intended flow

1. The BE Cloudflare Worker identifies the provider and asset, verifies explicit rights, and confirms permission to download, transcode, store, and stream.
2. The Worker dispatches this workflow with a job ID, provider identifier, approved provider-page URL, and output height.
3. GitHub Actions validates the provider-specific host and extractor policy, then uses yt-dlp to resolve and download exactly one media asset.
4. FFmpeg converts the resolved file to Roku-compatible H.264/AAC MP4.
5. The workflow publishes a short-lived artifact named `be-media-JOB_ID`.
6. The Worker retrieves only the matching artifact, validates the job and media metadata, re-checks rights, and uploads the MP4 to the private Supabase temporary-media bucket.
7. BE issues Roku a short-lived playback URL. Supabase cleanup removes the temporary object when its retention expires.

## Required GitHub Actions repository variable

Configure `BE_YTDLP_PROVIDER_RULES` in the GitHub mirror repository's Actions variables. This is a JSON object mapping each BE provider identifier to its approved host suffixes and yt-dlp extractor-name pattern:

```json
{
  "example_provider": {
    "hosts": ["media.example.org", "cdn.example.org"],
    "extractor": "^ExampleProvider$"
  }
}
```

Replace the example with provider IDs, hostnames, and extractor names that BE has independently reviewed. Do not use broad catch-all patterns such as `.*`, `all`, or unrestricted generic extractors. The workflow fails closed if the variable is missing, malformed, or does not contain the requested provider. Because GitHub Actions executes in the mirror, this variable must be configured in the GitHub repository where the workflow runs.

## Example: enable an approved PeerTube instance

yt-dlp includes a dedicated `PeerTube` extractor. To enable a specific PeerTube instance, add its exact hostname to the GitHub Actions repository variable. For example, if BE has independently verified the instance and the Worker has approved the individual video's download, transcode, storage, and streaming rights:

```json
{
  "peertube": {
    "hosts": ["videos.example.org"],
    "extractor": "^PeerTube$"
  }
}
```

Use the actual hostname of each verified instance; do not add a wildcard for all PeerTube instances. The BE Worker must still enforce its instance allowlist and per-video rights checks before dispatch. This setting enables yt-dlp resolution and FFmpeg conversion for approved PeerTube assets; it does not grant rights by itself.

The same mechanism supports other yt-dlp extractors by using their exact extractor names and separately reviewed hostnames. Check the upstream supported-site list before adding a provider, because extractor availability can change: https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md

## Output and resource limits

- MP4 container, H.264 video, AAC audio.
- 720p maximum by default; 480p fallback.
- 50 MiB maximum output, matching the BE temporary asset limit.
- 500 MiB maximum resolved source.
- 20-minute workflow timeout.
- GitHub artifact retention: 1 day.
- No 4K or 1440p output.
- One asset per job; playlists and sidecar metadata/subtitle downloads are disabled.

## Authorization and source restrictions

This workflow is a processing runner, not a discovery or media-rights system. The Worker must approve the provider, asset, and explicit download/transcode/storage/stream permissions before dispatch. YouTube URLs are explicitly rejected and must never enter this pipeline. Do not use this workflow to extract protected platform streams, bypass access controls, or process media without permission.

The host/extractor policy is an additional defense, not a substitute for the Worker's rights decision. The Cloudflare Worker must validate the workflow completion event, repository/workflow/ref and job ID, retrieve only the matching artifact, validate the MP4 with ffprobe, and re-check rights before making the asset available. Never expose GitHub or Supabase service credentials to Roku.

## Dispatch inputs

- `job_id`: 8–128 characters, letters/numbers/underscore/hyphen.
- `provider`: lowercase BE provider identifier configured in `BE_YTDLP_PROVIDER_RULES`.
- `source_url`: short-lived HTTPS provider-page URL approved by the BE Worker.
- `max_height`: 720 or 480.

## Required follow-up integration

The Cloudflare Worker must dispatch this workflow using a narrowly scoped GitHub credential, then receive and validate a workflow completion event. Keep credentials in server-side secrets. The workflow artifact is temporary transport only; Supabase Storage is the BE temporary playback store.
