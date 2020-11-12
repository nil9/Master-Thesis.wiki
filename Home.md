# A Neural Recommender System for Basket Items

![Workflow Diagram](https://github.com/nil9/Master-Thesis/blob/master/workflow.PNG)




                       Fig. 1: Proposed approach workflow


In this thesis, we have used XML Parser, knowledge graph embedding algorithms (Pyke and Conex) and a LSTM model.

TA2RDF/TA2RDF contains all the files necessary to do XML Parsing.

Pyke-KGE_Modified contains Pyke implementations as well as the LSTM, Cosine similarity, Evaluation implementations. Pyke is developed by Dice group of Paderborn University can be found at [Pyke](https://github.com/dice-group/PYKE). We have used Pyke in this thesis.

The description of the files inside the Pyke-KGE_Modified folder is provided according to their sequence as follows:

1. Arithmetic mean of our approach: It is part of the evaluation section where cosine similarity is calculated between a list of 100 predictions from LSTM and the list of all item embedding. Then arithmetic mean is calculated for each set of cosine calculations.

2. BaseLine_Algorithm: Contains the implementation of the Baseline approach.

3. BaseLine_Test_Scenarios: We calculate the prediction performance of BaseLine approach for recall@1,recall@3, recall@20 and recall@50.

4. Conex_Vector_Evaluation: It is part of the evaluation section where cosine similarity is calculated between a list of 15 items and the list of all items present within 100 transactions. Then arithmetic means and standard deviations are calculated for each set of cosine calculations.

5. Improved_Cosine_For_VM: Cosine similarity calculations between predictions from LSTM and the list of all item embedding.

6. Item_embeddings: Stores the Item embeddings from Pyke in a dictionary.

7. LSTM Learning: Implementation for LSTM model.

8. My_model Test Scenarios: We calculate the prediction performance of the proposed approach for recall@1,recall@3, recall@20 and recall@50.
9. Pyke_DBpedia_Original: Contains the implementation of Pyke.

10. Pyke_Vector_Evaluation:  It is part of the evaluation section where cosine similarity is calculated between a list of 15 items and the list of all items present within 100 transactions. Then arithmetic means and standard deviations are calculated for each set of cosine calculations.

11. environment.yml,execute.py, helpert_classes.py, requirements.txt all come along with Pyke's original implementation

ConEx contains all the implementations related to ConEx algorithm. ConEx is developed by Dice group of Paderborn University can be found at: [ConEx](https://github.com/conex-kge/ConEx/). We have used ConEx in this thesis.


The installation details of Pyke and Conex can be found at its respective pages.



To get everything up and running follow these steps:

As the diagram shows, the first step of this project is XML parsing. To run the TA2RDF/TA2RDF, please do

`git clone https://github.com/nil9/Master-Thesis`

Then 

`double click .exe file`

Next, we use knowledge graph embedding algorithms. 

To get Pyke up and running follow the instructions at [Pyke](https://github.com/dice-group/PYKE).

To get Conex up and running follow the instructions at [ConEx](https://github.com/conex-kge/ConEx/).

The LSTM, cosine similarity and all the evaluations are developed inside Pyke environment. Therefore, Pyke environment needs to install to use the neural network implementations.  

To generate the embeddings from Pyke

`run PYKE_DBpedia_Original.ipynb`

To generate the embeddings from Conex

`run reproduce_reported_results_UMLS.py`

Please run the following files in the given order to generate the final learning ratio

`Item_embeddings.ipynb -> LSTM Learning.ipynb -> Improved_Cosine_For_VM.ipynb`

To reproduce results from the baseline algorithm, after the Pyke/ Conex step

`run BaseLine_Algorithm.ipynb`

