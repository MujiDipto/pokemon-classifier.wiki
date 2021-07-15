# Welcome to the pokemon-classifier wiki!

### Here we will provide a brief high-level overview of how our identifier works.

#### Let's break down the process into three stages:


***
### Stage 1: Training

From [Kaggle](https://www.kaggle.com/lantian773030/pokemonclassification) we collected ~7000 labelled Pokémon images.
These images were used to train our machine learning model.

For those interested: It is a Convolutional Neural Network, we fine-tuned the MobileNet model.

The model learnt features of each Pokémon from these images and associated the name of the Pokémon with each image.

Ok, we promised this would be brief and high-level, so let's leave it as that!

### Stage 2: Classifying a Pokémon

Once the model was trained and tested, it was time for some real-world test!
When an image of a Pokémon is uploaded, the model looks for features it had learnt and tries to find the best match.
This is how our classifier identifies a known Pokémon from an image it had never seen before!

### Stage 3: Finding one's inner Pokémon

Well, we kinda cheated here. This stage is basically the same. The model looks for features from your image and finds the Pokémon with the closest match. Of course, it will not be a good match, which is why in this case we output the top 5 best matches.

Note: This Wiki is still under construction and will be updated periodically. 

