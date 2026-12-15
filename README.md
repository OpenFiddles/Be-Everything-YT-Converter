# Be Everything — authorized media conversion

This repository contains the GitHub Actions media-processing runner used by Be Everything (BE).

## Intended flow

1. The BE Cloudflare Worker identifies the provider and asset, verifies explicit rights, and confirms permission to download, transcode, store, and stream.
2. For PeerTube, the Worker calls the instance's public REST API, selects an approved direct media file URL, and dispatches that URL with the job ID and output height. For other supported providers, it dispatches an approved provider page URL.
3. GitHub Actions validates the provider-specific host policy. PeerTube files are downloaded directly from the API-provided file URL; yt-dlp is installed and used only for providers configured with mode `yt-dlp`.
4. FFmpeg converts the resolved file to Roku-compatible H.264/AAC MP4.
5. The workflow publishes a short-lived artifact named `be-media-JOB_ID`.
6. The Worker retrieves only the matching artifact, validates the job and media metadata, re-checks rights, and uploads the MP4 to the private Supabase temporary-media bucket.
7. BE issues Roku a short-lived playback URL. Supabase cleanup removes the temporary object when its retention expires.

## Required GitHub Actions repository variable

Configure `BE_MEDIA_PROVIDER_RULES` in the GitHub mirror repository's Actions variables. This is a JSON object mapping each BE provider identifier to its processing mode and approved host suffixes, plus an extractor pattern only for yt-dlp providers:

```json
{
  "example_provider": {
    "hosts": ["media.example.org", "cdn.example.org"],
    "extractor": "^ExampleProvider$"
  }
}
```

Replace the example with provider IDs, hostnames, and extractor names that BE has independently reviewed. Do not use broad catch-all patterns such as `.*`, `all`, or unrestricted generic extractors. The workflow fails closed if the variable is missing, malformed, or does not contain the requested provider. Because GitHub Actions executes in the mirror, this variable must be configured in the GitHub repository where the workflow runs.

## PeerTube: use its public API, not yt-dlp

PeerTube exposes a public REST API. The BE Worker should request the video's API record from the verified instance (for example, `GET /api/v1/videos/{id}`), enforce BE's instance and per-video rights checks, then select a compatible direct file URL from `files[].fileUrl` or `streamingPlaylists[].files[].fileUrl`. Prefer a complete downloadable file; do not pass an HLS playlist URL to this single-file download path.

Configure the exact verified instance and any approved file/CDN hosts in the GitHub Actions repository variable:

```json
{
  "peertube": {
    "mode": "direct",
    "hosts": ["videos.example.org", "media.example.org"]
  }
}
```

The Worker must pass the API-returned direct `fileUrl` as `source_url`, not the PeerTube watch-page URL. The workflow downloads it directly with HTTPS-only redirects and verifies the final redirect host against this allowlist before FFmpeg conversion. The API's presence does not itself grant download, transcoding, storage, or redistribution rights; BE must verify those permissions separately.

Official API references: [PeerTube video API fields](https://docs.joinpeertube.org/api-rest-reference/api/video.html) and [REST API quick start](https://docs.joinpeertube.org/api/rest-getting-started).

## Other providers: yt-dlp

For providers that require an approved yt-dlp extractor, configure their exact hostnames and extractor-name patterns:

```json
{
  "example_provider": {
    "mode": "yt-dlp",
    "hosts": ["media.example.org"],
    "extractor": "^ExampleProvider$"
  }
}
```

The same fail-closed host policy applies. Do not use broad catch-all patterns such as `.*` or unrestricted generic extractors.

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

This workflow is a processing runner, not a discovery or media-rights system. The Worker must approve the provider, asset, and explicit download/transcode/storage/stream permissions before dispatch. YouTube URLs are explicitly rejected and must never enter this pipeline. PeerTube uses its public API and direct file URLs; yt-dlp is reserved for other explicitly configured providers. Do not use this workflow to extract protected platform streams, bypass access controls, or process media without permission.

The host/extractor policy is an additional defense, not a substitute for the Worker's rights decision. The Cloudflare Worker must validate the workflow completion event, repository/workflow/ref and job ID, retrieve only the matching artifact, validate the MP4 with ffprobe, and re-check rights before making the asset available. Never expose GitHub or Supabase service credentials to Roku.

## Dispatch inputs

- `job_id`: 8–128 characters, letters/numbers/underscore/hyphen.
- `provider`: lowercase BE provider identifier configured in `BE_MEDIA_PROVIDER_RULES`.
- `source_url`: short-lived HTTPS URL approved by the BE Worker. For PeerTube this must be the direct file URL returned by the public API; for yt-dlp providers it is the approved provider page URL.
- `max_height`: 720 or 480.

## Required follow-up integration

The Cloudflare Worker must dispatch this workflow using a narrowly scoped GitHub credential, then receive and validate a workflow completion event. Keep credentials in server-side secrets. The workflow artifact is temporary transport only; Supabase Storage is the BE temporary playback store.
