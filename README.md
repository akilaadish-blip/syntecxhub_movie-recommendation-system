🎬 CineMatch — Movie Recommendation System

CineMatch is a modern movie recommendation web application that demonstrates both Content-Based Filtering and Collaborative Filtering techniques used in real-world recommendation systems.

The application features an interactive user interface, movie similarity recommendations, collaborative user preference matching, and exploratory dataset analysis (EDA) tools.

⸻

🚀 Features

🎯 Content-Based Recommendations

Recommend movies based on:

* Movie titles
* User moods or descriptions
* Genres
* Era preferences

Algorithm

* TF-IDF Vectorization
* Metadata Processing
    * Title
    * Genres
    * Overview
    * Keywords
* Cosine Similarity Matrix
* Top-N Similar Movie Retrieval

Example Inputs:

* Inception
* Mind-bending sci-fi thriller
* Feel-good romantic comedy
* Epic fantasy adventure

⸻

👥 Collaborative Filtering

Simulates user-based collaborative filtering by:

1. Allowing users to rate movies.
2. Building a user-preference profile.
3. Finding users with similar tastes.
4. Recommending movies liked by similar users.

Features

* Interactive star rating system
* User similarity matching
* Personalized recommendations
* Match percentage scoring

⸻

📊 Exploratory Data Analysis (EDA)

Provides insights into movie datasets.

Includes:

* Dataset statistics
* Genre distribution visualization
* Ratings distribution charts
* Natural language dataset querying

Example Questions:

* What are the highest-rated horror films?
* What metadata features are important for recommendation?
* How is the dataset distributed across genres?

⸻

🛠 Technologies Used

Frontend

* HTML5
* CSS3
* JavaScript (Vanilla JS)

UI Design

* Responsive Layout
* Modern Dark Theme
* Gradient Styling
* Animated Components
* Interactive Charts

AI Integration

* Claude Sonnet Model
* Anthropic Messages API

Recommendation Techniques

Content-Based Filtering

* TF-IDF Vectorization
* Feature Engineering
* Cosine Similarity

Collaborative Filtering

* User-Item Matrix
* User Similarity Matching
* Nearest Neighbors Approach

⸻

📂 Project Structure

CineMatch/
│
├── index.html
├── README.md
│
├── UI Components
│   ├── Header
│   ├── Hero Section
│   ├── Content-Based Panel
│   ├── Collaborative Panel
│   └── EDA Panel
│
└── Recommendation Engine
    ├── Content Filtering
    ├── Collaborative Filtering
    └── Dataset Analysis

⸻

🎨 User Interface Sections

Header

* CineMatch branding
* Sticky navigation bar

Hero Section

* Application introduction
* Tab navigation

Content-Based Tab

* Movie search
* Mood-based recommendations
* Genre filtering
* Era filtering

Collaborative Tab

* Movie ratings
* Similar user discovery
* Recommendation generation

EDA Tab

* Dataset statistics
* Interactive charts
* Dataset Q&A system

⸻

📈 Dataset Information

Designed around datasets similar to:

* TMDB Movies Dataset
* MovieLens Dataset

Example Scale:

Metric	Value
Movies	45K+
Ratings	26M+
Users	270K+
Avg Rating	3.5/5

⸻

⚙️ Installation

Clone Repository

git clone https://github.com/yourusername/cinematch.git

Open Project

Simply open:

index.html

in any modern browser.

No build tools required.

⸻

🔑 API Configuration

The application uses the Anthropic Messages API.

Replace the API integration section with your own API credentials and secure backend implementation.

Example endpoint:

https://api.anthropic.com/v1/messages

⚠️ Never expose API keys directly in frontend code for production deployments.

⸻

📱 Responsive Design

Supported Devices:

* Desktop
* Laptop
* Tablet
* Mobile Phones

Features:

* Flexible layouts
* Mobile-friendly navigation
* Adaptive movie grids

⸻

🔮 Future Improvements

* Real TMDB API integration
* Movie posters and trailers
* User authentication
* Watchlists
* Hybrid recommendation engine
* Matrix factorization models
* Deep learning recommendations
* Recommendation explanation engine
* Search history tracking

⸻

📚 Learning Outcomes

This project demonstrates:

* Recommendation System Fundamentals
* Content-Based Filtering
* Collaborative Filtering
* Cosine Similarity
* TF-IDF Vectorization
* Exploratory Data Analysis
* Frontend Development
* API Integration

⸻

👨‍💻 Author

Developed as a Machine Learning and Recommendation Systems project to demonstrate modern recommendation techniques and interactive user experience design.

⸻

📄 License

This project is available for educational and academic purposes.

Feel free to modify, improve, and extend the system for learning and research.