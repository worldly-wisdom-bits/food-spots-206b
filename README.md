# Berkeley Food Spots: Sentiment Analysis and a Graph-Based Recommender

Final project for INFO 206B (UC Berkeley, Fall 2026). Extends my INFO 202 project, [Berkeley Food Spots](https://worldly-wisdom-bits.github.io/food-spot-reviews/).

The notebook adds dictionary-based sentiment analysis (AFINN-111 plus slang fixes) and a recommender built on a reviewer co-recommendation graph with breadth-first search, plus a city > venue type > spot tree. It reuses the 202 dataset; see section 5A of the notebook for exactly what is shared with and separate from the 202 project.

## Files
- `final_ryap.ipynb`: the project notebook (outputs included)
- `Bay_Area_Food_Spots-coded.xlsx`: the 202 dataset (364 comments, 245 spots)
- `AFINN-111.txt`: AFINN-111 sentiment word list (Nielsen, 2011)

## Run it
```
pip install pandas openpyxl matplotlib jupyter
jupyter notebook final_ryap.ipynb   # Run > Restart Kernel and Run All
```
Keep the three files in the same folder.
