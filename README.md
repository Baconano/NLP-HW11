# Homework 11: Information Retrieval Analysis

## 1. Implementation Description
The information retrieval system was developed to process the **Twenty Newsgroups Dataset**, a collection of approximately 20,000 Usenet messages across 20 topics. The implementation followed a standard IR pipeline:

* **Preprocessing**: To ensure the data was readable and free of noise, a cleaning step was implemented to strip HTML tags using regular expressions.
* **Tokenization**: The text was converted to lowercase, punctuation was removed, and the content was split into individual word tokens.
* **Indexing**: A recursive directory traversal (`os.walk`) was used to navigate the subfolder structure of the dataset. An inverted index was constructed where each unique term maps to a sorted postings list containing document IDs and term frequencies.
* **Retrieval Logic**:
    * **Boolean Retrieval**: Handles two-term AND queries by performing a set intersection of the postings lists for the query terms.
    * **Ranked Retrieval**: Implements a Vector Space Model using **tf-idf** (Term Frequency-Inverse Document Frequency). The relevance score for each document is calculated as the sum of the tf-idf weights of the query terms found in that document.

## 2. Discussion of Findings and Results
* **The Impact of Preprocessing**: The Twenty Newsgroups dataset contains significant "web noise," including email headers and HTML markup. Without stripping these tags, the system would index irrelevant terms like "href" or "html," which would negatively impact the accuracy of the ranked results.
* **Boolean vs. Ranked Precision**: Boolean retrieval is highly effective for finding exact matches (e.g., specific document numbers) but is binary—it does not account for the importance of the terms.
* **TF-IDF Effectiveness**: The tf-idf scoring successfully prioritized documents that were topically relevant. For instance, a search for "graphics" ranked documents from the `comp.graphics` folder much higher than documents where the word appeared incidentally, because the term is more "informative" in those specific contexts.

## 3. Retrieval Examples

### Boolean Query
* **Query**: `['atheism', 'religion']`
* **Results**:
    * `Data/20_newsgroups/alt.atheism/51060`
    * `Data/20_newsgroups/alt.atheism/51120`
    * `Data/20_newsgroups/alt.atheism/51122`
    * `Data/20_newsgroups/alt.atheism/51129`

### Ranked Query (Top 5)
* **Query**: `['computer', 'graphics']`
* **Top Documents**:
    1.  **Score: 326.4822** | `Data/20_newsgroups/comp.graphics/38851`
    2.  **Score: 321.7737** | `Data/20_newsgroups/comp.graphics/38377`
    3.  **Score: 217.0239** | `Data/20_newsgroups/comp.graphics/38778`
    4.  **Score: 161.2185** | `Data/20_newsgroups/comp.windows.x/68012`
    5.  **Score: 103.4556** | `Data/20_newsgroups/comp.graphics/38376`

## 4. Conceptual Questions

### (a) Difference between Boolean and Ranked Retrieval?
Boolean retrieval is a binary system that uses logical operators (AND, OR, NOT) to include or exclude documents; it treats all matching documents as equally relevant. Ranked retrieval uses statistical measures (like tf-idf) to determine the *degree* of relevance, allowing the system to sort results from most to least relevant.

### (b) When is tf-idf ranking more useful than Boolean retrieval?
Tf-idf is more useful in open-ended or "free-text" search scenarios where the user provides keywords rather than strict logical constraints. It is especially superior when the dataset is large, as it prevents the user from being overwhelmed by an unordered list of results, instead presenting the most "meaningful" matches at the top.
