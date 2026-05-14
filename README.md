## Task 6: Attention and Transformer Reflection

### 1. Why do RNNs struggle with long-term dependencies?

RNNs process text sequentially, but they tend to forget information from earlier parts of long sequences.  
This happens due to the vanishing gradient problem, where the influence of earlier words decreases as the sequence gets longer.

---

### 2. How do LSTMs help with memory?

LSTMs (Long Short-Term Memory networks) solve this problem by using special gates:
- Input gate
- Forget gate
- Output gate

These gates help the model decide:
- What information to keep
- What to forget

This allows LSTMs to remember important information over longer sequences.

---

### 3. What problem does Attention solve?

Attention helps the model focus on important words in a sentence instead of treating all words equally.

For example:
In a long sentence, some words are more important for meaning.  
Attention assigns higher importance (weights) to those relevant words.

---

### 4. Why are Transformers important in modern NLP?

Transformers are important because:
- They process all words in parallel (faster than RNNs)
- They use attention mechanisms to understand context better
- They handle long sequences efficiently

Modern models like GPT and BERT are based on transformers, which power many applications in Generative AI.
