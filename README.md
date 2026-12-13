# Movie-Recommendation-System
Movie Recommendation System using Content-Based Filtering and Cosine Similarity
# Movie Recommendation System

## Project Overview
This project recommends movies similar to a movie selected by the user using content-based filtering and cosine similarity.

## Dataset
MovieLens ml-latest-small dataset from GroupLens Research.

Dataset website: https://grouplens.org/datasets/movielens/latest/

The dataset is provided for research and educational use. Refer to the dataset README and GroupLens terms for its usage and licence information.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Recommendation Techniques
1. Content-Based Filtering
2. Cosine Similarity
3. Popularity-Based Recommendation

## Project Steps
1. Load movies and ratings datasets.
2. Convert movie genres into numerical vectors.
3. Calculate cosine similarity.
4. Create a function to recommend five similar movies.
5. Handle unavailable movie titles.
6. Build popularity-based recommendations using average ratings and a minimum rating count.
7. Test recommendations using three movies.
8. Explain the cold-start problem.

## Example Tests
- Toy Story (1995)
- Jumanji (1995)
- The Matrix (1999)

See the notebook for the actual recommendation outputs.

## Conclusion
This project demonstrates how recommendation systems can help users discover movies based on genre similarity and popularity.

## Author
VirtualWorks AI/ML Internship – Task 4
