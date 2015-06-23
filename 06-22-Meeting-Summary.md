#### Overview
Apply GAs (with a given objective function), and subsequently other algorithms, to the ~2,000 compound search space of compounds whose elastic constants have already been computed in VASP. The performance of an algorithm can be benchmarked with the already calculated values. If successful, the guessing algorithm(s) can be projected to the search space of the several thousand compounds whose elastic constants are yet to be calculated, in order to wisely select which compounds may be most promising to simulate. 

#### Patrick's Modules
##### 1) Define the desired behavior of a compound, and the constraint metrics that will be used to express it. 
In the case of the water-splitting paper, the analogue to this module would be the particular band gap and band edge values characteristic of a desirable water-splitting compound. For the elastic constants, these constraints could pertain to something like a bulk modulus range of interest, or an element of the stiffness tensor. 

##### 2) Parameterize the search space candidates
This involves the 'labeling' of each candidate compound, and should reflect the structure in some way such that offspring generation/mutations are both physical and easily expressed. 

##### 3) Build a functioning algorithm
It seems we'll be starting with a genetic algorithm (likely inspired by Anubhav's modified pyevolve GA), with the prospect of other interpolation/commercial techniques later on. 

#### Collaborative workflow
Our team will use GitHub for code collaboration as well as general communication when possible, via three main channels:

1) *GitHub Issues* - We should use Issues for open discussion that is not connected to a proposed addition of / change to code.

2) *Pull Requests* - When a question/issue pertains to code, let's attempt to (if only partially) answer/resolve it through adding/changing code/tests/comments and submitting a GitHub Pull Request. Be sure to *fork* the repository and commit changes in a new branch (i.e. not *master*) before pushing your branch and submitting the pull request.

3) *GitHub Wiki* - The discussions attached to Issues and Pull Requests should serve as readable/searchable historical records of our decisions, especially after they are closed or merged, respectively. However, we should also use the Wiki to organize and summarize key decisions and information. We should also use the wiki to house records of "done" discussions (e.g. minutes from in-person meetings).

#### Upcoming
Meeting on Friday 06/26