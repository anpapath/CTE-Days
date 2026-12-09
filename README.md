# 🤖 How Does AI Actually Work?
A hands-on session on how large language models work: see how ChatGPT-style AIs process text, put together your own RAG system with your own documents and rules and try to break it, then send an AI agent to investigate a data leak and build it a new tool.

## 🚀 Start here
Click **Open in Colab** next to a notebook and sign in with your Google account. Then click **File → Save a copy in Drive** so you have your own version to work in.

| | Notebook | Open | What you'll do |
|---|---|---|---|
| 🧠 | [Lecture demos](notebooks/00_Lecture_Demos.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anpapath/CTE-Days/blob/main/notebooks/00_Lecture_Demos.ipynb) | The live demos from the lecture: tokens, embeddings and cosine similarity, attention, and how a model predicts the next word |
| 📚 | [Lab 1: AI Librarian](notebooks/01_Lab_RAG_AI_Librarian.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anpapath/CTE-Days/blob/main/notebooks/01_Lab_RAG_AI_Librarian.ipynb) | Pick a theme (Music, Film, Space or Cybersecurity), add a document of your own and write the AI's rules, so it answers from your library (RAG). Then red-team it with poisoned documents and prompt injection |
| 🕵️ | [Lab 2: Detective Bot](notebooks/02_Lab_Agent_Detective.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anpapath/CTE-Days/blob/main/notebooks/02_Lab_Agent_Detective.ipynb) | Give an AI agent tools through function calling and watch it solve "The Case of the Leaked Prototype" on its own. Then build it a new tool and try to hijack it |

## 📖 What's inside
- `notebooks/`: the Colab notebooks
- `knowledge_base/`: the documents the AI librarian in Lab 1 reads, one folder per theme, plus a made-up company handbook (Quokka Robotics) and hackathon rulebook (NeonHack 2026) that no AI could know about. Lab 1 already has them built in, so you don't need to upload anything.

## 🧭 How to use a notebook
- Press **Shift + Enter** to run a cell, going from top to bottom.
- Cells marked ✏️ are for you to change. Edit them and run them again.
- Cells with a title hide their code. Double-click one to read it: it's all plain Python.
- Labs 1 and 2 ask for an **API key** at the start. Your teacher will give it to you during the session, or use your own key (see below).
- Something broken? **Runtime → Restart and run all**.

## 🏠 Running it on your own?
For teachers, parents and anyone 18+ running the labs outside a session. **Students under 18:** run the labs with a teacher or parent who provides the key.

The lecture demos don't need a key. Labs 1 and 2 need an AI key, and you can get a free one from Google:
1. Go to [Google AI Studio](https://aistudio.google.com/apikey), sign in and click **Create API key**. Open the key and use **Copy key** to get the full key (it starts with `AQ.` or `AIza`).
2. In the lab, run the 🔑 **Connect to the AI** cell and paste the key when it asks. The notebook recognises a Gemini key and picks a free Gemini model for you.

Good to know:
- The free tier has limits on requests per minute and per day. If a cell is slow or says you've hit a limit, wait a minute and run it again.
- If the 🔑 cell says the model doesn't exist, Google has renamed it: put a current model from [Google's model list](https://ai.google.dev/gemini-api/docs/models) in `GEMINI_MODEL` at the top of the cell.
- On the free tier, Google may use what you send to improve its products, so don't send anything personal.
- Treat the key like a password: don't paste it into chats or commit it to GitHub. To avoid pasting it every time, save it in Colab's **Secrets** (the 🔑 icon on the left) as `GOOGLE_API_KEY` and turn on notebook access.

## 🧪 A note on the model
In the session (November 2026) we used `gpt-4o-mini`, which at the time of the session was an older and cheaper model. We picked it on purpose: it falls for tricks more visibly, which makes the attacks in the labs easier to see, and it kept the cost low for a class of 22.

If you use a different model (including the free Gemini model the notebook picks for you), expect some differences. Newer models may resist some of the poisoned documents, prompt injections and hijacking attempts, or react to them in other ways.

That's an experiment in itself: try a few models and compare. Which attacks still work? To switch, change `OPENAI_MODEL` or `GEMINI_MODEL` at the top of the 🔑 **Connect to the AI** cell.

## 🛡️ Using AI like a professional
- AI can sound confident and still be wrong. Verify facts, and open any source it cites.
- Never paste passwords, personal data or confidential files into a public chatbot.
- Follow your school's or university's rules on AI, and say when you used it.
- Use AI to learn faster, not to skip the thinking.

---
*Names of real artists, films and franchises (including Harry Potter and Star Wars) are used for educational purposes only. All trademarks belong to their owners, and this project is not affiliated with them. Quokka Robotics, NeonHack 2026 and everyone in the Lab 2 case are fictional.*
