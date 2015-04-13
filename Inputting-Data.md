Currently, Obriareus accepts data though specifically formatted datasets. The parser is fairly particular about what data is inputted, so datasets must be structured in a specific way. Two [sample datasets](Inputting-Data#Sample-Datasets), each inputting the same data, are provided at the bottom of this page for your convenience.

##Placement

Datasets should be placed in a `datasets` folder, located directly inside your working directory. By default, no datasets are shipped with Obriareus, but some [basic datasets](https://gist.github.com/samvbeckmann/3f0ccb85252103066007) are available for you to download and modify as needed. When running the program, input the full name of the dataset you wish to run, including file extentions.

##Elements

###Distributions to Run:

The first line of the dataset is skipped by the interpreter, but should be `# Distributions to Run` or something equally descriptive. The next lines should contain one distribution to run per line. Each distribution run will generate its own output file. The distributions supported by default are Gaussian and Poisson, but more can be added. As in all sections, a blank line should be left after the last dataset to indicate to the interpreter you are finished adding defaultDistributions.

###Budgets:
The next line is skipped by the interpreter, but should be `# Budgets to Run` or something equally descriptive. The next lines should contain one budget per line. Budgets are natural numbers. Each budget will run once for each distribution. The shortened syntax for this is indicated by making the first line under `# Budgets to Run` equal to `*`. The next line should contain the minimum budget. The line after that contains the maximum budget. The final line contains the increment by which the budget increases by. An example can be found in the second dataset above.

###Number of Trials:
The next line is skipped by the interpreter, but should be `# Number of Trials`  or something equally descriptive. The next line contains the number of trials that will be averaged for each algorithm for each budget. We recommend 1000, though when running with high numbers of arms or budgets, it might be necessary to decrease this value in order to achieve timely results Note that the number of trials is a natural number.

###Number of Arms:
The next line is skipped by the interpreter, but should be `# Number of Arms` or something equally descriptive. The next line contains the number of arms that will be used the bandit. Note that the number of arms is a natural number.

###Arm Costs:
The next line is skipped by the interpreter, but should be `# Arm Costs` or something equally descriptive. The next lines should be the costs for each arm, iterating from the first arm through the last arm. There should be the the same number of lines in this section at the number of arms specified in the section before. The shortened syntax for this section is indicated by a `*` in the first line of the section. The next line then contains a single cost, which is applied to all the lines. Note that a cost is a double greater than 0.

###Mean Rewards:
The next line is skipped by the interpreter, but should be `# Mean Rewards` or something equally descriptive. The next lines should be the costs for each arm, iterating from the first arm through the last arm. There should be the same number of lines in this section at the number of arms specified in an earlier section. The shortened syntax for this section is indicated by a `*` in the first line of the section. The next line then contains a distibution to applied to the mean rewards. The accepted notations are `linear`, which spaces the means according to the algorithm.

###Standard Deviations:
The next line is skipped by the interpreter, but should be `# Standard Deviations` or something equally descriptive. The next lines should be the standard deviations for each arm, iterating from the first arm through the last arm. There should be the the same number of lines in this section at the number of arms specified in a previous section. The shortened syntax for this section is indicated by a `*` in the first line of the section. The next line then contains a single standard deviation, which is applied to all the lines. Note that a standard deviation is a double greater than 0.

###Algorithms:
 The next line is skipped by the interpreter, but should be `# Algorithms` or something equally descriptive. The following lines each initialize one algorithm that will be used by the dataset. Initializing an algorithm is done by writing the fully qualified classpath of the class that contains the algorithm. If the algorithm accepts any other arguments, they are given in doubles separated by a comma and a space. The default algorithms and their arguments are detailed below.

## Sample Datasets
```
# Distributions to Run
com.samvbeckmann.obriareus.distributions.Gaussian
com.samvbeckmann.obriareus.distributions.Poisson

# Budgets to Run
50
100
150
200
250
300
350
400
450
500

# Number of Trials
1000

# Number of Arms
10

# Arm Costs
1
1
1
1
1
1
1
1
1
1

# Mean Rewards
.1
.2
.3
.4
.5
.6
.7
.8
.9
1

# Standard Deviations
.3
.3
.3
.3
.3
.3
.3
.3
.3
.3

# Algorithms
com.samvbeckmann.obriareus.algorithms.Greedy
com.samvbeckmann.obriareus.algorithms.EFirst, .1
com.samvbeckmann.obriareus.algorithms.EFirst, .2
com.samvbeckmann.obriareus.algorithms.FKUBE
com.samvbeckmann.obriareus.algorithms.FKDE, 10
com.samvbeckmann.obriareus.algorithms.UCBBV1
com.samvbeckmann.obriareus.algorithms.EProgressive, .1
com.samvbeckmann.obriareus.algorithms.EProgressive, .2
com.samvbeckmann.obriareus.algorithms.LSplit, .5
com.samvbeckmann.obriareus.algorithms.SOAAv, 0
```
```
# Distributions to Run
com.samvbeckmann.obriareus.distributions.Gaussian
com.samvbeckmann.obriareus.distributions.Poisson

# Budgets to Run
*
50
500
50

# Number of Trials
1000

# Number of Arms
10

# Arm Costs
*
1

# Mean Rewards
*
linear

# Standard Deviations
*
.3

# Algorithms
com.samvbeckmann.obriareus.algorithms.Greedy
com.samvbeckmann.obriareus.algorithms.EFirst, .1
com.samvbeckmann.obriareus.algorithms.EFirst, .2
com.samvbeckmann.obriareus.algorithms.FKUBE
com.samvbeckmann.obriareus.algorithms.FKDE, 10
com.samvbeckmann.obriareus.algorithms.UCBBV1
com.samvbeckmann.obriareus.algorithms.EProgressive, .1
com.samvbeckmann.obriareus.algorithms.EProgressive, .2
com.samvbeckmann.obriareus.algorithms.LSplit, .5
com.samvbeckmann.obriareus.algorithms.SOAAv, 0

```
