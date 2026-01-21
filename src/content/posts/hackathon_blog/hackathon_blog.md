---
title: "From Data to Style Insights"
published: 2025-08-11
description: How we built a Fashion Trend Prediction Model and won the 2nd place @ National Myntra Hackathon.
# image: ./netflix_image.png
tags: [Machine Learning, Prediction, Hackathon]
category: Machine Learning
draft: false
---

::github{repo="SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model"}


Fashion moves fast. What is trending today can be out of style tomorrow. At the **national Myntra Hackathon** hosted by **Myntra (now part of Walmart)**, I faced the challenge of helping users make smart fashion decisions in this constantly shifting world of style.

The problem was clear: *with millions of products and trends changing every day, users struggle to find what is currently in vogue.* I built a complete system to analyze fashion trends from social media images and predict which styles are gaining traction. This model earned **2nd place** in the competition and demonstrates how data science can power trend discovery in real-world retail scenarios.

> *This hackathon was one of the most intense and educational experiences of my journey as a data scientist. The challenge was open ended, with no single correct path, and it pushed me to combine computer vision, unsupervised learning, and deployment in a way I had not before.*

## What Problem I Tackled

Fast fashion has created a huge variety of styles and looks in the market. Users browsing ecommerce platforms like Myntra are overwhelmed by choices and lack clear signals about what is trending right now. The typical recommendation systems focus on past behavior or popularity within the platform, but they do not directly capture real-world, *emergent trends* driven by social influence.

My idea was to build a system that predicts *fashion trendiness* using images from outside the platform — specifically, social media — and map those trends back to products on the marketplace so that users can filter and discover trending items.

This system serves *as a personal stylist for each user*, helping them filter products based on what is gaining popularity right now. (Source: [github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model](https://github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model))

## The Hackathon Journey

The Myntra Hackathon required teams to address *trendiness* — identifying what styles are current and forecasting what users will want next. I spent the first day mapping out what data I needed and how to collect it.

I started with two main questions:

1. **How can I gather trend signals from outside the platform?**  
2. **How can these signals be translated into product attributes users care about?**

I quickly decided that *social media images* from popular fashion influencers contained the richest real-time signals of what people are excited about. Instagram, in particular, exposes fashion trends organically: influencers showcase looks that millions engage with every day.

## Data Collection: Scraping Instagram

To get a dataset of fashion images that reflects popular and trending styles, I built an automated scraper that pulls posts from Instagram influencer feeds.

The scraper algorithm leverages Instagram’s popularity ordering so that most popular posts appear first. This ensures that the images reflect styles users are actually engaging with.

The output of this step is a set of:

- Profile handles
- Post timestamps
- Downloaded images ready for analysis

These images form the core dataset used in the rest of the pipeline. (Source: [github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model](https://github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model))

## Removing Noise: Semantic Segmentation

Raw social media images contain backgrounds, multiple people, and visual clutter. To focus on the actual clothing items, I applied *semantic segmentation*.

Using a **Mask-RCNN model**, pretrained on a general image dataset and fine-tuned on fashion data:

- Each image is processed so that only the clothing region is retained
- Backgrounds, scenery, and irrelevant elements are removed
- The segmentation output yields clean garment crops

This reduces noise and improves all downstream prediction tasks. (Source: [github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model](https://github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model))

## Attribute Detection: What Are These Clothes?

Once garments are isolated, I built an *attribute recognition model* to extract structured information from each segmented item.

This model:

- Uses an **encoder-decoder architecture**  
- The encoder is based on a convolutional backbone (like InceptionV3)  
- The decoder predicts features such as garment category and style attributes  
- K-Means clustering is used to detect dominant colors  

This results in outputs such as:

- Clothing type (shirt, pants, jacket, etc.)  
- Patterns (stripes, solids, florals)  
- Dominant color clusters  

These attributes are what users *care about* when browsing products.

This intermediate representation is essential because raw image embeddings are too abstract for product filtering directly.

## Predicting Trendiness

With structured attributes extracted from social media content, I could now analyze which attributes are *increasing in frequency over time*. Since user engagement on social media reflects trend momentum, the system computes:

- Frequency of attributes over time  
- Dominant colors trending in recent weeks  
- Patterns that are rising versus plateauing  

This is done with time-based aggregation of attributes and precomputed trend scores that quantify the degree of rise or fall in popularity.

## Deployment: From Model to Web Service

A hackathon submission must be *usable and demonstrable*, not just experimental.

I wrapped the entire trend prediction pipeline into a **Flask web service** that accepts:

1. An uploaded image or user query  
2. Returns predicted trend attributes and trend scores  

On the frontend side, users could:

- Filter products by trending attributes  
- Explore trending styles on the platform  
- See real time trend heat maps derived from outside social media  

This productized interface was crucial to earning a top prize at the hackathon, because the solution was not only technically strong but also *immediately usable*.

## Technologies Used

My project combined several key tools and frameworks:

- **Python** for data engineering and modeling  
- **Jupyter Notebooks** for rapid experimentation  
- **OpenCV** for image preprocessing  
- **Mask-RCNN** for semantic segmentation  
- **Flask** for deployment  
- **SQL** for storing features and metadata  

By integrating these components into a cohesive pipeline, the system translated raw social media images into structured trend signals that power product filters on an ecommerce platform. (Source: [github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model](https://github.com/SanyaCodes/Fashion-Trend-Analysis-and-Prediction-Model))

> *Winning 2nd place at the national Myntra Hackathon validated both my technical choices and the real-world relevance of the solution.*  

This project taught me how to combine machine learning with product thinking under tight deadlines. I had to balance accuracy, usability, and performance in a way that mirrors real product development.

## Final Thoughts

Trend prediction is not just about modelling the past. It’s about anticipating what users will demand tomorrow. By leveraging *external signals* like social media, and translating them into structured product attributes, my model bridges the gap between *user desire* and *ecommerce discovery*.

This project showcases that with the right pipeline, fashion retail platforms can deliver personalized, trending experiences that users love.