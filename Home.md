Welcome to the Prof. wiki!
AI needs knowledge
------------------
-Failure of classical AI: a lot of knowledge is not formalized, expressed with words
-Solution: computer gets knowledge from data, learns from examples

------------------
Machine learning, AI & No free lunch
-Five key ingredients for ML towards AI
1. Lots & lots of data
2. Very flexible models
3. Enough computing power
4. Powerful priors that can defeat the curse of dimensionality
5. Computationally efficient inference
	Optimization problems->right prior is important(no general machine learning)

------------------
Bypasing the curse of dimensionality
-We need to build compositionality into our ML models 
--Just as human languages exploit compositionality to give representations and meanings to complex ideas
-Exploiting compositionality gives an exponential gain in representational power
--Distribute

------------------
Non-distributed representations
CLUSTERING!!
-Clustering, n-grams, NN,RBD SVMs,local non-parametric density estimation & prediction,decision trees...
-Parameters for each distinguishable region
-# of distinguishable regions is linear in # of parameters
->No non-trivial generalization to regions without examples

------------------
The need for distributed representations
-Factor models,PCA,RBMs,Neural Nets,Sparse Coding,Deep Learning,etc
-Each parameter influences many regions, not just local neighbors
-# of distinguishable regions grows almost exponentially with # of parameters
-GENERALIZE NON-LOCALLY TO NEVER-SEEN REGIONS

[Non-mutually ex]

------------------
Each feature can be discovered without the need for seeing the exponentiallyu large number of configurations of the other features
-Consiger a network whose hidden units discober the following features:---
-If each of n feature requires O(k)parameters, nead O(nk) examples
-Non-parameteric methods would require O(nd) examples

------------------
Hidden Units Discober Semantically Meaningful Concepts
-Zhou et al & Torralba, arXiv1412

------------------
Exponential advantage of depth
-Expressiveness of deep networks with piecewise linear activation functions: exponential advantage for depth (Montufar et al ,NIPS 2014)

------------------
Deep learning will work beyond normal Nerual Network

------------------
A Myth is Being Debunked: Local Minima in Neural Nets->Convecxity is not needed
->On the saddle point problem for non-convex optimization
->

------------------
Saddle Points
-Local minima dominate in low-D, but saddle points dominate in high-D
-Most local minima are close to the bottom(global minimum error)
Kernal-. 2D --> Mutiple-D

------------------
Speech recognition:2010-2012
Computer vision:2012-2015(human level)

------------------
Holmdel, New Jersey -> Nvidia BB8

------------------
Ongoing progress:combining vision and natural language understanding:
=> Matching translation:Image Realization
Eg.: Visual question answering

------------------
Deep Learning: Beyond Pattern Recognition, towards AI
-Many researchers believed that neural nets could at best be good at pattern recognition
-And they are really good at it
-But many more ingredients needed towards AI. Recent progress:

------------------
The next frontier:
to reason and answer questions

------------------
Neural Machine Translation : http://104.131.78.120/

------------------
Attention Mechanism for Deep Learning
Papers::ICLR2015,ACL 2015, WMT 2015

End-to-End Machine Translate
Neural MT Contributions from Montreal

------------------
IWSLT 2016 Luong&Manning(2015)
Google-Scale NMT Success

------------------
World cheat
------------------

Some Remaining Challenges
-Towards more autonomous learning 
--Deep unsupervised / generative learning 
--Deep reinforcement learning

-Towards actual language understanding
--Knowledge representation
--Reasoning & memory
--Discoverring higher-level avstractions
--Dialogue & question-answering

------------------
How to make deep learning talk to the huge data themselfs?
Qs from Deep Learning community

------------------
The biggest challenge:
unsupervised learning & learning Commonsense autonomously
-recent progress mostly in supervised DL
-real technical challenges for unsupervised DL
-Potential benefits:
	-Exploit tons of unlabeled data
	-Answer new questions about the variables observed
	-Regularizer - transfer learning - domain adaptation
	-Easier optimization(local training signal)
	-Structured outputs
	-Necessary for RL without given model or domain simulator

------------------
GAN: Generative adversarial networks (Goodfellow et al NIPS 2014)

Random Vector->Generator Network->Fake Image---
											  |=>
Random Index->Training Set      ->Real Image---

Convolutional GANs

------------------


























































































































