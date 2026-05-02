# Simple RAG Pipeline

Learn Retrieval-Augmented Generation basics. Runs directly in VSCode. No servers, no complex setup.

## 📁 Files

```
simple_rag/
├── simple_rag.ipynb          # Open in VSCode and run cells
├── requirements.txt          # 2 packages only!
├── .env                       # Config (no API keys needed)
└── README.md                 # This file
```

## 🚀 Setup (2 steps)

### Step 1: Install Dependencies

```bash
# Create virtual environment (optional)
python -m venv venv
venv\Scripts\activate         # Windows
# or
source venv/bin/activate      # macOS/Linux

# Install 2 packages
pip install -r requirements.txt
```

### Step 2: Open Notebook in VSCode

1. Open folder in VSCode
2. Click `simple_rag.ipynb`
3. Select Python interpreter (your venv)
4. Run cells!

## 📦 Dependencies Explained

### `numpy` ✓

- Pure math library (no deep learning)
- Used for cosine similarity calculation
- Lightweight, no external dependencies

### `sentence-transformers` ✓

- Creates embeddings (text → vectors)
- Internally uses torch (PyTorch), auto-installed
- You don't directly use torch, it's in the background

### `scikit-learn` ❌ REMOVED

- **Why removed:** Only used for one function (cosine_similarity)
- **Replacement:** Using numpy instead (see notebook Part 4)
- **Saves:** ~300MB disk space

**Result: 2 direct packages, minimal footprint!**

## 📚 Notebook Sections

1. **Load model** - Download sentence-transformers
2. **Documents** - Sample text (modify these!)
3. **Embeddings** - Convert text to vectors
4. **Helper** - Cosine similarity using numpy only
5. **Search** - Test semantic search
6. **Vector store** - Reusable class
7. **RAG context** - Format for LLM

## 🎯 What is RAG?

**Retrieval-Augmented Generation:**

- Find relevant documents (retrieval)
- Use them as context (augmentation)
- LLM answers better (generation)

This notebook covers step 1 - retrieval.

## ✏️ Quick Example

```python
# Change documents in Part 2
documents = [
    "Your first document",
    "Your second document",
]

# Run cells
# Try different queries in Part 5!
```

## 🎓 Next Steps

1. Load real documents (PDFs, websites)
2. Try different embedding models
3. Add LLM for answer generation
4. Learn LangChain for production

## 🐛 Troubleshooting

**Module not found?**

```bash
venv\Scripts\activate
pip install -r requirements.txt
```

**Download fails?**

- Check internet connection
- Models cache at `~/.cache/huggingface/`
- First run downloads ~22MB

## 📖 Resources

- [Sentence Transformers](https://www.sbert.net/)
- [RAG Paper](https://arxiv.org/abs/2005.11401)
- [Cosine Similarity](https://en.wikipedia.org/wiki/Cosine_similarity)
- [Numpy Docs](https://numpy.org/doc/)

Happy learning! 🚀
