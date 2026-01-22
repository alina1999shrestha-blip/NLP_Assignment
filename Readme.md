1. Introduction

This is a quick assignment to try out some of the methods we worked on in this module. Our goal is to experiment with the pipeline and build a foundation for our discussion during the exam. We analyze S&P 500 earnings call transcripts to explore key topics discussed by companies using an LLM-based pipeline.We this dataset to identify and study corporate risk discourse.
The assignment focuses on method exploration rather than perfect accuracy, with emphasis on learning from model behavior and limitations.

***Objectives***

We use an LLM combined with network analysis on a real text corpus. Our objectives are as follows:
1. Extract structured information from text using an LLM.
2. Explore it with basic descriptive statistics.
3. Build a knowledge graph or network from the extracted information.
4. Analyze the resulting network to uncover interesting patterns.

2. Data Loading and Sampling
We used the S&P 500 Earnings Call Transcripts dataset from Hugging Face (Kurry, 2024). After filtering the dataset to the years 2023–2025, we selected only transcripts with valid company_name and company_id values to avoid missing-value issues. From this complete subset, we randomly sampled 500 transcripts to keep the LLM extraction process manageable under API rate limits.

3. Data Processing
To prepare the transcripts for LLM extraction, we performed a simple text-cleaning step. The raw content field includes speaker labels such as “Operator:”, “Analyst:”, and “Executive:”, which add noise and are not part of the actual spoken text. We removed these labels and collapsed extra whitespace to create a cleaner version of each transcript.
This resulted in a new column, clean_content, containing readable text without speaker tags or formatting artifacts. This cleaned text was used as input for the LLM extraction step to ensure more accurate and consistent outputs.

4. LLM and Model Setup (Ollama) :
The model were run locally using Ollama, which allowed the entire pipeline to remain reproducible and independent of cloud-based APIs.

The  pipeline uses mistral:7b-instruct, as it produced cleaner outputs, more consistent risk labels, and reliable JSON formatting.

5. LLM-Based Risk Extraction
The extraction process uses a local LLM (mistral:7b-instruct) to identify structured risk information from earnings call transcripts. For each transcript, the model is asked to identify one dominant risk, selected from a predefined list of standardized risk categories.

To ensure consistency, a strict Pydantic schema was used. Each output includes:
   -company name
   -year
   -risk type
   -a short risk summary
   -a confidence score

The model was explicitly instructed to return only valid JSON and to avoid creating new or vague risk labels.

Since earnings calls often start with introductions and boilerplate language, the first 1,500 characters of each transcript were skipped, and the following 3,000 characters were used for extraction. Because the process was run locally and sequentially, processing the full subset took approximately 12 hours. All extracted outputs were saved as CSV files for further analysis.

5. Descriptive Exploration
After extracting structured risk information using the LLM, we performed a basic descriptive exploration to understand the characteristics of the resulting dataset.
📌 Overview of Extracted Data
Number of transcripts processed: 500
Number of extracted risk rows: 456 (after filtering)
Number of unique companies: 177
Number of standardized risk types: 8
Fields extracted:
company, year, risk_type, risk_summary, confidence

6. 📊 Frequency of Risk Types
We computed the frequency of each extracted risk type and visualized the distribution using bar charts. The most frequently identified risks were:
Market Conditions (most frequent)
Macroeconomic
Supply Chain
Policy Risk
Regulatory

Market-related risks dominate the distribution, reflecting how earnings calls frequently reference inflation, demand uncertainty, interest rates, and overall economic conditions that affect a wide range of firms. More specific risks appear less frequently and are concentrated among smaller subsets of companies.

7. 🧪 Informal Precision and Recall

Because no ground-truth labels are available, model performance was evaluated through manual inspection of a randomly selected subset of predictions.

Precision was high: extracted risk types were clearly supported by the transcript content, and the model did not hallucinate risks or introduce unsupported labels.

Recall was lower by design: many transcripts discussed multiple risks, but the model was constrained to return only one dominant risk per transcript.

Accuracy: Based on manual inspection of a randomly selected 50 subset of extracted results, the model achieved an estimated accuracy of approximately 86%, with 43 out of 50 predictions matching the manually assigned ground-truth risk types.

This trade-off reflects an intentional design decision rather than a model error.

⚠️ Limitations and Systematic Errors
1. The model extracts only one dominant risk per transcript, which means additional risks discussed in the same earnings call are not captured.
2. Risk selection is sensitive to phrasing and emphasis, leading to different dominant risks being chosen when multiple risks are present.
3. Some summaries are short and miss smaller details, especially when the transcript covers many topics.
4. The model sometimes picks broad categories like (e.g., Market Conditions and Macroeconomic)even when the transcript includes more specific risks.
5. The analysis is based on a limited 500 sample of transcripts, so the extracted risks may not represent the whole dataset.
6. To reduce boilerplate content, the model processes only a selected portion of each transcript (skipping the first 1,500 characters and extracting the following 3,000 characters). As a result, important risk disclosures appearing outside this window may be missed.
7. Accuracy is based on a small manually labeled sample and may not fully generalize to the entire datase.

8.  Knowledge Graph / Network Construction
We built a bipartite knowledge graph linking companies to the dominant risk type extracted from their earnings calls. Each company and each risk type is represented as a node, and edges connect them when a risk is mentioned. The graph also stores useful metadata such as year, confidence, and a short summary. A bipartite setup was chosen because companies only connect to risks, not to each other, making the structure simple and interpretable. This graph helps us see which risks are most widespread across firms and provides the basis for our centrality analysis and insights.

9. Network Analysis
We analyzed the company–risk network using degree centrality to identify the most prominent risks and the companies associated with multiple risk categories.
On the risk side, Market Conditions and Macroeconomic risks showed the highest degree, indicating that these concerns are shared by many companies. This highlights the central role of economic uncertainty in corporate communication. On the company side, most firms are linked to a single dominant risk, while a smaller number of companies connect to multiple risks, suggesting broader exposure or more diverse risk discussions.
We also constructed a risk–risk co-occurrence network, where two risks are connected if they are mentioned by the same company. The sparse structure of this projection shows that most risks tend to appear independently, with only a few pairs—mainly involving broad economic risks—co-occurring across companies.

Overall, the network analysis reinforces the descriptive findings and demonstrates how a relational perspective helps reveal patterns that are not visible from simple frequency counts alone.