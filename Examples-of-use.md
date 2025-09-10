Examples of use

We provide some examples to desmostrate the applicability of the tool to different domains, reading data from different data sources, performing several cleanings, using diverse training algorithms, and some evaluation metrics. 

| Example | Domain | Cleanings | Training algorithm | Evaluation metrics |
| ------- | ------ | --------- | ------------------ | ------------------ |
| Diabetes | Health | No cleaning | SVM | Accuracy |
| Big Mart Sales | Sales prediction| Replace Nulls per average and Mode | Random Forest Regression | Accuracy  |
| Iris classification | Botany | No cleaning |  Random Forest Regression, SVM | Accuracy |
| Purchase Experience Score | Sales Reviews | Replace Null by Median or Text | Linear Regression | Accuracy, MSE, MRSE, R2 |
|  |  |  |  |  |

To evalute the quality of the generated code, we used well-known tools such as [Pylint](https://pypi.org/project/pylint/) and [Radon](https://pypi.org/project/radon/). _Pylint_ provides a **quality score** from 0 to 10, being 0 the worst value and 10 the best code quality evaluation. _Radon_ computes **Cyclomatic complexity (CC)** and **Maintainability index (MI)** metrics. CC measures how many independent paths exist in the code, the more branching logic (e.g., if, for, while, try, etc.), the higher the number, and the harder the code is to understand, test, and maintain. MI is a composite score (from 0 to 100) that estimates how maintainable your code is; the higher the number, the better maintainability. Both metrics complement the quantitative value with a qualitative label from A (the best qualification) to F (the worst). 

The following table presents the results for the three code quality metrics for the provided examples. 

| Example | PyLint score | Cyclomatic complexity | Maintainance index |
| --------| ------------ | --------------------- | ------------------ |
| Diabetes | 9,25 | 1,40 (A) |  97,95 (A) |
| Big Mart Sales | 9,03 | 1,41 (A) | 97,96(A) |
| Iris classification | 8,82 | 1,39 (A) | 97,62 (A) |
| Purchase Experience Score | 8,94 | 1,39 (A) | 97,29 (A)  |
| | |  |  |



