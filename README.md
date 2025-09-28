# FLAN-T5 Summarizer & Q&A Assistant

## Project Description

This project leverages the FLAN-T5 instruction-tuned model to perform text summarization and answer questions based on a local context file (`context.txt`). The assistant can:

* Summarize any text input into 4-6 concise bullet points.
* Answer questions strictly using the content of `context.txt`, responding with "Not found" if the answer is not present.

It is designed to be a lightweight, easy-to-use tool for research notes, documentation, and any textual data you want summarized or queried.

---

## Folder Structure

```
FLAN-T5-Assistant/
├── FLAN_T5_Summarizer_Q&A_Assistant.py  # Main Python script to run the assistant
├── context.txt                           # Local file containing context for Q&A
└── README.md                             # This README file
```

---

## Requirements

* Python 3.10+
* pip packages:

  ```
  ```

pip install transformers torch

````

> Note: `torch` is required because FLAN-T5 uses PyTorch for model inference.

---

## Running the Assistant

1. **Run the script:**
```bash
python FLAN_T5_Summarizer_Q&A_Assistant.py
````

2. **Choose an option:**

```
1. Summarize the data
2. Questions & Answers over local context.txt
0. Exit
```

### Option 1: Summarization

* Paste or type the text you want summarized.
* End the input with a blank line.
* The assistant will return 4-6 bullet points summarizing the text.

### Option 2: Question & Answer

* Ensure `context.txt` exists in the same folder.
* Type a question related to the context.
* The assistant will respond using only the content from `context.txt`.
* If the answer isn’t in the context, it will respond with `Not found`.

### Option 0: Exit

* Exits the assistant.

---

## Sample `context.txt`

```
Python is a high-level programming language.
It supports multiple programming paradigms, including procedural, object-oriented, and functional programming.
Python has a rich standard library and a large ecosystem of third-party packages.
```

### Sample Q&A

* **Question:** What programming paradigms does Python support?

* **Answer:** Python supports procedural, object-oriented, and functional programming.

* **Question:** Who developed Python?

* **Answer:** Not found

---

## Resume-Friendly Description

**FLAN-T5 Summarizer & Q&A Assistant**: Developed an AI-powered tool using Hugging Face's FLAN-T5 model for automated text summarization and context-based question answering. Enabled users to efficiently summarize research notes and query specific information from local context files, demonstrating skills in NLP, model deployment, and Python scripting.
