# Quiz Tutor Agent (two implementations)

An AI agent that turns **your own study material** (PDF, DOCX, TXT or CSV) into an interactive multiple-choice quiz, grades each answer with an explanation, and finishes with a score and a list of topics to review.

The same idea is built **two different ways** to compare agent architectures.

## Version 1: LangGraph state machine (`Abdelrahman.ipynb`)

A deterministic graph with human-in-the-loop interaction:

```
generate_quiz → ask_question → evaluate_answer → next_question ─┬─► ask_question (loop)
                                                                 └─► final_assessment → END
```

- **`StateGraph`** with a typed `QuizState` (score, current question, weak topics, etc.).
- **`interrupt()`** pauses the graph to wait for the student's answer, then resumes with `Command(resume=...)`.
- **`MemorySaver` checkpointer** keeps the session state per `thread_id`.
- **Automatic topic detection**: if no topic is given, the LLM extracts one from the document.
- **Robust JSON handling**: JSON-mode output, regex extraction and up to 3 retries.

## Version 2: Tool-calling agent (`Abdelrahman_quiz_agent.ipynb`)

A conversational agent built with LangChain `create_agent` that decides when to call tools:

| Tool | Purpose |
|---|---|
| `list_files` | Shows the numbered study files in the `material/` folder |
| `load_file` | Extracts text from the chosen file |
| `generate_quiz` | Generates validated MCQs on a topic and returns the first question |
| `submit_answer` | Grades the answer, gives feedback and returns the next question or final result |

- A strict **system prompt** forces the agent to rely on tools and never invent questions or scores.
- `parse_questions` validates the model's output (exactly options A to D, one correct answer, explanation present).
- **`InMemorySaver`** keeps the conversation memory.
- Works with `.pdf`, `.txt`, `.docx` and `.csv` files.

## Comparison

| | LangGraph version | Tool-calling version |
|---|---|---|
| Control flow | Fixed, explicit graph | Decided by the LLM using tools |
| Predictability | High | Moderate (guided by system prompt) |
| Flexibility | Lower | Higher (natural conversation) |

## Tech stack

Python, LangChain, LangGraph, Groq (`openai/gpt-oss-20b`), Pydantic, pypdf, python-docx, pandas

## Setup

```bash
pip install langchain langchain-openai langgraph pydantic pypdf python-docx pandas
```

```
GROQ_API_KEY=your_key_here
```

Put your study files in a `material/` folder next to the notebook and run the cells in order.

## Example result

A sample session on an Automata lecture PDF generated a 4-question quiz and ended with a score and review topics (for example: *DFA language recognition*).

## Limitations

- Quiz quality depends on the text extracted from the document. Scanned PDFs need OCR first.
- Documents are truncated to fit the model's token limit.
