[Espn Video Downloader](https://apify.com/easyapi/espn-video-downloader?fpr=data)

## 🎯 Features

- 📥 Downloads videos from ESPN website
- 🎬 Supports multiple video qualities (360p, 720p)
- 📊 Extracts comprehensive video metadata
- ⚡ Fast and efficient processing
- 🔄 Handles multiple URLs in batch
- 💾 Structured JSON output for each video

## 📋 Use Cases

- Sports content aggregation
- Video content analysis
- Sports highlights collection
- Research and archival purposes
- Content curation

## 🔍 Output Format

The actor provides detailed information for each video, including:

- Video title
- Source platform
- Thumbnail URL
- Video duration
- Available quality options
- Direct download URLs
- Video type and format

## 💡 Tips

- Provide valid ESPN video URLs
- For best results, use direct video page links
- Respect ESPN's terms of service and content usage rights
- Allow sufficient run time for processing multiple URLs

### Input Example

A full explanation of an input example in JSON.

```
{
    "links": [
        "https://www.espn.in/video/clip/_/id/40510754"
    ]
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "url": "https://www.espn.in/video/clip/_/id/40510754",
        "result": {
            "title": "Gomez: Brazil-Uruguay one of worst matches of 2024 Copa América - ESPN Video",
            "source": "espn",
            "thumbnail": "https://media.video-cdn.espn.com/motion/2024/0706/dm_240706_Uruguay_Brazil_analysis/dm_240706_Uruguay_Brazil_analysis.jpg",
            "duration": 75,
            "medias": [
                {
                    "url": "https://media.video-cdn.espn.com/motion/2024/0706/dm_240706_Uruguay_Brazil_analysis/dm_240706_Uruguay_Brazil_analysis_360p30_1464k.mp4",
                    "quality": "360p",
                    "extension": "mp4",
                    "type": "video"
                },
                {
                    "url": "https://media.video-cdn.espn.com/motion/2024/0706/dm_240706_Uruguay_Brazil_analysis/dm_240706_Uruguay_Brazil_analysis_720p30_2896k.mp4",
                    "quality": "720p",
                    "extension": "mp4",
                    "type": "video"
                }
            ],
            "type": "multiple",
            "error": false,
            "time_end": 38
        }
    }
]
```

## Related Actors

- 🎥 [All-in-One Media Downloader](https://apify.com/easyapi/all-in-one-media-downloader) - Download videos and media from multiple platforms including TikTok, Instagram, YouTube, and more
- 🎥 [YouTube Video and MP3 Downloader](https://apify.com/easyapi/youtube-video-and-mp3-downloader) - Download high-quality videos and audio from YouTube with batch processing capabilities
- 🎥 [DailyMotion Video Downloader](https://apify.com/easyapi/dailymotion-video-downloader) - Extract and download videos from DailyMotion with comprehensive metadata
- 🎥 [Vimeo Video Downloader](https://apify.com/easyapi/vimeo-video-downloader) - Download Vimeo videos in multiple quality options with detailed metadata
- 🎥 [Reddit Media Downloader](https://apify.com/easyapi/reddit-media-downloader) - Download high-quality videos, GIFs, and images from Reddit posts
- 🎥 [TikTok Video Downloader](https://apify.com/easyapi/tiktok-video-downloader) - Download TikTok videos without watermarks in original quality
- 🎥 [Facebook Video Download](https://apify.com/easyapi/facebook-video-download) - Download Facebook videos in high quality including HD, 1080p, 2K, and 4K resolutions
- 🎥 [Instagram Videos Downloader](https://apify.com/easyapi/instagram-videos-downloader) - Download videos from Instagram posts, reels, and stories
- 📺 [YouTube Video Data Scraper](https://apify.com/easyapi/youtube-video-data-scraper) - Extract comprehensive metadata from YouTube videos
- 📊 [YouTube Video Statistics Scraper](https://apify.com/easyapi/youtube-video-statistics-scraper) - Get detailed statistics and metadata for YouTube videos
- 🎥 [YouTube Live Stream Scraper](https://apify.com/easyapi/youtube-live-stream-scraper) - Scrape YouTube live streams and upcoming events with detailed information
- 🏏 [FanCode Live Sports Streams Scraper](https://apify.com/easyapi/fancode-live-sports-streams-scraper) - Extract live sports streaming data with HLS stream URLs
- 🎥 [Streamable Video Downloader](https://apify.com/easyapi/streamable-video-downloader) - Extract and download videos from Streamable.com with high quality
- 🎥 [Twitter/X Video Downloader](https://apify.com/easyapi/twitter-x-video-downloader) - Download high-quality videos from Twitter/X platform
- 🎥 [TED Talk Video Downloader](https://apify.com/easyapi/ted-talk-video-downloader) - Download TED talk videos and audio in multiple quality options