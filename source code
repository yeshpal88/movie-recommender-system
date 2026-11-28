import pickle
import streamlit as st
import requests


# -------------------- FETCH MOVIE POSTER --------------------

def fetch_poster(movie_id):

    url = f"https://api.themoviedb.org/3/movie/{movie_id}"

    params = {
        "api_key": "ec386f561fcb6a40cecf857f64da626f",
        "language": "en-US"
    }

    try:
        response = requests.get(url, params=params, timeout=10)
        response.raise_for_status()

        data = response.json()

        poster_path = data.get('poster_path')

        if poster_path:
            return "https://image.tmdb.org/t/p/w500/" + poster_path

        return None

    except requests.exceptions.RequestException:
        return None


# -------------------- RECOMMEND MOVIES --------------------

def recommend(movie):

    movie_index = movies[movies['title'] == movie].index[0]

    distances = similarity[movie_index]

    movies_list = sorted(
        list(enumerate(distances)),
        reverse=True,
        key=lambda x: x[1]
    )[1:6]

    recommended_movie_names = []
    recommended_movie_posters = []

    for i in movies_list:

        movie_id = movies.iloc[i[0]].movie_id

        movie_name = movies.iloc[i[0]].title

        poster = fetch_poster(movie_id)

        recommended_movie_names.append(movie_name)

        recommended_movie_posters.append(poster)

    return recommended_movie_names, recommended_movie_posters


# -------------------- LOAD DATA --------------------


movies = pickle.load(open('movies.pkl', 'rb'))
similarity = pickle.load(open('similarity.pkl', 'rb'))

# -------------------- STREAMLIT UI --------------------

st.title("🎬 Movie Recommender System")

movie_list = movies['title'].values

selected_movie = st.selectbox(
    "Select a movie:",
    movie_list
)


# -------------------- DISPLAY RECOMMENDATIONS --------------------

if st.button("Show Recommendation"):

    recommended_movie_names, recommended_movie_posters = recommend(selected_movie)

    cols = st.columns(5)

    for i in range(5):

        with cols[i]:

            st.text(recommended_movie_names[i])

            if recommended_movie_posters[i] is not None:

                st.image(recommended_movie_posters[i])

            else:

                st.write("Poster unavailable")
