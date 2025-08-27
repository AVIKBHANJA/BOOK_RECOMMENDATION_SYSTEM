# Book Recommendation System

This project is a Book Recommendation System that utilizes datasets from Goodreads to analyze and recommend books based on user ratings, tags, and book metadata.

## Datasets

The following CSV files are included:

- **books.csv**: Contains metadata for each book, such as title, author, publication year, language, average rating, and image URLs.
- **ratings.csv**: Contains user ratings for books (not shown above, but typically includes user_id, book_id, rating).
- **tags.csv**: Contains tag IDs and their corresponding tag names.
- **book_tags.csv**: Maps books to tags using book_id and tag_id.

## Notebooks

- **BookRecommendation.ipynb**: Main Jupyter notebook for data exploration, analysis, and building the recommendation system.

## Usage

1. Open `BookRecommendation.ipynb` in Jupyter Notebook or VS Code.
2. Run the cells to load the data, perform exploratory data analysis, and experiment with recommendation algorithms.
3. Modify or extend the notebook to try different recommendation techniques (e.g., collaborative filtering, content-based filtering).

## Project Structure

```
├── books.csv
├── ratings.csv
├── tags.csv
├── book_tags.csv
├── BookRecommendation.ipynb
└── README.md
```

## Requirements

- Python 3.x
- pandas
- numpy
- (Optional) scikit-learn, matplotlib, seaborn, or other data science libraries

Install dependencies using pip:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

## Dataset

This project is for educational purposes only. Dataset sources: [Goodreads](https://www.goodreads.com/).
