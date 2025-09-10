Examples of use

We provide some examples to desmostrate the applicability of the tool to different domains, reading data from different data sources, performing several cleanings, using diverse training algorithms, and some evaluation metrics. 

| Example | Domain | Cleanings | Training algorithm | Evaluation metrics |
| ------- | ------ | --------- | ------------------ | ------------------ |
| Diabetes | Health | No cleaning | SVM | Accuracy |
| Big Mart Sales | Sales prediction| Replace Nulls per average and Mode | Random Forest Regression | Accuracy  |
| Iris classification | Botany | No cleaning |  Random Forest Regression, SVM | Accuracy |
| Purchase Experience Score | Sales Reviews | Replace Null by Median or Text | Linear Regression | Accuracy, MSE, MRSE, R2 |
|  |  |  |  |  |

To evalute the quality of the generated code, we used well-known tools such as [Pylint] (https://pypi.org/project/pylint/) and [Radon](https://pypi.org/project/radon/). _Pylint_ is a static code analyser for Python that provides a **global evaluation score** based on the evaluation of several code quality factors (good practice metric violation, convention for coding standard violation, warning for stylistic problems or minor programming issues, error for important programming issues, and fatal errors which prevented further processing). Pylint provides a score from 0 to 10, being 0 the worst value and 10 the best code quality evaluation. 
_Radon_ is a Python tool that computes various metrics from source code, including **Cyclomatic complexity** and a **maintainability index**. CC represents the cyclomatic complexity of a code block; code blocks are classes (C), functions (F), or methods (M); it measures how many independent paths exist in the code — in other words, how complex the control flow is. The more branching logic (e.g., if, for, while, try, etc.), the higher the number, and the harder the code is to understand, test, and maintain. MI is a composite score (from 0 to 100) that estimates how maintainable your code is; it is based on three main factors: Cyclomatic Complexity, lines of code, and Halstead Volume (a complexity metric based on operators and operands, the higher the number, the better maintainability). Both metrics complement the quantitative value with a qualitative label from A (the best qualification) to F (the worst). 

The following table presents the results for the three code quality metrics for the provided examples. 

| Example | PyLint score | Cyclomatic Complexity | Maintainance Index |
| --------| ------------ | --------------------- | ------------------ |
| Diabetes | 9,25 | 1,40 |  97,95 |
| Big Mart Sales | 9,03 | 1,41 | 97,96 |
| Iris classification | 8,82 | 1,39 | 97,62 |
| Purchase Experience Score | 8,94 | 1,39 | 97,29  |
| | |  |  |



