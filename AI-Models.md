# Learn About The AI Models ONCard Uses


**You may refer to:**
- [Gemma Models](#gemma-models)
- [Ministral Models (Mistral AI)](#ministral-models-mistral-ai)
- [Embedding Model](#embedding-model)


### Gemma Models

[Gemma3:4b](https://ollama.com/library/gemma3)

**Size:** ~3.8 GB | **Parameters:** 4 billion

**What it is:** Gemma3 is Google's open-weight language model family. The 4b variant has 4 billion parameters and a download size of ~3.8 GB.

**How ONCard uses it:**
Gemma3:4b is the default and required text LLM in ONCard. It powers almost every AI feature in the app:
- **Card generation** — When you type a question in the Create tab, Gemma3 auto-fills the title, hints, answer, difficulty, and subject path.
- **Grading** — After you submit an answer, Gemma3 evaluates your response and generates real-time feedback.
- **Follow-up teaching chat** — After grading, you can ask Gemma3 follow-up questions to clarify concepts.
- **Files To Cards pipeline** — Gemma3 processes research papers and extracts to generate study questions in bulk.
- **MCQ generation** — Gemma3 creates multiple-choice questions from your cards.
- **Reinforcement card generation** — Gemma3 generates practice questions for weak-area review.
- **Ask AI** — The free-form chat in the study tab uses Gemma3 for answering study-related questions.

**Who should use it:**
Everyone. It's the baseline model ONCard ships with. If your system scored "Normal" or higher on the performance test, Gemma3:4b will run smoothly.


### Ministral Models (Mistral AI)

The Ministral-3 family is built by Mistral AI. All Ministral models in ONCard support native tool calling, which means they can interact with external tools (like search or calculators) inside the Ask AI chat. These are optional models — you install them manually in **Settings > AI** if you want them.

[Ministral-3:3b](https://ollama.com/library/ministral-3:3b)

**Size:** ~3.0 GB | **Minimum RAM:** 6 GB

**What it is:** The smallest and lightest Ministral model. It's designed to be a fast, efficient LLM for lower-end hardware.

**How ONCard uses it:**
- Can be selected as an alternative to Gemma3 for text features (card generation, grading, Ask AI, etc.) in **Settings > AI**.
- Supports native tool calling in Ask AI, enabling smarter, tool-augmented responses.
- Good choice if you want a lighter model than Gemma3 or want to experiment with tool-calling features.


[Ministral-3:8b](https://ollama.com/library/ministral-3:8b)

**Size:** ~6.0 GB | **Minimum RAM:** 8 GB

**What it is:** The balanced mid-tier Ministral model. More capable than the 3b version but still reasonably fast on mid-range hardware.

**How ONCard uses it:**
- Same use as the 3b variant — selectable as an alternative text LLM for all AI features.
- Offers better reasoning and answer quality than the 3b version.
- Native tool calling in Ask AI for augmented responses.
- Recommended if you scored "Smooth" or better on the performance test and want a step up from Gemma3.



[Ministral-3:14b](https://ollama.com/library/ministral-3:14b)

**Size:** ~9.1 GB | **Minimum RAM:** 16 GB

**What it is:** The largest Ministral model available in ONCard. It delivers the highest answer quality and reasoning capability of the three, but demands the most compute and memory.

**How ONCard uses it:**
- Same use as the smaller variants — selectable as an alternative text LLM for all AI features.
- Best answer quality for card generation, grading, and Ask AI.
- Native tool calling in Ask AI.
- Only recommended if you scored "Best" tier on the performance test and have 16+ GB RAM.



### Embedding Model

[Nomic Embed Text v2 MoE](https://ollama.com/library/nomic-embed-text-v2-moe)

**Size:** ~1.0 GB | **Minimum RAM:** 4 GB

**What it is:** Nomic Embed Text v2 MoE is an embedding model by Nomic AI. Instead of generating text, it converts text into numerical vectors (embeddings) that represent the semantic meaning of the content. The MoE (Mixture of Experts) architecture makes it efficient while maintaining quality.

**How ONCard uses it:**
The embedding model powers all semantic/smart features in the app:
- **Semantic search** — When you search for cards by topic or concept, the embedding model matches meaning, not just keywords.
- **Card recommendations** — ONCard suggests relevant cards for review based on semantic similarity.
- **Topic clustering** — Cards are auto-grouped by subject paths (e.g., computer science → languages → Python) using embedding-based clustering.
- **Adaptive learning features** — The embedding model helps identify weak areas and generates targeted reinforcement cards.
- **Files To Cards pipeline** — Embeddings help organize and deduplicate generated questions.

**Who should use it:**
Everyone. It's a required model in ONCard's default setup. At only 1.0 GB, it runs on virtually any hardware and adds the "smart" layer to ONCard's study workflow.