# Batch Item Classifier using Claude API

Classify any list of items using Claude API. Reads a CSV, visits each website for context, and returns a structured JSON with priority scores and custom criteria.

## Use cases

- Classify leads by business opportunity
- Score job candidates by profile match
- Filter products by market fit
- Prioritize any list with custom criteria

## Setup

```bash
pip install anthropic requests beautifulsoup4
export ANTHROPIC_API_KEY=your_key_here
```

## Usage

```bash
# Classify all items in items.csv
python batch_classifier.py

# Test with 10 items
python batch_classifier.py --limit 10

# Custom input/output files
python batch_classifier.py --input my_list.csv --output results.json
```

## Input format

A CSV file with at minimum these columns:

```csv
name,website
Acme Legal Services,https://acmelegal.com
Green Tech Solutions,https://greentechsolutions.io
```

Any additional columns are passed to Claude as extra context.

## Output format

```json
[
  {
    "name": "Acme Legal Services",
    "website": "https://acmelegal.com",
    "main_product": "Legal consulting for small businesses",
    "target_customer": "SMBs needing contract review",
    "gap_or_opportunity": "No online booking — clients must call to schedule",
    "can_afford_premium": "yes",
    "affordability_signals": "Clean website, visible pricing, 50+ Google reviews",
    "priority": "high",
    "notes": ""
  }
]
```

## Customizing the criteria

Edit `CLASSIFICATION_CRITERIA` in `batch_classifier.py` to match your use case:

```python
CLASSIFICATION_CRITERIA = """
1. What is the main product or service?
2. Who is their target customer?
3. What is the biggest gap or opportunity?
4. Can they afford a premium solution?
"""
```

## Model

Uses `claude-haiku-4-5` by default — fast and cost-effective for batch processing.
Change to `claude-sonnet-4-6` in the code for deeper analysis.
