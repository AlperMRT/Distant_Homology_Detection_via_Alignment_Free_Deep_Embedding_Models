Distant Homology Detection via Alignment-Free Deep Embedding Models

Summary: This project aims to propose embedding based deep learning approach to detect
if the protein sequences are from same family or not. Pfam-A.seed dataset is used. 3 main test cases are generated: First the dataset is filtered with only the not homologs and distant homologs(identity score is up to 30%). The aim of this case is to see if the model is able to learn distant homologs and detect them from test-set. Second case is working with full data; model is both trained and tested with full data(no filter). The goal is to see the generalization capacity of the model. The final case is making the most difference: Training with full data but testing with filtered data(again non-homologs and homologs with identity score is up to 30%). The aim of this case is to see if the model is able to detect distant homologs with the knowledge of general homology information. For filtering, Global Alignment algorithm is used. Global Alignment, Local Alignment and K-mers are also used to compare the model's results with the traditional algorithms.

Key Features:

    Embedding Extracction: Uses ESM-2(8M) for biological feature extraction.
    
    Distant Homologs: Filtered with Global Alignment to get non-homologs and homologs with identity 
    score is up to 30%

    Balanced and High Quality Dataset: Pfam-A.seed

Project Structure:
    
    data: Contains Pfam-A.seed (full data), pfam_pairs.csv(filtered data), X_embeddings.npy 
    and y_labels.npy (npy files are the embeddings of filtered data. If not in this folder,
    please put them manually as ipynb file reads embedding from that path)

    filtering.ipynb: Filter the full data with Global Alignment algorithm. Generate a csv 
    file(pfam_pairs.csv) and save it to data folder 

    embedding_extraction.ipynb: With using filtered data, extract the embeddings.

    train_filtered_data.ipynb: Using the generated embeddings, process train-test-comparison 
    operations for filtered data.

    full_data.ipynb: Extract the embeddings of full data. Then using those embeddings, process
    train-test-comparison operations for case 2 and case 3.

Run-Flow:

    1) filtering.ipynb
    2) embedding_extraction.ipynb
    3) train_filtered_data.ipynb
    4) full_data.ipynb

Results: Mainly AUC-ROC is used to evaluate the success of model/algorithms

    Our Model: 
        1) Trained and Tested with Filtered Data: 0.9925 AUC
        2) Trained and Tested with Full Data: 0.9948 AUC
        3) Trained with Full Data and Tested with Filtered Data: 0.9901 AUC

    Global Alignment: 
        1) Trained and Tested with Filtered Data: 0.9926 AUC
        2) Trained and Tested with Full Data: 0.9918 AUC
        3) Trained with Full Data and Tested with Filtered Data: 0.9826 AUC

    Local Alignment: 
        1) Trained and Tested with Filtered Data: 0.9935 AUC
        2) Trained and Tested with Full Data: 0.9917 AUC
        3) Trained with Full Data and Tested with Filtered Data: 0.9825 AUC

    K-mers: 
        1) Trained and Tested with Filtered Data: 0.8438 AUC
        2) Trained and Tested with Full Data: 0.8954 AUC
        3) Trained with Full Data and Tested with Filtered Data: 0.7711 AUC

Limitations:
    
    Although data size is large and positive examples are well-defined, it is over-qualified and
    easily seperable (non-homologs are too easy to classify).
    
    Instead of Global Alignment, another algorithm must be used to filter the data

Conclusion:This project shows that embedding based deep learning approaches are efficient and has less time complexity than the traditional algorithms like Global Alignment and Local Alignment. With some improvements, deep learning approaches can be used in such cases.

Contact: Developed by Hacettepe University Artificial Intelligence Engineering Students

Alper Mert 2200765029 

Muhammet Batuhan Doğan 2210765004

Assistant/Supervisor: Görkem Akyıldız
            
To contact about project: b2200765029@cs.hacettepe.edu.tr
