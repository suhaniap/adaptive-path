AdaptivePath: AI-Driven Learning Optimizer

Overview
AdaptivePath is a personalized learning recommendation engine designed to tackle "information overload" in educational systems. By combining Graph Theory and Machine Learning, the system maps complex B.Tech curricula into navigable dependency graphs and predicts student readiness for advanced topics.

Tech Stack
Core: Python, NetworkX (Graph Modeling)
Intelligence: Scikit-learn (Logistic Regression for Readiness Prediction)
Backend: FastAPI
Frontend/Dashboard: Streamlit
Database: SQLite

Core Architecture
The project utilizes a two-layered approach:

   Logical Layer: Uses directed acyclic graphs to model prerequisite dependencies, ensuring students follow a pedagogically sound sequence.
  
   Predictive Layer: Analyzes historical performance metrics (quiz scores, time-on-task) to output a "Ready/Not Ready" signal for upcoming modules.

Key Features
1. Curriculum Dependency Mapper: Visualizes subject prerequisites and module flow.
2. Smart Recommendation Engine: Suggests the next optimal module based on individual mastery levels.
3. Readiness Prediction: Prevents student frustration by blocking advanced content until foundational mastery is proven.

How to Run:

git clone https://github.com/yourusername/adaptive-path.git

pip install -r requirements.txt

streamlit run app.py
