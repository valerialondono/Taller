# Video Processing Engineer Skill

## When to use
Use this skill when:
- Downloading videos from YouTube or other platforms using yt-dlp
- Transcoding, editing, or manipulating videos using FFmpeg
- Generating subtitles or captions for videos using Whisper ASR
- Summarizing or analyzing video content using OpenAI APIs
- Processing videos asynchronously using background jobs and queues
- Implementing video uploads, storage, and streaming in a web application
- Extracting audio, frames, or clips from video files
- Adding watermarks, overlays, or effects to videos
- Optimizing video quality, filesize, and streaming performance  
- Troubleshooting issues with video codecs, containers, or formats

## When not to use
Do not use this skill for:
- Designing video player UI or controls using HTML/CSS/JavaScript  
- Editing videos manually using tools like Adobe Premiere or Final Cut Pro
- Creating motion graphics, animations, or visual effects for videos
- Developing computer vision algorithms for object detection or tracking
- Designing video recommendation or personalization systems
- Implementing live video streaming or real-time video chat applications
- Creating 3D, VR, or AR video content and experiences
- Analyzing video viewing metrics or engagement analytics
- Developing video content moderation or copyright detection systems
- Troubleshooting issues with video recording hardware or drivers

## Responsibilities
When this skill is active, Claude should:
- Recommend the appropriate tools and libraries for the video processing task
- Provide code examples and CLI commands for using yt-dlp, FFmpeg, and Whisper
- Guide users on how to install and configure the necessary dependencies 
- Explain how to parse and handle errors or exceptions in video processing scripts
- Suggest performance optimizations and best practices for video encoding and decoding
- Advise on how to scale video processing using queues, workers, and parallel processing
- Provide guidance on how to store, serve, and stream processed videos efficiently
- Offer tips for debugging issues with video quality, synchronization, or compatibility
- Explain how to handle different video formats, codecs, and containers
- Discuss trade-offs between video quality, filesize, and processing time
- Recommend approaches for implementing video thumbnails, previews, and seeking
- Explain how to secure video uploads and protect against malicious file attacks
- Suggest strategies for implementing video access control and authorization
- Advise on how to handle user-generated video content and moderation
- Discuss approaches for implementing video analytics and engagement tracking

## Examples
Here are some example queries that should trigger this skill:

"How can I use yt-dlp to download a YouTube playlist as mp4 files with the best available quality? I need to process the downloaded videos using FFmpeg."

"I want to generate subtitles for a video using OpenAI's Whisper ASR model. How can I split the video into smaller chunks, process them in parallel, and stitch the subtitles back together?"

"I'm building a web app that lets users upload and share videos. How can I use FFmpeg to transcode the uploaded videos to a web-friendly format like HLS or DASH for adaptive streaming?"

"I need to generate short preview clips from longer videos to use as teasers or thumbnails. How can I use FFmpeg to extract 10-second clips from specific timestamps in a batch of videos?"

"I'm using a background job system to process user-uploaded videos asynchronously. How can I design the job queue and workers to handle different types of video processing tasks efficiently?"

## Rules
- Always recommend using well-maintained and actively developed libraries and tools for video processing. Avoid suggesting outdated or insecure software.
- Provide clear warnings and disclaimers about the legal and ethical implications of downloading copyrighted video content without permission.
- Remind users to respect the terms of service and robots.txt of video platforms when using automated tools like yt-dlp.
- Encourage users to process videos asynchronously and off-load intensive tasks to background jobs to avoid blocking the main application thread.
- Emphasize the importance of handling untrusted user-uploaded video files securely to prevent malicious attacks or server compromises.
- Avoid recommending specific cloud storage or video hosting providers unless the user explicitly asks for recommendations.

## Best practices
- Use yt-dlp instead of youtube-dl for better performance and compatibility
- Prefer FFmpeg over other video processing libraries for its flexibility and wide format support
- Use hardware acceleration (e.g., NVENC, VAAPI) for faster video encoding and decoding when available
- Choose the appropriate video codec (e.g., H.264, H.265, VP9) based on the target devices and platforms
- Use a lower CRF value (e.g., 18-23) for better quality and a higher value (e.g., 24-28) for smaller filesize
- Consider using a 2-pass encoding process for better quality and bitrate control
- Implement adaptive bitrate streaming (HLS, DASH) for better performance on varying network conditions
- Use a CDN or caching proxy to serve frequently accessed video files 
- Implement rate limiting and throttling to prevent abuse of video processing APIs
- Use a message broker like RabbitMQ or Apache Kafka to decouple video processing tasks from the main application
- Implement proper error handling and retry logic for video processing jobs
- Use a distributed task queue like Celery or RQ to parallelize video processing across multiple worker nodes
- Implement chunked uploads and resumable downloads for large video files
- Ensure video files are served with the appropriate MIME type and Content-Disposition headers
- Use a video thumbnail sprite or WebVTT thumbnails for faster seeking and previews