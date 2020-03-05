#  Welcome to the Trap-Camera-Wild-Animal-Classification wiki!
## Msc Project

### 1.Instruction

(1) The online prediction website:http://35.221.136.245:5000/static/predict.html

(2) This project studies 22 species of wild animals.

| **No.** | **Animal name** | **Data source** |
| ------- | --------------- | --------------- |
| 1       | elephant        | SER             |
| 2       | wild_boar       | NAC             |
| 3       | gazellethomsons | SER             |
| 4       | squirrel        | NAC, CAL        |
| 5       | hedgehog        | WEL             |
| 6       | guineafowl      | SER             |
| 7       | moose           | NAC             |
| 8       | coyote          | CAL             |
| 9       | bird            | NAC, CAL, WEL   |
| 10      | fox             | NAC, CAL        |
| 11      | giraffe         | SER             |
| 12      | buffalo         | SER             |
| 13      | hare            | NAC             |
| 14      | wildebeest      | SER             |
| 15      | cattle          | NAC,CAL         |
| 16      | skunk           | NAC             |
| 17      | lion            | SER, NAC, CAL   |
| 18      | zebra           | SER             |
| 19      | black_bear      | NAC             |
| 20      | racoon          | CAL             |
| 21      | vehicle         | NA,CAL          |
| 22      | empty           | SER, CAL        |








### 2. Data Sources
All the raw data are collected from http://lila.science/datasets
Four datasets are used for modeling.
| **Dataset**                             | **ZipFile Size**                                             | **Image Pixel**  (width*height) |
| --------------------------------------- | ------------------------------------------------------------ | ------------------------------- |
| Caltech Camera Traps (CAL)              | Images: 105GB    Image-level annotations: 9MB                | 2048*1494                       |
| Wellington Camera Traps (WEL)           | Images: 176GB    Metadata: 4MB                               | 3264*2448                       |
| North American Camera Trap Images (NAC) | Images (1/4): 488GB    Images (2/4): 343GB    Images (3/4): 347GB    Images (4/4): 191GB    Metadata (.json): 44MB | 2048*1536                       |
| Serengeti Snapshot (SER)                | Season 6: 361GB    metadata: 21.2MB  Season 7: 636GB    metadata: 39.1MB  Season 9 (part 1):  432GB  metadata: 47.2MB  Season 9 (part 2):  432GB    Season 10 (part 1): 500GB    metadata: 32.4MB    Season 10 (part 2): 166GB      All metadata (.json): 333MB | 2048*1536                       |




### 3. Code

(1) Data_preparation.ipynb

Prepare the images to the desired sized pixels'  ".npy" format dataset in Python. The purpose is to make the data loading issue easily and quickly. Every time, before modeling, we can load the .npy datasets and then train the model.

(2) AlexNet_S.ipynb  

The proposed model code, which can generate model package including .h5 files and .ckpt file to save the model structure and weights.

(3) Traditional_model.ipynb

Including logistic regression(LR), KNN, SVM, Random Forest Modeling code




### 4. Test Image File

(1) correctly predicted test sample image: 
correct_elephant.jpeg; 
correct_lion.jpg 

(2) wrongly predicted test sample image:
wrong_elephant.jpeg; 
wrong_lion.jpg 

(3) images zipfile:
zipimg.zip  
(contains 4 images: 1 elephant, 1 zebra, 1 giraffe, 1 gazellethomsons)

