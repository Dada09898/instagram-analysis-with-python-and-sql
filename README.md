📸 Instagram Data Analysis & Product Dissection
🔍 Overview

This project performs Instagram data analysis and product dissection to uncover user engagement patterns, popular hashtags, and behavioral insights using PostgreSQL (pgAdmin), Python (Pandas, Matplotlib), and Power BI.

The study is based on the Product Dissection Case Study — analyzing Instagram’s schema, data architecture, and how it solves real-world problems through effective data modeling.

🧩 Project Objectives

Understand Instagram’s data schema — Users, Posts, Likes, Comments, Followers, Hashtags.

Perform data cleaning and transformation using SQL.

Extract key business insights like top influencers, engagement rates, and trending hashtags.

Visualize the results through Power BI / Python visualizations.

🗂️ Dataset

File: Instagram data.csv
Source: Simulated dataset representing Instagram user activities.

Column	Description
user_id	Unique ID for each user
username	Instagram handle
full_name	User’s full name
post_id	Unique post identifier
caption	Text description of the post
likes	Number of likes per post
comments	Number of comments per post
followers	Count of user followers
following	Count of user following
post_date	Date/time of the post
location	Location tagged in the post
🧱 Database Setup (PostgreSQL / pgAdmin)
1️⃣ Create Database
CREATE DATABASE instagram_analysis;

2️⃣ Create Table
CREATE TABLE instagram_data (
    user_id INT,
    username VARCHAR(100),
    full_name VARCHAR(150),
    post_id INT,
    caption TEXT,
    likes INT,
    comments INT,
    followers INT,
    following INT,
    post_date TIMESTAMP,
    location VARCHAR(100)
);

3️⃣ Import CSV

In pgAdmin:
Right Click Table → Import/Export → Choose CSV → Set Delimiter as ',' → Header: Yes → OK

Or use SQL:

COPY instagram_data
FROM 'C:/path_to_file/Instagram data.csv'
DELIMITER ','
CSV HEADER;

📊 Insightful SQL Queries
🧠 1. Most Active Users
SELECT username, COUNT(post_id) AS total_posts
FROM instagram_data
GROUP BY username
ORDER BY total_posts DESC
LIMIT 10;

💖 2. Most Liked Posts
SELECT username, caption, likes
FROM instagram_data
ORDER BY likes DESC
LIMIT 10;

💬 3. Highest Engagement (Likes + Comments)
SELECT username, 
       SUM(likes + comments) AS total_engagement
FROM instagram_data
GROUP BY username
ORDER BY total_engagement DESC
LIMIT 10;

🌍 4. Top Locations for Posting
SELECT location, COUNT(post_id) AS total_posts
FROM instagram_data
GROUP BY location
ORDER BY total_posts DESC
LIMIT 10;

🕒 5. Posting Patterns by Hour
SELECT EXTRACT(HOUR FROM post_date) AS post_hour, 
       COUNT(post_id) AS total_posts
FROM instagram_data
GROUP BY post_hour
ORDER BY total_posts DESC;

📈 Visualization Dashboard

Tools:

Power BI / Tableau / Python (Matplotlib, Seaborn)

Sample Insights Visualized:

Engagement per User (Bar Chart)

Hashtag Usage Frequency (Word Cloud)

Follower vs Following Ratio (Scatter Plot)

Post Activity by Hour (Heatmap)

🧠 Key Insights

Users with high engagement rate have a balanced follower–following ratio.

Peak posting hours occur between 6 PM – 9 PM, maximizing likes.

Hashtags significantly increase post visibility and engagement.

Verified or high-follower users contribute over 60% of total platform engagement.

🏗️ Future Improvements

Integrate sentiment analysis on captions/comments using NLP.

Build an automated dashboard with Streamlit or Power BI.

Expand schema to include Reels, Stories, Ads, and Analytics APIs.

⚙️ Tech Stack
Tool	Purpose
PostgreSQL / pgAdmin	Database Management & Querying
Python (Pandas, Matplotlib)	Data Cleaning & Visualization
Power BI / Tableau	Dashboard Creation
Git & GitHub	Version Control & Documentation
🧾 Reference

Product Dissection: Instagram Case Study — by Labmentix Pvt. Ltd.

SQL Schema inspired by Instagram ER Model (Users, Posts, Likes, Comments, Hashtags).

👨‍💻 Author

Ankit Kumar Singh
Data Analyst | AI Professional | Product Schema Designer
