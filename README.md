📊 Sentiment Analysis with Neural Networks (IMDB Reviews)

📌 Overview
This project builds a Recurrent Neural Network (RNN) to classify IMDB movie reviews as positive or negativeusing natural language processing techniques.

❓ Research Question
Can a neural network accurately classify sentiment in movie reviews, and what level of accuracy can be achieved?

⚙️ Techniques Used
	•	Text preprocessing (cleaning, tokenization)
	•	Padding & sequence standardization
	•	Word embeddings
	•	Bidirectional LSTM (RNN)
	•	Dropout (overfitting prevention)

🧠 Model Architecture
	•	Embedding Layer (100 dimensions)
	•	Bidirectional LSTM (128 units)
	•	Dropout Layer
	•	Dense Layer (64 neurons)
	•	Output Layer (Sigmoid activation)

📈 Results
	•	Test Accuracy: ~75%
	•	Balanced performance using early stopping and dropout

📁 Project Structure
	•	notebooks/ → model development
	•	report/ → full written analysis

🚀 Tools & Libraries
	•	Python
	•	TensorFlow / Keras
	•	Pandas, NumPy
	•	Matplotlib / Seaborn

📌 Key Takeaways
	•	RNNs are effective for sentiment analysis
	•	Proper preprocessing significantly improves performance
	•	Overfitting must be controlled (dropout + early stopping)
