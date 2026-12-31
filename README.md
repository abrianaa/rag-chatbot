# RAG Chatbot: Vector and Vectorless

Two ways to ask questions about a PDF, built in Google Colab with Groq (`openai/gpt-oss-20b`) and Gradio.

| Notebook | How it finds context |
|---|---|
| `vector_rag.ipynb` | Splits the text into 500-character chunks, embeds them with `all-MiniLM-L6-v2`, and searches them with FAISS |
| `vectorless_rag.ipynb` | Builds a tree from the PDF's table of contents and lets the model pick sections level by level (no embeddings) |

## Run it
1. Open a notebook in Google Colab.
2. In **Secrets** (key icon), add your Groq API key under the name `grok` and allow notebook access.
3. Run the cells and upload your PDF when asked. The vector notebook expects the name `LLMs.pdf`. The vectorless one needs a PDF with a table of contents.
