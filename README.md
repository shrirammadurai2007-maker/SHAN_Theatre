# SHAN Theatre AI

**An AI-Powered Theatre Assistant Using Retrieval-Augmented Generation (RAG)**

## About the Project

SHAN Theatre AI is an AI-powered theatre assistant designed to provide information about movies, show timings, ticket prices, theatre facilities, and food menus.

The system uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from theatre knowledge documents and generate answers using an AI language model.

The main goal of this project is to make theatre information easily accessible through a simple AI assistant.

## Project Objectives

- Provide information about available movies.
- Answer questions about movie show timings.
- Provide ticket price details.
- Explain theatre facilities and features.
- Provide food menu information.
- Generate answers based on available knowledge documents.
- Avoid generating unsupported information.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Ollama | Local AI model execution |
| OpenAI Python Library | Model API communication |
| RAG | Information retrieval and answer generation |
| Python-dotenv | Environment variable management |

## How It Works

1. Theatre information is stored in text files inside the `knowledge` folder.
2. The system loads the available knowledge documents.
3. Embeddings are created for the documents.
4. When the user asks a question, the system creates an embedding for that question.
5. Cosine similarity is used to identify the most relevant documents.
6. The retrieved information is passed to the AI model as context.
7. The AI generates an answer based on the provided information.
8. The answer and source documents are displayed in the terminal.

## Project Structure

```text
SHAN Theatre AI/
│
├── rag.py
├── retriever.py
├── similarity.py
├── test_embedding.py
├── test_retriever.py
├── requirements.txt
├── .env
│
└── knowledge/
    ├── food_menu.txt
    ├── movie_details.txt
    ├── theatre_comparison.txt
    ├── theatre_information.txt
    └── ticket_and_showtime.txt
```

## Installation and Setup

### 1. Download the Project

Download the project and open its folder in Visual Studio Code.

### 2. Install Dependencies

Open the VS Code terminal and run:

```bash
pip install -r requirements.txt
```

### 3. Install Ollama

Install Ollama and download the embedding model:

```bash
ollama pull nomic-embed-text
```

Make sure the Ollama service is running.

### 4. Configure Environment Variables

Create a `.env` file in the project folder:

```env
BASE_URL=your_model_api_base_url
API_KEY=your_api_key
MODEL=your_chat_model_name
```

Configure these values according to your AI model API.

### 5. Run the Project

```bash
python rag.py
```

## Example Questions

- What movies are available?
- What are the show timings?
- What are the ticket prices?
- What facilities are available in the theatre?
- What food items are available?
- Compare the available theatres.

To exit the assistant:

```text
quit
```

## Future Enhancements

- AI-assisted movie ticket booking.
- Movie and showtime selection.
- Seat selection and ticket price calculation.
- Booking confirmation and storage.
- Admin dashboard to manage movies, show timings, ticket prices, and customer bookings.
- Website interface using Python Flask.

## Project Status

**Current Stage:** Terminal-based RAG AI Assistant.

**Future Development:** AI-assisted ticket booking and admin dashboard.

## Project Information

- **Project Name:** SHAN Theatre AI
- **Category:** Artificial Intelligence / RAG
- **Programming Language:** Python
