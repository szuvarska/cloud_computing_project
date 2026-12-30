# Cloud-project: Song Recognition App

A cloud-native song recognition web application (a simplified Shazam clone) built on Google Cloud Platform (GCP) for the Cloud Computing course at Warsaw University of Technology. Users can record an audio snippet or upload an audio file in the browser, and the application identifies the track within 5-15 seconds, returning song details and a link to its YouTube music video.

## Demo

### Main Page
<img src="https://github.com/nizwant/Cloud-project/blob/main/deliverable/img/main.png" alt="Main page of the song recognition app" width="700">

### Additional Views
<img src="https://github.com/nizwant/Cloud-project/blob/main/deliverable/img/rest.png" alt="Additional pages of the song recognition app" width="700">

## Key Features

- **Audio Recording & Upload:** Record a live snippet (including with background noise) or upload an audio file directly through the web interface.
- **Audio Fingerprinting & Matching:** Converts audio into simplified spectrograms and matches acoustic fingerprints against an indexed song database in 5-15 seconds.
- **Song Details & Playback:** Displays matched track metadata alongside an embedded YouTube music video link.
- **Automated Song Ingestion:** Crawls and indexes tracks from YouTube (seeded with top 10,000 songs lists and full artist discographies), storing only acoustic fingerprints and metadata.
- **Database Inspection:** View the list of currently indexed songs in the database.

## Architecture

The system is designed around serverless and managed GCP services, provisioned with Terraform.

<img src="https://github.com/nizwant/Cloud-project/blob/main/deliverable/img/architecture.png" alt="System architecture diagram" width="700">

### Tech Stack & GCP Services

- **Compute & Hosting:** Cloud Run (containerized services), Cloud Functions (song recognition request processing), App Engine (web UI)
- **Messaging & Networking:** Cloud Pub/Sub (asynchronous task queuing), Cloud Load Balancing
- **Database:** Cloud SQL (stores acoustic fingerprints and track metadata)
- **Infrastructure as Code:** Terraform
- **Audio Processing:** FFmpeg, custom Python fingerprinting pipeline

## System Workflows

### 1. Recognizing a Song
<img src="https://github.com/nizwant/Cloud-project/blob/main/deliverable/img/finding_what_song_it_is.png" alt="Workflow for recognizing a song" width="900">

### 2. Crawling & Adding New Songs
<img src="https://github.com/nizwant/Cloud-project/blob/main/deliverable/img/adding_new_songs.png" alt="Workflow for crawling and adding new songs" width="700">

### 3. Listing Indexed Songs
<img src="https://github.com/nizwant/Cloud-project/blob/main/deliverable/img/list_available_songs.png" alt="Workflow for listing available songs" width="400">

## Audio Fingerprinting Pipeline

1. **Audio Acquisition:** Retrieve audio either from a user recording/upload or via `youtube-dl` during batch crawling.
2. **Format Normalization:** Standardize the audio format using FFmpeg.
3. **Spectrogram Generation:** Convert the normalized audio into a time-frequency spectrogram.
4. **Feature Extraction & Fingerprinting:**
   - Downsample and filter the spectrogram to music-relevant frequency bands to reduce storage size and improve the signal-to-noise ratio.
   - Extract constellation points (local spectral peaks) and hash them into a compact acoustic fingerprint.
5. **Storage & Matching:** Persist the fingerprint with track metadata (title, artist, YouTube link) in Cloud SQL for similarity matching.

## Reliability Targets

### SLA (Service Level Agreement)

| Component | SLA Target | Notes |
| :--- | :--- | :--- |
| Web User Interface (App Engine) | 99.9% availability / month | Aligned with App Engine SLA |
| Matching Function (Cloud Functions) | 99.9% availability / month | Critical path for user requests |
| Database (Cloud SQL) | 99.95% availability / month | Aligned with Cloud SQL SLA |
| Crawler Service (Cloud Run) | 99.5% availability / month | Non-user-facing batch workload |

### SLO (Service Level Objective)

| Service Metric | SLO Target | Measurement Interval |
| :--- | :--- | :--- |
| User request success rate (HTTP 2xx) | >= 99% | 30 days |
| Song matching response time (upload to result) | <= 3 seconds | 95% of requests over 30 days |
| New songs crawled and fingerprinted | >= 90% success within 10 minutes | Measured daily |

### SLI (Service Level Indicator)

| Indicator | Measurement Method |
| :--- | :--- |
| Availability of Web UI | % of successful HTTP responses (200 OK) from Load Balancer |
| Matching response latency | Average and percentile response time from function logs |
| Database availability | Connection success rate from application |
| Crawler success rate | % of crawl tasks completed without error |
| Matching accuracy | User feedback at the end of the recognition process |

## Team

- [Łukasz Lepianka](https://github.com/Luki308)
- [Mateusz Nizwantowski](https://github.com/nizwant)
- [Marta Szuwarska](https://github.com/szuvarska)
