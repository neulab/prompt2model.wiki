# Development Division

**Vijay**

- Prompt Parser
- Dataset Retriever
    - Retrieves from PapersWithCode.
    - **Modify this component to search against HuggingFace.**
- Model Selector
    - HuggingFace AutoTrain

**Chenyang**

- Dataset Generator
- Trainer
- Evaluator

Demo Creator, Gradio **(Vijay/Chenyang)**

**Approaches to the Parser**

1. **Assume everything is text-to-text generation.**
2. Have the user explicitly specify what to output
    1. Sequence of text
    2. Span prediction
    3. Classification
3. Use GPT-3 to parse the prompt automatically.