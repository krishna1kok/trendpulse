# TrendPulse – What's Actually Trending Right Now

This project is a 4‑step data pipeline built for the Masai assessment.  
It fetches trending stories from the Hacker News API, cleans and analyzes the data, and then creates visualizations.

## Project Structure

- `task1_fetch_json.py`  
  Fetches top stories from the Hacker News API, assigns each story to a category using title keywords, and saves the result as JSON in the `data/` folder:
  - Output: `data/trends_YYYYMMDD.json`

- `task2_data_processing.py`  
  Loads the JSON from Task 1 using Pandas, cleans the data, and saves a tidy CSV:
  - Removes duplicate `post_id` rows  
  - Drops rows with missing `post_id`, `title`, or `score`  
  - Converts `score` and `num_comments` to integers  
  - Filters out stories with `score < 5`  
  - Strips extra whitespace from `title`  
  - Output: `data/trends_clean.csv`

- `task3_analysis.py`  
  Uses Pandas and NumPy to explore the cleaned data and add derived columns:
  - Computes mean, median, and standard deviation of `score`  
  - Finds highest and lowest score  
  - Finds the category with the most stories  
  - Finds the story with the most comments  
  - Adds:
    - `engagement = num_comments / (score + 1)`
    - `is_popular = True` if `score` is greater than the average score, else `False`  
  - Output: `data/trends_analysed.csv`

- `task4_visualization.py`  
  Uses Matplotlib to build charts from the analyzed CSV:
  - Chart 1: Top 10 stories by score (horizontal bar chart)  
    - `outputs/chart1_top_stories.png`
  - Chart 2: Stories per category (bar chart)  
    - `outputs/chart2_categories.png`
  - Chart 3: Score vs comments (scatter plot colored by `is_popular`)  
    - `outputs/chart3_scatter.png`
  - Dashboard: All three charts combined into one figure  
    - `outputs/dashboard.png`

## How to Run

Run the tasks in order from the project root:

```bash
python task1_fetch_json.py
python task2_data_processing.py
python task3_analysis.py
python task4_visualization.py
```

Each script uses the output of the previous step, writing files into `data/` and `outputs/` as described above.