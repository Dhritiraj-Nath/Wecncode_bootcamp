# Train-Test Split Results

To evaluate the performance of the spam email classifier, the model was tested using four different train-test split ratios: **0.1**, **0.2**, **0.3**, and **0.4**. The purpose of this experiment was to observe how changing the amount of training and testing data affects the model's performance.

| Test Size | Training Data | Testing Data | Accuracy |
|------------|---------------|--------------|----------|
| 0.1 | 90% | 10% | 50.00% |
| 0.2 | 80% | 20% | 75.00% |
| 0.3 | 70% | 30% | 66.67% |
| 0.4 | 60% | 40% | 75.00% |

## Analysis

- **Test Size = 0.1:** The model achieved an accuracy of **50.00%**. Since the dataset contains only 20 email samples, the test set consisted of just two emails. A single incorrect prediction significantly affected the overall accuracy, making the result less reliable.

- **Test Size = 0.2:** The classifier achieved **75.00%** accuracy. This split provided a good balance between training and testing data, allowing the model to learn effectively while still being evaluated on a reasonable number of samples.

- **Test Size = 0.3:** The model achieved **66.67%** accuracy. The slight decrease is expected because a larger portion of the dataset was reserved for testing, leaving fewer samples available for training.

- **Test Size = 0.4:** The classifier again achieved **75.00%** accuracy. Although the training set was smaller, the larger test set provided a more representative evaluation of the model's performance.

## Conclusion

This experiment demonstrates that the performance of a machine learning model is influenced by the train-test split ratio. Very small test sets can produce unstable accuracy scores because each prediction has a significant impact on the final result. Larger test sets generally provide a more reliable evaluation, although they reduce the amount of data available for training. Overall, the spam classifier achieved its best performance with **0.2** and **0.4** test sizes, both producing an accuracy of **75.00%**.
