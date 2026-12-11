# Sowmya_Nalini_Koppolu_AI_For_Business_Portfolio
Applied AI for Business Learning Portfolio – Hands-On Projects
**Sowmya Nalini Koppolu**<br>

## Reflection<br>
## Reflection<br>
<br>
### What I Learned Across All Modules<br>
This course gave me a practical, end-to-end understanding of how machine learning is used to solve business and technology problems. Before this course, I thought of machine learning mostly as picking an algorithm and running it. I now see that the algorithm is only one part of a larger process: defining the problem, collecting and preparing data, choosing how to measure success, training and comparing models, tuning them, and explaining the results to people who will act on them. Each module added a new tool to that process.<br>
<br>
**Project 1 – Chapter 1: Machine Learning Review**<br>
This module built the foundation for everything that followed. I reviewed the main types of machine learning: supervised learning (learning from labeled examples), unsupervised learning (finding patterns in unlabeled data), semi-supervised learning, and reinforcement learning. I also learned the difference between batch learning and online learning, and between instance-based and model-based learning. The most important lesson was about the main challenges in ML: too little training data, data that doesn't represent the real world, poor-quality data, irrelevant features, overfitting, and underfitting. I learned that a model is only as good as the data behind it, and that we need a separate test set to estimate honestly how a model will perform on new data.<br>
<br>
**Project 2 – Chapter 3: Classification**<br>
In this module I built models that sort data into categories. I learned how to train a binary classifier and then extend it to multiclass problems. The biggest takeaway was that accuracy can be very misleading, especially when one class is much more common than the other. I learned to use the confusion matrix to see exactly what kinds of mistakes a model makes, and to use precision, recall, and F1-score to measure performance. I also learned about the precision/recall trade-off: raising the decision threshold makes a model more cautious but causes it to miss more positive cases. Using ROC curves and the AUC score, I compared classifiers in a more complete way than accuracy alone allows.<br>
<br>
**Project 3 – Chapter 5: Support Vector Machines**<br>
This module introduced support vector machines, which find the decision boundary that leaves the widest possible margin between classes. I learned the difference between hard margin and soft margin classification, and how the C hyperparameter controls the balance between a wide margin and fewer training errors. I also learned how kernels, such as the polynomial and Gaussian RBF kernels, let SVMs handle data that cannot be separated by a straight line, without manually creating new features. I also saw why feature scaling is essential for SVMs, since unscaled features can distort the margin and hurt performance.<br>
<br>
**Project 4 – Chapter 6: Decision Trees**<br>
In this module I worked with decision trees, which make predictions by asking a series of yes/no questions about the features. I learned how the CART algorithm chooses the best split using Gini impurity or entropy, and how to visualize a trained tree to see exactly how it makes decisions. This made it clear why decision trees are called "white box" models: their logic is easy to explain to non-technical stakeholders. I also learned that trees overfit easily if they grow too deep, and that hyperparameters such as max_depth, min_samples_split, and min_samples_leaf act as regularization to keep the model general. Finally, I learned that trees are sensitive to small changes in the training data, which helps explain why ensemble methods like Random Forests are so popular.<br>
<br>
**Project 5 – Chapter 8: Dimensionality Reduction**<br>
This module covered the "curse of dimensionality": as the number of features grows, data becomes sparse and models become slower and more likely to overfit. I learned how Principal Component Analysis (PCA) finds the directions that capture the most variance in the data and projects the data onto fewer dimensions. I used the explained variance ratio to decide how many components to keep, often keeping about 95% of the variance with far fewer features. I also saw how dimensionality reduction can speed up training, reduce storage needs, and make high-dimensional data possible to visualize in two or three dimensions. I also learned that compression always loses some information, so it should be checked against model performance.<br>
<br>
**Project 6 – Chapter 10: Artificial Neural Networks**<br>
This module introduced deep learning. I learned how artificial neurons and perceptrons work, how they combine into multilayer perceptrons (MLPs), and how backpropagation uses gradient descent to adjust the network's weights. Using Keras and TensorFlow, I built neural networks with the Sequential API and experimented with the number of hidden layers, the number of neurons, activation functions such as ReLU and softmax, loss functions, optimizers, learning rates, and the number of epochs. I learned to read training and validation curves to spot overfitting, and to use techniques like early stopping to keep the best version of the model. This module showed me both the power of neural networks and how much careful tuning they need.<br>
<br>
**Project 7 – Chapter 16: Natural Language Processing**<br>
In the final module I applied machine learning to text, one of the most common types of business data. I learned how raw text must be cleaned, tokenized, and converted into numbers before a model can use it. I worked with ideas such as word embeddings and recurrent neural networks, which let models capture the meaning and order of words rather than treating them as isolated tokens. I also learned how NLP models are used for tasks like sentiment analysis, text classification, and text generation, and I was introduced to the attention mechanisms that power modern Transformer-based language models. This module connected the course to the generative AI tools that are now changing how businesses work.<br>
<br>
### Skills I Developed<br>
**Technical skills:**<br>
- **Python programming for data science:** writing code in Jupyter/Google Colab notebooks with NumPy, Pandas, Scikit-Learn, TensorFlow, and Keras<br>
- **Data exploration:** loading datasets, checking data types, summarizing statistics, finding correlations, and spotting outliers before modeling<br>
- **Data preprocessing:** handling missing values, removing duplicates, encoding categorical variables, scaling features with StandardScaler and MinMaxScaler, and building reusable preprocessing pipelines<br>
- **Model building:** training linear models, logistic regression, SGD classifiers, support vector machines, decision trees, and neural networks<br>
- **Model evaluation:** using train/test splits, k-fold cross-validation, confusion matrices, precision, recall, F1-score, ROC curves, and AUC to measure performance honestly<br>
- **Model tuning:** using GridSearchCV and RandomizedSearchCV to search for the best hyperparameters, and using regularization, tree-depth limits, and early stopping to prevent overfitting<br>
- **Dimensionality reduction:** applying PCA and using explained variance to choose the right number of components<br>
- **Deep learning:** designing, compiling, training, and evaluating neural networks, and reading learning curves to diagnose problems<br>
- **Natural language processing:** preparing and vectorizing text data and building models that learn from language<br>
- **Data visualization:** creating histograms, scatter plots, heatmaps, confusion matrix plots, decision tree diagrams, ROC curves, and training-history charts with Matplotlib and Seaborn<br>
<br>
**Professional skills:**<br>
- **Problem framing:** turning a business question into a clear ML task with a measurable goal<br>
- **Critical thinking:** questioning results, checking for data leakage, and not trusting a single metric<br>
- **Documentation:** writing clear markdown explanations and comments so others can follow and reproduce my work<br>
- **Communication:** explaining technical results in plain language for non-technical audiences<br>
- **Persistence and debugging:** working through errors, version issues, and unexpected results until the code ran correctly<br>
<br>
### How These Projects Prepare Me for Real-World ML Tasks<br>
These projects closely follow the workflow used by data scientists and ML engineers in industry. Real projects rarely start with clean data and a clear question. They start with a business need, such as reducing customer churn, detecting fraud, forecasting demand, or understanding customer feedback, and the data is usually incomplete and messy. Practicing the full process, from exploration to final evaluation, has prepared me to handle that kind of uncertainty.<br>
<br>
One of the most valuable lessons is that the right evaluation metric depends on the business cost of mistakes. In fraud detection or medical screening, missing a true case (low recall) can be far more costly than a false alarm. In a spam filter or marketing campaign, too many false positives (low precision) can annoy customers or waste money. Knowing how to choose and explain the right metric will help me build models that actually serve the organization's goals, not just ones that score well on paper.<br>
<br>
I also learned that the most accurate model is not always the best choice. In real organizations, interpretability, speed, cost, and maintainability matter. A decision tree that managers can understand and trust may be more useful than a slightly more accurate neural network that no one can explain. Techniques like PCA show how to make models faster and cheaper to run, which matters when working with large datasets in production.<br>
<br>
The course also prepared me for the direction AI is moving in business. Neural networks and NLP are the foundation of today's generative AI tools, chatbots, recommendation systems, and document-analysis systems. Understanding how these models are built and trained helps me use them more effectively and critically. I can recognize their limitations, ask the right questions about the data behind them, and judge when their outputs can be trusted.<br>
<br>
Finally, building this portfolio has given me concrete evidence of my skills. Each project shows that I can take a dataset, apply an appropriate ML technique, evaluate it properly, and explain the results. These are the skills employers look for in roles such as data analyst, business analyst, ML engineer, and AI specialist. I am confident that this foundation will let me keep learning new tools and contribute to data-driven decision-making in my future career.<br>
**How these projects prepare me for real-world ML tasks:**<br>
These projects mirror the steps of real machine learning work: understanding the business goal, preparing messy data, comparing several models, tuning the best one, and explaining the results clearly. I now know how to choose evaluation metrics that fit the business cost of mistakes, how to avoid overfitting, and how to document my work in reproducible notebooks. Together, these skills prepare me to contribute to data-driven projects and to communicate model results to both technical and non-technical stakeholders.<br>

