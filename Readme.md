# RAG AI Study Assistant

Turn long educational videos into an AI study assistant. Ask a question in plain English and get an answer that comes **only from the video content**.

**Pipeline:** Video → Audio → Transcript → Chunks → Embeddings → Similarity Search → LLM Answer

---

## Demo

Watch the demo video: https://www.youtube.com/watch?v=Jck2tLjsFEA

---

## The Problem

Learning from a long video course is slow. If you forget one small topic, you have to scrub through hours of video to find it. A normal LLM also cannot help, because it has never seen your video.

## What It Does

This project reads the video for you. It converts the speech into text, finds the parts related to your question, and gives only those parts to an LLM, so the answer stays grounded in the video.

This approach is called **RAG (Retrieval-Augmented Generation)**:

- **Retrieval:** search the transcript for the most relevant parts.
- **Augmented:** add those parts to the prompt.
- **Generation:** the LLM writes the final answer from them.

Because the LLM is told to use only the given context, there are fewer made-up answers.

---

## How It Works

The system has two phases. The **offline phase** runs once to prepare the data. The **online phase** runs for every question.

```mermaid
flowchart LR
    subgraph OFFLINE["Offline: runs once"]
        A[Videos MP4] -->|FFmpeg| B[Audio MP3]
        B -->|Speech-to-text| C[Transcript JSON]
        C -->|Chunking| D[Text chunks]
        D -->|BGE-M3| E[(embeddings.joblib)]
    end

    subgraph ONLINE["Online: every question"]
        Q[User question] -->|BGE-M3| V[Question vector]
        V -->|Cosine similarity| E
        E --> T[Top matching chunks]
        T -->|Build prompt| L[LLM: Ollama / OpenAI / Groq]
        L --> R[Answer]
    end
```

### Step by step

| Step | What happens | Script |
|------|--------------|--------|
| 1 | Convert MP4 videos into MP3 audio using FFmpeg | `video_to_mp3.py` |
| 2 | Convert the audio into JSON transcripts | `mp3_to_json.py` |
| 3 | Split transcripts into chunks and create BGE-M3 embeddings, saved to `embeddings.joblib` | `preprocess_json.py` |
| 4 | Embed the question, find the most similar chunks, build a prompt, and ask the LLM | `process_incoming.py` |
| 5 | Web interface to ask questions in the browser | `app.py` |

### Pipeline image

<p align="center">
  <img src="assets/Rag_pipeline_.png" width="700" alt="RAG pipeline architecture">
</p>

---

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python |
| Audio extraction | FFmpeg |
| Embeddings | BGE-M3 |
| Retrieval | scikit-learn (cosine similarity), NumPy, Pandas |
| Storage | Joblib file (`embeddings.joblib`) |
| LLMs | Ollama (local) |
| Web interface | `app.py`, HTML (`templates/index.html`), CSS (`static/style.css`) |

---

## Project Structure

```
rag-ai-study-assistant/
├── jsons/                  # Transcript JSON files
├── embeddings.joblib       # Saved chunk embeddings
├── video_to_mp3.py         # Step 1: video -> audio
├── mp3_to_json.py          # Step 2: audio -> transcript
├── preprocess_json.py      # Step 3: chunking + embeddings
├── process_incoming.py     # Step 4: retrieval + LLM answer
├── app.py                  # Step 5: web interface
├── static/style.css
├── templates/index.html
├── requirements.txt
└── README.md
```

---

## Dataset Used

The project was built and tested on the **first 18 videos** of this playlist:

- **Code With Harry: Python Tutorials For Beginners**
  https://youtube.com/playlist?list=PLu0W_9lII9agq5TrH9XLIKQvv0iaF2X3w

The MP3 files extracted from these videos (used for transcription) are here:

- **Google Drive folder:**
  https://drive.google.com/drive/folders/1QSnVSzPltlu5qk4ZF6W04pm-d5X6Z9Fs?usp=drive_link

---

## Getting Started

### 1. Clone and install

```bash
git clone https://github.com/letstalk-avii/rag-ai-study-assistant.git
cd rag-ai-study-assistant
pip install -r requirements.txt
```

You also need **FFmpeg** installed on your computer.

### 2. Choose an LLM

- **Ollama (local, free):** install Ollama and pull the model you want to use.
- **OpenAI or Groq:** add your API key before running.

### 3. Prepare the data (run once)

```bash
python video_to_mp3.py       # videos -> mp3
python mp3_to_json.py        # mp3 -> transcript json
python preprocess_json.py    # chunks + embeddings -> embeddings.joblib
```

### 4. Ask questions

Terminal:

```bash
python process_incoming.py
```

Web interface:

```bash
python app.py
```

Then open the local address shown in the terminal.

---

## Design Decisions

**Why split into offline and online phases?**
Creating embeddings is slow, so it is done once and saved. Each question only needs one new embedding and a quick search, so answers come faster.

**Why chunk the transcript?**
A whole transcript is too long to search precisely. One chunk holds one idea, so matching is sharper and the LLM receives only what it needs.

**Why BGE-M3?**
It is a strong open embedding model that can run on your own machine, so no paid API is needed for retrieval.

**Why cosine similarity?**
It measures how close two vectors point in the same direction. A higher score means the texts are closer in meaning.

**Why a Joblib file instead of a vector database?**
With 18 videos the number of chunks is small, so comparing a question with every chunk is fast enough. This keeps the project simple.

**Why support Ollama, OpenAI and Groq?**
Ollama runs locally and is free. OpenAI and Groq are hosted options with different speed and quality trade-offs.

**Why separate scripts?**
Each step can be run, tested and debugged on its own.

---

## Current Limitations

- Embeddings are stored in a file and searched one by one. This works for a small dataset but will slow down with thousands of videos.
- Transcript quality depends on the speech-to-text step. Wrong words in the transcript can lead to wrong retrieval.
- Answers do not yet show which video or time they came from.
- There is no automatic evaluation yet. Answers were checked by hand against the videos.

---

## Future Improvements

- [ ] **Timestamps:** show the video name and time for each answer, so you can jump to the exact moment.
- [ ] **Structured output:** make the LLM return JSON such as `{"answer": "...", "video": 5, "timestamp": "12:40"}`.
- [ ] **Retries and timeouts:** add retry logic around LLM calls so one failed request does not break the app.
- [ ] **Vector database:** move embeddings to pgvector or FAISS for faster search at larger scale.
- [ ] **Re-ranking:** reorder the top results with a stronger model for better accuracy.
- [ ] **Evaluation set:** build a small test set of questions with known answers and measure whether the right chunk appears in the top results.
- [ ] **More input types:** support PDFs and documents, not only video.

---

## Use Cases

**Education**
- Personal AI tutor for a video course
- Exam preparation from lectures

**Work**
- Meeting recordings turned into a searchable assistant
- Training videos turned into an internal Q&A helper

**Content**
- Podcast and interview search
- Quick lookup inside long YouTube videos

---

## Author

**Avinash Kamble**
GitHub: https://github.com/letstalk-avii
