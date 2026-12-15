# Yt to mp4 — BE authorized media conversion

This repository contains the GitHub Actions FFmpeg runner used by Be Everything (BE).

## Intended flow

1. The BE Cloudflare Worker checks provider identity, explicit media rights, and requested processing permissions.
2. The Worker dispatches the BE Authorized Media Conversion workflow with a job ID, provider, short-lived direct media URL, and output height.
3. GitHub Actions downloads only that already-authorized direct media resource and converts it with FFmpeg.
4. The workflow publishes a short-lived GitHub Actions artifact named be-media-JOB_ID.
5. The Worker retrieves the completed artifact, validates the job and media metadata, then uploads the MP4 to the private Supabase temporary-media bucket.
6. BE issues Roku a short-lived playback URL. Supabase cleanup removes the temporary object when its retention expires.

## Output limits

- MP4 container, H.264 video, AAC audio.
- 720p maximum by default; 480p fallback.
- 50 MiB maximum output, matching the current BE temporary asset limit.
- 500 MiB maximum source download.
- 20-minute workflow timeout.
- GitHub artifact retention: 1 day.
- No 4K or 1440p output.

## Authorization and source restrictions

The workflow is a processing runner, not a source-discovery or media-rights system. The Worker must approve the provider, asset, and explicit download/transcode/storage/stream permissions before dispatch. The workflow rejects YouTube URLs and does not extract protected platform streams. Only direct HTTPS media URLs that the Worker has already authorized may be supplied.

The Cloudflare Worker must also validate the workflow_run completion event, verify the workflow/repository/ref and job ID, retrieve only the matching artifact, validate the MP4 with ffprobe, and re-check rights before making the asset available. Never expose GitHub or Supabase service credentials to Roku.

## Dispatch inputs

- job_id: 8–128 characters, letters/numbers/underscore/hyphen.
- provider: lowercase provider identifier.
- source_url: short-lived HTTPS direct-media URL from the BE Worker.
- max_height: 720 or 480.

## Required follow-up integration

Configure the Cloudflare Worker with a narrowly scoped GitHub credential that can dispatch this workflow and read its artifacts. Configure a GitHub Actions completion webhook to notify the Worker. Keep all credentials in server-side secrets. The workflow artifact is temporary transport only; Supabase Storage is the BE temporary playback store.