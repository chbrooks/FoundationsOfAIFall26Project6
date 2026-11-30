
### Project 6. CNNs and LLMs 

#### Due Dec 14, 11:59pm


**Question 1.** Convolutional Neural Networks

For this question, you should extend the CNN that we developed in Lab 6. Choose at least three experiments to run.
I've provided a potential list here; you can choose your own experiments if you prefer. For each experiment, prepare
a graph that illustrates your results, and place them all in a single PDF, along with a description of your
experiments and findings.

- Change the optimizer to SGD from Adam. Try several different learning rates.
- Remove the MaxPool Layers. How does that affect the size of the Linear layer?
- Change the number of filters in each Conv2D layer.
- Add a third Conv2D block. 
- Train for more epochs. When does overfitting start to happen? How can you tell? 
- Add a dropout layer. Does that help with overfitting?
- Augment the data. Add transforms.RandomHorizontalFlip() and transforms.RandomRotation(10) to train_loader. How
does that affect performance?


**Question 2.** Dungeon Crawl.

One of the fun things you can do with an LLM is have it generate procedural, or roguelike, games for you.
In this question, you should use your favorite coding agent, along with Ollama, to generate a dungeon
crawl game that you can run on your own computer. 

The game should have the following features:
- It should use Ollama along with a locally hosted model.
- It should generate a random map with monsters, treasure and a boss. (ASCII is fine)
- It should use the LLM to generate descriptions of each room.
- The mechanics of how the game works should be deterministic. That is, the code to move
the player between rooms, pick up objects, etc, should not need to call the LLM.

Feel free to make this as fun and clever as you like. Please provide a readme that shows how to run your game.




**Question 3: (Grad students only)** Explainability in LLMs
[This article from HuggingFace](https://huggingface.co/blog/tugrulkaya/explainability-and-trustworthiness) provides
an overview of the state of the art and challenges in explainability in LLMs. Please read it and prepare
a reflection (~1 page) that addresses the following questions:
- Why is explainability such a challenge with LLMs? How does this differ from systems such as rule-based systems or decision trees?
- What does it mean to say that a model's deployed data might differ from its training distribution? Why is this 
a particular problem for LLMs?
- How might an LLM use an external source such as a graphical model to improve explainability?
- One currently popular approach to explainability is "chain of thought." Why might chain of thought
not be sufficient in a high-stakes environment?
- Why might builders prefer to build a pipeline architecture rather than a single monolithic agent in order to improve explainability?


**Question 4: Exam replacement question** Deep Q Learning.

[This tutorial](https://docs.pytorch.org/tutorials/intermediate/reinforcement_q_learning.html) shows 
how to implement Deep Q-learning on a simple cart-pole balancing problem. Update it to use one of the [Atari environments](https://ale.farama.org/environments/) here.
You can use AI tools to help you figure out how to work with all of the different components, but you should write the code yourself.
Include a video that shows your trained agent playing the game successfully.  
