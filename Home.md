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

![image](https://user-images.githubusercontent.com/74843776/230242485-d1cfb090-cb50-456a-8a19-d473ee1f2e39.png)
