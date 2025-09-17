# VogueVault: An AI-Powered Virtual Closet

**VogueVault** is a full-stack web application designed to help users manage their wardrobe, discover new fashion, and receive intelligent, AI-driven outfit recommendations. It showcases the integration of a large language model (LLM) to transform a simple digital closet into a smart personal stylist.

The core of the project is a seamless user experience that allows you to manage your wardrobe just as you would in real life, with the added benefit of an artificial intelligence assistant. 

---

### Key Features

* **AI-Powered Outfit Suggestions:** The standout feature that sets this project apart. Users can provide natural language prompts like "Suggest a comfortable outfit for a weekend getaway" and receive a curated outfit complete with a creative explanation. This is powered by Google's Gemini API.
* **Virtual Wardrobe Management:** A user-friendly interface to view and manage all purchased items in a personal virtual closet.
* **Simulated Online Store:** A dynamic, scrollable store where users can browse and "purchase" new clothing items to expand their digital collection.
* **Product Management:** The application includes a dedicated page for adding new products to the store, with a file upload feature that processes images and stores them on the backend.
* **Responsive Design & Theme Toggling:** The UI is designed to be fully responsive for seamless use on any device and includes a dark/light theme toggle for user preference.

---

### Tech Stack

* **Frontend:** React.js, React Router, Axios
* **Backend:** Flask, Python, Pillow, `python-dotenv`
* **AI/NLP:** Google's **Gemini API** for advanced natural language understanding and generation.
* **Database:** Simple local **JSON files** for lightweight data persistence, making setup quick and easy.

---

### AI Functionality: The Secret Sauce

The **AI-powered outfit suggestion** feature is the heart of this project. It leverages the **Structured Output** capability of the Gemini API to provide reliable and accurate recommendations.

1.  **Natural Language Prompt:** The user enters a request in plain English.
2.  **Contextual Data:** The backend sends the user's prompt along with a summary of every item in their virtual closet to the Gemini API.
3.  **Intelligent Analysis:** The AI model, acting as a "professional fashion stylist," analyzes the prompt and the available clothing items to formulate a suitable outfit. It can interpret complex relationships between clothing items, occasions, and moods.
4.  **Structured JSON Response:** The API is configured to return its response in a strict JSON format, guaranteeing a predictable output. This includes an `explanation` (a creative paragraph) and a list of `items` (the suggested product names).
5.  **Seamless Integration:** The backend receives this structured data and sends it to the frontend, which then displays the AI's personalized explanation and the images of the recommended clothing items.

This approach provides a powerful and practical demonstration of how LLMs can be used to build sophisticated, interactive applications.

---

### Setup and Installation

Follow these steps to get the project running on your local machine.

#### Prerequisites

* [**Python 3.8+**](https://www.python.org/downloads/)
* [**Node.js**](https://nodejs.org/en/download/) (includes `npm`)
* A [**Google API Key**](https://ai.google.dev/docs/quickstart?lang=python) with access to the Gemini API.

#### 1. Backend Setup

1.  Navigate to the `backend` directory in your terminal:
    ```bash
    cd backend
    ```

2.  Create and activate a virtual environment:
    ```bash
    python3 -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  Install the required Python packages:
    ```bash
    pip install Flask Flask-Cors Pillow python-dotenv requests
    ```

4.  Create a `.env` file in the `backend` directory and add your Google API key:
    ```
    GOOGLE_API_KEY="YOUR_API_KEY_HERE"
    ```

5.  Run the Flask backend server:
    ```bash
    export FLASK_APP=app.py
    flask run
    ```
    The server will be accessible at `http://127.0.0.1:5000`.

#### 2. Frontend Setup

1.  Open a new terminal and navigate to the `frontend` directory:
    ```bash
    cd ../frontend
    ```

2.  Install the npm packages:
    ```bash
    npm install
    ```

3.  Run the React development server:
    ```bash
    npm start
    ```
    The application will open automatically in your browser at `http://localhost:3000`.

---

### Contributing & Future Enhancements

VogueVault is a great starting point, but it can be expanded in many ways:

* **User Authentication:** Implement a full user database with registration and login, replacing the single mock user.
* **Database Integration:** Replace the local JSON files with a proper database like PostgreSQL or MongoDB.
* **AI for Image Tagging:** Use a vision model to automatically tag clothing items with their type, color, and style from an uploaded image.
* **Real-time Suggestions:** Use websockets to provide real-time outfit recommendations as a user scrolls or searches.

Feel free to fork the repository and contribute!

---

### License

This project is licensed under the MIT License.

---

### Contact
[anusha859695@gmail.com],[techinbuddy815@gmail.com]
