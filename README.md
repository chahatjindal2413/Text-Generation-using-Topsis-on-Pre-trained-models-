#  Text Generation Model Selection using TOPSIS

##  Overview
This project applies the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method to identify the **best pre-trained text generation model**. Multiple Hugging Face models are evaluated using both **quality-based** and **efficiency-based** parameters and ranked objectively.

An existing **Hugging Face dataset** is used, and domain-specific prompts are extracted to ensure fair and realistic evaluation.

---

##  Objective
- Evaluate multiple **pre-trained text generation models**
- Compare models using **multi-criteria evaluation parameters**
- Apply **TOPSIS** for objective ranking
- Identify the **most optimal model** for text generation

---

##  Dataset Description
- **Source:** Hugging Face Datasets
- **Dataset Used:** `wikitext-2-raw-v1`
- **Type:** Unlabeled natural language text
- **Usage:** Extracted as input prompts for text generation

### Domains Considered
Text samples were filtered into the following domains:
- **Technology**
- **Education**
- **Healthcare**
- **Environment**

This ensures domain diversity and improves generalization of evaluation.

---

##  Pre-trained Models Evaluated
The following pre-trained text generation models were selected from the Hugging Face model hub for evaluation. These models were chosen based on their popularity, architectural diversity, and suitability for causal language modeling tasks.
<img width="804" height="312" alt="image" src="https://github.com/user-attachments/assets/9868d8da-feba-4bab-a736-e5a29aa09e16" />




---

##  Evaluation Parameters


To evaluate the performance of pre-trained text generation models, a set of parameters was identified to compare the relationship between the input prompt and the generated text. These parameters capture both the quality of the generated content and the computational efficiency of the models
<img width="988" height="500" alt="image" src="https://github.com/user-attachments/assets/97040758-43ef-4c29-882b-0ef01281320a" />

Fluency and coherence were evaluated using **human scoring (Likert scale)**.

---

##  Methodology
1. Load the WikiText-2 dataset from Hugging Face
2. Extract domain-specific prompts using keyword filtering
3. Generate text using the same prompts for all models
4. Measure inference time and model size programmatically
5. Assign qualitative scores for fluency and coherence
6. Construct a decision matrix
7. Apply **TOPSIS** for ranking

---

##  TOPSIS Configuration
- **Weights Used:** `[0.30, 0.20, 0.15, 0.20, 0.15]`
- **Impact Vector:** `[-1, -1, -1, +1, +1]`
- **Normalization Method:** Vector normalization
- **Ranking Criterion:** Highest TOPSIS score

---

##  Results and Analysis

### **Final TOPSIS Ranking**
<img width="1190" height="209" alt="image" src="https://github.com/user-attachments/assets/12898db7-e812-450f-98fc-558e3424d021" />
<img width="905" height="588" alt="image" src="https://github.com/user-attachments/assets/34926e42-9e31-41fe-a566-6335ceac73a2" />

---

##  Interpretation of Results

Although **GPT-Neo-1.3B** achieved the best fluency, coherence, and lowest perplexity, it was ranked last due to its **very high inference time** and **large model size**. These factors significantly increased its distance from the ideal solution.

**GPT-Neo-125M** achieved the highest TOPSIS score by maintaining a strong balance between:
- Text quality
- Computational efficiency
- Practical deployability

---

##  Sample Generated Text (Proof)

**Prompt:**  
*Climate change is a serious issue because*

**Generated Output (GPT-Neo-125M):**  
Climate change is a serious issue because human activities are accelerating global warming, leading to extreme weather events and ecological imbalance.

---

## Conclusion
Using an existing Hugging Face dataset and domain-based prompts, TOPSIS was successfully applied to rank pre-trained text generation models. The results show that **GPT-Neo-125M** offers the best trade-off between text quality and computational efficiency, making it the most suitable model for text generation.

---

## Technologies Used
- Python
- Hugging Face Transformers
- Hugging Face Datasets
- PyTorch
- NumPy
- Pandas
- Matplotlib

---


