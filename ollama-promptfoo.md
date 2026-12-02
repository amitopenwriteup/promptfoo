Here's the full flow.

## 1. Install Ollama

- **Windows/macOS:** download the installer from https://ollama.com/download
- **macOS (Homebrew):** `brew install ollama`
- **Linux:** `curl -fsSL https://ollama.com/install.sh | sh`

Make sure the server is running. The desktop app starts it automatically; otherwise run `ollama serve` in a terminal. It listens on `http://localhost:11434`.

## 2. Pull a model

```bash
ollama pull llama3.2
ollama run llama3.2 "Say hello"   # quick sanity check
ollama list                        # see installed models
```

If your machine is modest on RAM, `llama3.2` (3B) is a good starting size. `llama3.2:1b` is even lighter.

## 3. Create a promptfoo config

In your project folder, run `promptfoo init` (or `npx promptfoo@latest init`), or just create `promptfooconfig.yaml`:

```yaml
description: Ollama test

prompts:
  - "Answer concisely: {{question}}"

providers:
  - ollama:chat:llama3.2

tests:
  - vars:
      question: What is the capital of France?
    assert:
      - type: icontains
        value: Paris

  - vars:
      question: What is 12 * 8?
    assert:
      - type: contains
        value: "96"
```

The provider format is `ollama:chat:<model>` (or `ollama:completion:<model>` for non-chat use). The model name must match what `ollama list` shows.

## 4. Run the eval and view results

```bash
promptfoo eval
promptfoo view     # opens the results in your browser
```

## Useful notes

- **Remote or custom Ollama host:** set `OLLAMA_BASE_URL`, e.g. `export OLLAMA_BASE_URL=http://192.168.1.10:11434`
- **Model parameters:**
  ```yaml
  providers:
    - id: ollama:chat:llama3.2
      config:
        temperature: 0.2
        num_predict: 200
  ```
- **Compare models:** add more providers, such as `ollama:chat:mistral`, and promptfoo shows them side by side.
- **`llm-rubric` assertions:** by default these use OpenAI as the grader. To keep everything local, override the grader:
  ```yaml
  defaultTest:
    options:
      provider: ollama:chat:llama3.2
  ```
  Small models make weak graders, so a larger local model works better for this.

If `promptfoo eval` throws a connection error, check that Ollama is running (`curl http://localhost:11434`should reply "Ollama is running"). If it says the model isn't found, re-check the name against `ollama list`.

What do you want to test: accuracy on specific questions, prompt variations, or comparing several models? I can help tailor the test cases.
