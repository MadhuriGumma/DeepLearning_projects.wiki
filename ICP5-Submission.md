1.	Question: Firstly, change the dataset being used in the use case explain in the class.
Answer: I changed the dataset to a text which contains “Alice in wonderland story”
2.	Question: Write down the code to save the graph then plot the graph in tensor board
Answer: I have defined a FileWriter and SummaryWriter in tensor board where the overall Summary is written to file path “./graphs/rnn” and SummaryWriters over loss and accuracy are merged and written to the above file path. This writer is attached to the graph after the session has been initialized and the parameters are running on the variables to give output.

my_writer = tf.summary.FileWriter("./graphs/rnn")

with tf.Session() as session:
    session.run(init)
    my_writer.add_graph(session.graph)

my_writer.add_summary(smm,step)
and finally, summary is written at each “display_step” for all the “training_iterations”
![](https://github.com/MadhuriGumma/DeepLearning_projects/blob/master/ICP5/Documentation/graph_ICP5.png)
 
3.	 Question: Write down the code to save accuracy and loss then plot accuracy and loss in tensor board
Answer:  loss_summary = tf.summary.scalar("loss", cost)
acc_summary = tf.summary.scalar("accuracy", accuracy)

The code is explained above
![](https://github.com/MadhuriGumma/DeepLearning_projects/blob/master/ICP5/Documentation/lossandaccuracy.png)
 
4.	Question: Change the parameters like Learning rate change the n_input and n_hidden parameters and plot the result to see the change, also see the printed version changed.
Answer: I have changed the parameters of n_hidden and n_input which speak about the number of layers and the no. of words that it considers in each stride like 3 or 4 which are changed to 1024 and 4 from what is given in inClass.

5.	Change the optimizer and plot to see the result
I have changed the optimizer to AdadeltaOptimizer is an algorithm for gradient-based optimization that does just this: It adapts the learning rate to the parameters, performing larger updates for infrequent and smaller updates for frequent parameters. For this reason, it is well-suited for dealing with sparse data. 
optimizer = tf.train.AdadeltaOptimizer(learning_rate=learning_rate).minimize(cost)
6.	Change the code from one stack LSTM to two-layer stack LSTM then see the result
rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])

It increases the accuracy of the current Single -Layer stacked LSTM(Long term short memory)
