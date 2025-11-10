Nexora AI Internship – Vibe Matcher Prototype
Developed by Mirza Athiyabbaig

Date: November 2025
Domain: Artificial Intelligence | Recommendation Systems | NLP

📘 Project Overview

Vibe Matcher is an AI-based fashion recommendation prototype developed as part of the Nexora Artificial Intelligence Internship Assignment.

The system intelligently matches a user’s vibe query (e.g., "energetic urban chic") with the most relevant fashion products by computing semantic similarity between the query and product descriptions.

Instead of keyword matching, this model uses sentence embeddings to understand contextual meaning — mimicking how humans interpret vibes, moods, and style intent.

🎯 Objective

To build a mini AI recommendation system that:

Accepts natural language vibe queries.

Generates vector embeddings for product descriptions.

Computes cosine similarity between the query and products.

Returns the top 3 vibe-based matches.

This demonstrates how AI and NLP can be used to enhance personalized recommendations in e-commerce.

⚙️ Key Features

✅ Mock fashion dataset (8–10 items) with product names, descriptions, and vibe tags.
✅ Local embeddings generated using Sentence Transformers (all-MiniLM-L6-v2).
✅ Query-to-item similarity via cosine similarity.
✅ Ranking of Top-3 products by vibe relevance.
✅ Latency measurement and evaluation visualization.
✅ Cleanly structured Jupyter/Colab notebook with markdown explanations.
✅ Reflection section with learnings and possible improvements.

🧩 Technology Stack
Component	Tool / Library
Language	Python 3
Framework	Jupyter / Google Colab
Embeddings	Sentence Transformers (all-MiniLM-L6-v2)
Similarity Metric	Cosine Similarity (Scikit-learn)
Data Handling	Pandas, NumPy
Visualization	Matplotlib
🚀 Setup & Usage Instructions

Clone the Repository

git clone https://github.com/<your-username>/vibe-matcher-nexora.git
cd vibe-matcher-nexora


Open in Jupyter or Google Colab

If running locally:

pip install -r requirements.txt
jupyter notebook


If using Colab:
Upload the notebook file (Vibe_Matcher_Nexora.ipynb) and run all cells.

Install Dependencies

pip install sentence-transformers scikit-learn pandas numpy matplotlib


Run the Notebook

The notebook will:

Load the dataset

Generate embeddings locally

Accept test queries

Display top-3 product matches and latency chart

🧬 Example Query Output
Query: "energetic urban chic"

Top Matches:
1. Sporty Sneakers (sporty) — Similarity: 0.842
2. Chic Handbag (chic) — Similarity: 0.781
3. Minimalist Blazer (minimal) — Similarity: 0.728

📊 Evaluation
Metric	Description
Similarity Threshold	Matches with similarity > 0.7 are considered good
Latency	Each query executes in under ~2 seconds
Result Accuracy	Consistent alignment between vibe intent and product description
💭 Reflection & Improvements

Learnings:

Learned to use text embeddings for semantic similarity.

Implemented cosine similarity-based ranking efficiently.

Understood performance trade-offs between API-based and local embeddings.

Future Enhancements:

Integrate a vector database (like Pinecone or FAISS) for faster and scalable search.

Add image-based embeddings for multi-modal recommendations.

Implement user profiling for personalized vibe recommendations.

Create a Streamlit dashboard for interactive querying.

Deploy as an API endpoint for real-time recommendation integration.

💡 Why AI at Nexora

Artificial Intelligence at Nexora represents innovation that bridges creativity and real-world impact.
Nexora’s focus on intelligent, user-centered solutions aligns perfectly with my passion for building data-driven systems that understand human behavior.
I aspire to contribute to Nexora’s mission by applying my skills in AI-driven recommendation systems, natural language processing, and data analysis to create meaningful user experiences.

🧾 Deliverables Summary

 Mock dataset created

 Embeddings generated locally

 Cosine similarity implemented

 Query testing & evaluation done

 Reflection and motivation included

 Colab/GitHub-ready notebook

🧑‍💻 Developer
Name: Mirza Athiyabbaig
Field: Computer Science and Engineering (Data Science Specialization)
LinkedIn: linkedin.com/in/mirza-athiyabbaig


🧠 License

This project was created for educational purposes as part of the Nexora AI Internship evaluation.
All code and documentation are original and may be reused for non-commercial academic demonstration with attribution.
