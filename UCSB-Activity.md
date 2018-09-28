The goal of the first attempt was to design a supervised method to estimate probabilities of actively flowing supraglacial streams and glacio-hydrological features such as crevasses, slush, and ice in high-resolution multispectral WorldView2 satellite imagery collected over the Greenland ice sheet ablation zone on July 2012.
 
Firstly, 565 windows of 25 × 25 pixels were defined in the in the WorldView2 satellite imagery. The defined 565 regions of interest (ROI’s) were consisted of six classes:
1.	Large river (170 ROI’s)
2.	Lake (28 ROI’s)
3.	Small river (139 ROI’s)
4.	Crevasse (35 ROI’s)
5.	Dust/slush (37 ROI’s) 
6.	Ice/slush (156 ROI’s)

For each ROI (25 × 25 pixels) that we defined in the WorldView2 satellite imagery, we extracted the mean and standard deviation of the following 21 features:
* Multi-spectral signatures (8 features) 
* Modified normalized difference water index (MNDWI) (one feature) 
* Gaussian filtering in four scales (four features)
* Morphological transformation (six features)
* Phase congruency (one feature)
* Hessian (one feature) 

Therefore, a set of 42-D feature vectors was generated for each ROI. Then, we used the Neural Network Pattern Recognition app in MATLAB https://www.mathworks.com/help/deeplearning/gs/classify-patterns-with-a-neural-network.html to classify input data into a set of target categories. Input data to the Network were 565 42-D feature vectors and the target data of the Network were 6 classes of large river, lake, small river, crevasse, dust/slush, ice/slush.
Input vectors and target vectors were randomly divided into three sets as follows:
* 70% are used for training.
* 15% are used to validate that the network is generalizing and to stop training before overfitting.
* The last 15% are used as a completely independent test of network generalization.

After we trained the Network, we evaluated the performance of the Network on some test areas of 50 × 50 pixels. The output probabilities indicated the high accuracy of the trained Network in detection of large river, lake, and small river.
