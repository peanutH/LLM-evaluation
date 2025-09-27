# LLM-Human Evaluation

## Project Structure

```
├── data/
│   ├── movielens/
│   │   ├── human_annotations.csv        # Human movie ratings
│   │   ├── llm_ratings_gpt-4o-mini.csv  # LLM movie ratings
│   │   ├── u.data                       # MovieLens dataset
│   │   └── u.item                       # Movie metadata
│   └── politifact/
│       ├── llm_ratings_truth_s*.csv     # LLM truthfulness ratings
│       └── reliability_matrix_s*.csv    # Human annotator data
├── llm_prompts/
│   ├── movielen.txt                     # Movie rating prompt for LLM annotation
│   └── politifact.txt                   # Fact-checking prompt for LLM annotation
└── notebooks/
    └── filtering_movielen.ipynb     # Dataset filtering code with movielens as an example
```

## Datasets

### MovieLens
- Human ratings for movies (1-5 scale)
- LLM ratings for 1,683 movies
- Task: Rate based on story, acting, enjoyment

### PolitiFact
- Statement truthfulness ratings
- Multiple rating scales (3-point and 6-point)
- Task: Assess truthfulness and accuracy

