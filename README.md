# SilentSpeak
Empowering the D/deaf and Hard of Hearing (HoH) community through data-driven technology insights.

🚀 Project Overview
SilentSpeak is an open-source, non-commercial research tool designed to support the D/deaf and mute community. Navigating the rapidly evolving world of assistive AI (speech-to-text, haptic feedback, etc.) can be overwhelming. This project analyzes public discussions from community-led spaces on Reddit to consolidate real-world user feedback into a centralized, easy-to-read resource.

🎯 The Problem
Valuable feedback about assistive tools is often buried in thousands of Reddit comments. For a person looking for a reliable communication app, searching through years of posts is time-consuming.

💡 The Solution
SilentSpeak uses a read-only integration with the Reddit API to:

Identify specific assistive technologies being discussed in subreddits like r/deaf and r/asl.

Consolidate user-reported pros and cons (e.g., "App X has low latency," "App Y struggles with background noise").

Synthesize these insights into a free resource to help users make informed decisions about their communication tools.

🛠 Technical Approach
Read-Only: This tool does not post, comment, or interact with users. It respects the "lurker" nature of research.

Privacy First: No personal user data is stored or tracked. The focus is strictly on the tools and technologies mentioned.

Non-Commercial: This project is built by an independent developer for social impact. It is not used to train commercial LLMs or for-profit products.

📂 Repository Structure
/scripts: Python scripts for data collection via PRAW (Reddit API).

/analysis: Logic for categorizing technology-related feedback.

/data: Aggregated, anonymized insights (no PII).

⚖️ Ethics & Compliance
SilentSpeak is built in strict adherence to Reddit’s Data API Terms.

No Automation: No automated voting or posting.

No Commercial Training: Data is used for sentiment summary, not for training proprietary AI models.

Public Good: The final output is intended to be a free community resource.
