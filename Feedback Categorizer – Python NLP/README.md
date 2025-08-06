# Feedback Categorizer – Python NLP

A lightweight Python script to categorize unstructured user feedback into meaningful tags using rule-based keyword matching.

## How It Works
- Load feedback data from a CSV
- Match each feedback entry to a category using keyword rules
- Save the categorized data

## File Structure
- `data/feedback_sample.csv`: Input feedback data
- `rules/tagging_rules.json`: Rule definitions
- `output/tagged_feedback.csv`: Output with assigned categories
- `feedback_categorizer.py`: Main script
- `utils.py`: Rule processing logic

## Run the Script
```bash
pip install -r requirements.txt
python feedback_categorizer.py
