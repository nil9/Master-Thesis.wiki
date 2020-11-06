# Neural Recommender System

### ### ## In this thesis we have used XML Parser, knowledge graph embedding algorithms (Pyke and Conex) and a LSTM model.


### ### ## TA2RDF/TA2RDF contains all the files necessary to do XML Parsing.

### ### ## Pyke-KGE_Modified constants Pyke implementations as well as the LSTM,Cosine similarity, Evaluation implementations. Pyke is developed by Dice group of Paderborn University can be found at: [Pyke](https://github.com/dice-group/PYKE). We have used Pyke in this thesis.

### ### ## The description of the files inside Pyke-KGE_Modified folder is provided according to their sequence as follows:

### 1. Arithmetic mean of our approach: It is part of evaluation section where cosine similarity is calculated between a list of 100 predictions from LSTM and the list of all item embedding. Then arithmetic mean is calculated for each set of cosine calculations.

### 2. BaseLine_Algorithm: Contains the implementation of Baseline approach.

### 3. BaseLine_Test_Scenarios: We calculate the prediction performance of BaseLine approach for recallat 1,recallat 3, recallat 20 and recallat 50.

### 4. Conex_Vector_Evaluation: It is part of evaluation section where cosine similarity is calculated between a list of 15 items and the list of all items present within 100 transactions. Then arithmetic means and standard deviations are calculated for each set of cosine calculations.

### 5. Improved_Cosine_For_VM: Cosine similarity calculations between predictions from LSTM and the list of all item embedding.

### 6. Item_embeddings: Stores the Item embeddings from pyke in a dictionary.

### 7. LSTM Learning: Implementation for LSTM model.

### 8. My_model Test Sceneraios: We calculate the prediction performance of the proposed approach for recallat 1,recallat 3, recallat 20 and recallat 50.

### 9. Pyke_DBpedia_Original: Contains the implementation of Pyke

### 10. Pyke_Vector_Evaluation:  It is part of evaluation section where cosine similarity is calculated between a list of 15 items and the list of all items present within 100 transactions. Then arithmetic means and standard deviations are calculated for each set of cosine calculations.

### 11. environment.yml,execute.py, helpert_classes.py, requirements.txt all come along with Pyke's original implementation