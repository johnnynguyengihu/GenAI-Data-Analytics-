# AI Data Analyst with Claude

A Google Colab notebook that uses Claude as a data analyst. Claude loads a JSON sales dataset from an online toy store, runs Python on it in a secure sandbox, answers analytical questions in plain English and creates charts.

**Tools used:** Python, Claude API (Anthropic Python SDK), Claude's code execution tool, Files API, Pillow, Google Colab

## What it does

1. **Uploads the dataset** (`product_sales_dataset.json`) with the Files API and copies it into Claude's code sandbox.
2. **Sets up the analyst** with a system prompt and the code execution tool, so Claude can write and run Python against the data.
3. **Holds a conversation:** the notebook keeps the chat history and reuses the same sandbox, so follow-up questions build on earlier ones and the data stays loaded.
4. **Answers questions**, for example:
   * How many products are in the dataset, and what date range does it cover?
   * Which day of the week has the highest number of items sold?
5. **Creates charts:** Claude saves each chart as a PNG in its sandbox, and the notebook downloads and shows it.
   * A histogram of product prices
   * A line chart of the average number of items sold per month

## Getting started

### 1. Get an API key

Create a key in the [Claude Console](https://platform.claude.com).

### 2. Open the notebook in Colab

In Google Colab, choose **File → Upload notebook** and select `the_notebook_claude.ipynb`.

### 3. Add your key

Use one of these:

* **Colab Secrets (recommended):** click the key icon in the left sidebar, add a secret named `ANTHROPIC_API_KEY`, and turn on notebook access.
* **A .env file:** upload a file named `apikey.env.txt` containing:

  ```
  ANTHROPIC_API_KEY=your-key-here
  ```

Never commit your key or the `.env` file to GitHub.

### 4. Add the dataset

Upload `product_sales_dataset.json` to Colab's file panel. If it's in Google Drive, uncomment the Drive lines in Task 2 and set `DATA_PATH` to its location.

### 5. Run the cells in order

Run Tasks 1 to 5 from top to bottom. To ask your own question:

```python
responses = ask("Which product category brings in the most revenue?")
show_answer(responses)

for image in get_images(responses):
    display(image)
```

## How it works

| Step | Code |
|---|---|
| Upload the data | `client.files.upload(file=DATA_PATH)` |
| Give the data to Claude | A `container_upload` block on the first question copies the file into the sandbox |
| Let Claude run code | The `code_execution_20260521` tool |
| Keep context between questions | `history` holds the conversation; `container_id` reuses the same sandbox |
| Get charts back | Claude copies each chart into `$OUTPUT_DIR`; `get_images()` downloads it with `client.files.download()` |

**Settings**

* **Model:** `claude-opus-5-5` at `medium` effort. For harder questions, change the effort to `"high"` in `ask()`.
* **Fallbacks:** if Claude's safety checks decline a request, `fallbacks="default"` retries it on another Claude model automatically.
* **Streaming:** each request streams, so long analyses don't time out.

## Notebook structure

| Task | What it covers |
|---|---|
| 1. Set up the environment | Install the SDK, import modules, load the API key |
| 2. Set up the AI data analyst | Upload the dataset, write the system prompt, add the code execution tool |
| 3. Talk to the analyst | `ask()`: send a question and keep the conversation going |
| 4. Read the answers | `show_answer()`: print Claude's written answer |
| 5. Create charts | `get_images()`: download and show the charts Claude made |

## Cost

You pay for the tokens Claude reads and writes. Code execution includes a free monthly allowance of sandbox hours, with a small hourly charge beyond it. See Anthropic's pricing page for current rates. When you're done, you can delete the uploaded dataset by running the last cell (`client.files.delete(data_file.id)`).

## Troubleshooting

* **"No API key found":** check the secret is named exactly `ANTHROPIC_API_KEY` and that notebook access is on, or that `apikey.env.txt` is uploaded.
* **`FileNotFoundError` for the dataset:** upload `product_sales_dataset.json` or fix `DATA_PATH`.
* **No chart appears:** ask again and add "Save the chart as a PNG in $OUTPUT_DIR."
* **Answer cut off:** the notebook prints a note when an answer hits `max_tokens`. Ask Claude to continue.
