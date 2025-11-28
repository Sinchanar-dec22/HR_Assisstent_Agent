# 🛟 AI Support Assistant  
**Intelligent Customer Support Agent using TF-IDF Retrieval + GPT-4o-mini**

This project implements an end-to-end **AI Support Assistant** capable of answering customer queries related to **orders, payments, returns, shipping, refunds, and account issues**.  
It follows a **RAG (Retrieval Augmented Generation)** pattern by combining:

- Traditional NLP retrieval (TF-IDF + cosine similarity)
- Large Language Model generation (OpenAI GPT-4o-mini)
- A clean Gradio-based UI
- CSV-based ticket escalation system

---

# 📌 **1. Overview of the Agent**

The AI Support Assistant works by:

1. **Accepting a user question** through a Gradio UI  
2. Performing **TF-IDF similarity search** over a curated FAQ dataset  
3. Retrieving the **closest FAQ answer + similarity score**  
4. Passing the query & FAQ to **GPT-4o-mini** to generate a professional reply  
5. If similarity < 0.20 → **Automatic Ticket Creation** in `support_tickets.csv`  
6. Returning a clean, human-like response to the user  

This allows the system to balance:

- **Accuracy from FAQ retrieval**
- **Natural language quality from LLM**

and provides a scalable, fast, hybrid customer-support experience.

---

# 🌟 **2. Features & Limitations**

## ✅ Features
- **Hybrid RAG Pipeline**: TF-IDF retrieval + LLM response generation  
- **40+ curated FAQs** across Orders, Payments, Returns, Shipping, Account  
- **Auto-escalation & ticket creation** for low-confidence answers  
- **Gradio UI with real-time interaction**  
- **Similarity score display** for transparency  
- **Easy dataset replacement** (CSV upload compatible)  
- **Fast inference** (uses TF-IDF instead of embeddings)  

## ⚠️ Limitations
- TF-IDF retrieval is **keyword-dependent** → may fail for paraphrased queries  
- No session memory — each query is treated independently  
- No voice input (unless added manually)  
- No live backend or DB — uses CSV storage (sufficient for demo)  
- LLM depends on Internet + valid OpenAI API key  
- Only English supported in current dataset  

---

# 🛠 **3. Tech Stack & APIs Used**

### **Programming Language**
- Python 3.10+

### **Frameworks / Libraries**
- **Gradio** → frontend & UI  
- **Scikit-Learn** → TF-IDF vectorizer  
- **Pandas** → dataset handling  
- **NumPy** → vector math  
- **OpenAI Python SDK** → GPT-4o-mini LLM  

### **APIs**
- **OpenAI Chat Completion API**  
  - Model: `gpt-4o-mini`  
  - Purpose: Generate final support responses  
  - Usage: `client.chat.completions.create()`  

### **Data Files**
- `support_faqs.csv` → 40+ FAQ entries  
- `support_tickets.csv` → auto-generated ticket history  

---

# 🚀 **4. Setup & Run Instructions**

## **Step 1: Install Dependencies**
```bash
pip install gradio openai pandas numpy scikit-learn
```
## **Step 2: Set Your OpenAI API Key**

In Colab or Terminal:
```bash
import os
os.environ["OPENAI_API_KEY"] = "your_api_key_here"
```
## **Step 3: Run the Application**

Paste the project code into your notebook and run:
```bash
demo.launch(share=True)
```
