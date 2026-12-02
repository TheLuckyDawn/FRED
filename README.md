# FRED
Football Rankings for Expert Drafting, or F.R.E.D., is a project for COMP560 that goes through and compares different heuristics/algorithms against ESPN's ADP to see if they would've performed better in the 2025 season.

## Data Used
Draft Ranking data comes from ESPN, which is publicly available on their website below:
https://g.espncdn.com/s/ffldraftkit/25/NFL25_CS_PPR300.pdf?adddata=2025CS_PPR300 

Week by Week Data:
https://github.com/hvpkod/NFL-Data, which is derived from the NFL directly. It made it easier to download this way.

Full Compiled Season Data came from Pro Football Reference using their "Scrimmage Statistics" tab, and making it into a CSV file. The link is below for 2025:
https://www.pro-football-reference.com/years/2025/scrimmage.htm
And for 2024:
https://www.pro-football-reference.com/years/2024/scrimmage.htm

## Set Up
To replicate results shown in the presentation, you can change the "ALG_TYPE" constant in main.py to be one of the five algorithms I showed in the paper: RANDOM, WEIGHTED_RANK, TRAIN (for the gradient descent algorithm), ADP, or GREEDY. Ensure that it remains the Enumerable type that is declared in FRED.py, AlgorithmType. There is one more Algorithm type, PREDETERMINED_WEIGHTS, but this is only intended for use with TRAIN's weights and does not have any way to input the weights yourself easily.

If you wish to run one season, uncomment all the print statements in main.py and set MAX_SIM = 1. Otherwise, you can leave the code as is to run the 50 time sim as described in the paper.

To run the program, you simply can run main.py, and you should see the outputs in the console similarly formatted to how they were in the presentation (if you are running one season) and on my machine.

## The Paper
The conference paper is contained within example_paper.pdf.
