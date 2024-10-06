Model Optimization Adaption:
***
* Prompt-tuning: This is a lightweight alternative to fine-tuning where instead of updating the entire model, only a small set of task-specific "soft prompts" are learned.
> * https://heidloff.net/article/introduction-to-prompt-tuning/
> * https://huggingface.co/docs/peft/main/en/task_guides/clm-prompt-tuning
> * https://cobusgreyling.medium.com/prompt-tuning-hard-prompts-soft-prompts-49740de6c64c

* In-context learning: This involves using prompt engineering techniques to provide examples within the context window, allowing the model to adapt to new tasks without changing its parameters.
* RAG with prompt engineering: Combining retrieval-augmented generation with carefully crafted prompts to guide the model in using the retrieved information effectively
* Fine-tuned RAG: Fine-tuning a language model specifically for the retrieval and generation tasks in a RAG system.
* Prompt-augmented fine-tuning: Using carefully designed prompts during the fine-tuning process to guide the model's learning towards specific behaviors or capabilities.
* Hybrid RAG-Fine-tuning: A approach where part of the model is fine-tuned while another part uses RAG, allowing for both task-specific adaptation and access to external knowledge.
* Few-shot learning with RAG: Using RAG to retrieve relevant examples for few-shot learning, then using prompt engineering to frame the task effectively.
* Iterative refinement: A process that involves multiple rounds of prompt engineering, possibly combined with RAG and fine-tuning, to progressively improve model performance on a specific task.
* Self-RAG: A technique where a language model is trained to autonomously decide when to retrieve external information and incorporate it into its own generation process, effectively allowing the model to fact-check and augment its own knowledge during inference.
