You've finished step 1 (the provider is ready), so here is a small working eval to fill in the remaining steps.

## Step 2: Write Prompts
Click **Add Prompt** and paste:

```
You are a helpful assistant. Answer concisely: {{question}}
```

`{{question}}` is a variable that the test cases fill in.

## Step 3: Add Test Cases
Click **Add Test Case** for each row below. Set `question` as the variable and add the assertion.

| question | Assertion type | Value |
|---|---|---|
| What is the capital of France? | Contains (case-insensitive) | `Paris` |
| What is 12 * 8? | Contains | `96` |
| Name the largest planet in our solar system. | Contains (case-insensitive) | `Jupiter` |
| Write one sentence about the sea. | Max length / `javascript` | `output.length < 300` |

If you add a fifth test later, try a "should refuse" or a formatting check (for example, "Answer in JSON") to see how the model handles instructions.

## Step 4: Run Options (optional)
- **Repeat:** 1
- **Max concurrency:** 1 or 2, because local models on a laptop get slow with parallel calls.

## Run it
Click **Run Evaluation**. Results open in a table with a pass/fail per test, and you can click a cell to see the full model output.

## If something fails
- **Connection error:** check that Ollama is running with `curl http://localhost:11434`, which should reply "Ollama is running".
- **Model not found:** the provider ID must match `ollama list`, for example `ollama:chat:llama3.2`.
- **Very slow first run:** the model is loading into memory, and later runs are faster.

If you'd rather work from the CLI, I can give you the equivalent `promptfooconfig.yaml`, which is easier to save and version. Or tell me what you actually want to test (accuracy, a specific use case, comparing models) and I'll tailor the test cases to it.
