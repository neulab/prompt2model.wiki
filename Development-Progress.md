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
    - Sequence of text
    - Span prediction
    - Classification
3. Use GPT-3 to parse the prompt automatically.

<img width="1430" alt="image" src="https://user-images.githubusercontent.com/74843776/229963877-df502770-5322-41f9-a096-6849635cf062.png">