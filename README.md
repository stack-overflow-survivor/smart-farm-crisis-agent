---
title: Smart Farm Crisis Response Agent
emoji: 🌾
colorFrom: green
colorTo: green
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: AI farm crisis detection for drought frost flooding
python_version: "3.10"
---

# Smart Farm Crisis Agent

Monitors weather and soil sensors to detect farm crises and alert farmers and crop buyers.

**Status:** Working prototype | **Stack:** Python, Gradio, OpenAI | **Run:** `python app.py`

[What It Does](#what-it-does) · [Crisis Thresholds](#crisis-thresholds) · [Project Structure](#project-structure)

## What It Does

* **Weather inputs**: Uses city, temperature, humidity, and wind values for live analysis.
* **Soil inputs**: Uses soil moisture, soil temperature, and soil pH values from sensor readings.
* **Crisis detection**: Checks drought, frost, heat stress, flooding, and storm conditions.
* **Alert drafting**: Prepares farmer and crop buyer messages for the detected severity.

## Crisis Thresholds

* **Drought**: Soil moisture below 20 percent and humidity below 30 percent.
* **Frost**: Temperature below 2 degrees Celsius or soil temperature below 1 degree Celsius.
* **Heat stress**: Temperature above 38 degrees Celsius.
* **Flooding risk**: Soil moisture above 85 percent.
* **Storm risk**: Wind speed above 15 meters per second.

## Project Structure

```text
smart-farm-crisis-agent/
  app.py
  requirements.txt
  README.md
```

## Setup Notes

Install the packages in `requirements.txt`, set API keys in the environment or Space secrets, then run `python app.py`.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
