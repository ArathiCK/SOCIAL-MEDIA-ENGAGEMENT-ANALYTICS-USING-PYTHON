# SOCIAL-MEDIA-ENGAGEMENT-ANALYTICS-USING-PYTHON

## Project Overview

This project analyses social media engagement data to understand content performance, audience behaviour and engagement patterns. Using Python, the dataset is cleaned, explored, transformed, summarized statistically and visualized to generate insights from likes, comments, shares, impressions, watch time and other user and post attributes.

The project was completed as a Python for Data Analysis module-end assignment.

## Project Files

```text
Social-Media-Engagement-Analytics/
│
├── Social Media Engagement Analytics.ipynb
├── social_media_engagement_5000.csv
├── SOCIAL MEDIA ENGAGEMENT ANALYTICS USING PYTHON.docx
└── README.md
```

| File | Description |
|---|---|
| `Social Media Engagement Analytics.ipynb` | Jupyter Notebook containing the Python code, analysis and visualizations. |
| `social_media_engagement_5000.csv` | Original dataset used for the analysis. |
| `SOCIAL MEDIA ENGAGEMENT ANALYTICS USING PYTHON.docx` | Brief project summary and key findings. |
| `README.md` | Project overview, workflow, tools and results. |

## Dataset Description

The dataset contains **5,000 records and 19 original columns**. It includes information about users, posts and engagement metrics.

Key fields include:

- **User information:** `user_id`, `age`, `gender`, `country`, `follower_count`, `is_verified`
- **Post information:** `post_id`, `post_type`, `post_category`, `posted_at`, `hashtags`
- **Engagement metrics:** `likes`, `comments`, `shares`, `watch_time_sec`, `impression_count`, `engagement_rate`
- **Other information:** `device_type`, `sentiment`

A derived `hashtag_count` feature was added during data cleaning,