## AI Statement<br>
Throughout this course, I used generative AI tools, including [ChatGPT / Claude / Gemini / GitHub Copilot], as a learning assistant and study partner rather than as a replacement for my own work. When I had trouble with a concept, such as the precision/recall trade-off, how SVM kernels work, how PCA chooses its components, or how backpropagation updates a neural network's weights, I asked AI to explain it in simpler terms or with a different example until I understood it. While coding in Google Colab, I used AI to help interpret error messages, debug problems such as mismatched array shapes or library version conflicts, and suggest cleaner or more efficient ways to write my Python code. I also used it to brainstorm which evaluation metrics and visualizations would best show my results, and to improve the clarity and grammar of my written explanations and of this portfolio README. I did not copy AI output without checking it. I ran and tested every piece of suggested code, compared the AI's explanations with the course textbook and lecture materials, and corrected the AI when its answers were wrong or didn't fit my dataset. The data analysis, model choices, interpretation of results, and conclusions in these projects are my own. Using generative AI this way helped me learn faster and work more efficiently. It also taught me an important real-world skill: AI is a powerful tool, but its output must always be checked, understood, and used responsibly.<br>

## Projects Completed in This Course<br>
- Project 1 Chapter 1: Machine Learning Review<br>
- Project 2 Chapter 3: Classification<br>
- Project 3 Chapter 5: Support Vector Machines<br>
- Project 4 Chapter 6: Decision Trees<br>
- Project 5 Chapter 8: Dimensionality Reduction<br>
- Project 6 Chapter 10: Artificial Neural Networks<br>
- Project 7 Chapter 16: Natural Language Processing<br>

## Link to the Project Notebooks<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1C2J5qLUAvNf5L0YgJXaAe2_9sSr-XBwP?usp=sharing)<br>
