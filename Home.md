Welcome to the 2020-LPCVC-Referee wiki!

# Referee Workflow
![](https://github.com/lpcvai/2021-LPCVC-Referee/blob/ec945d429b5367465c5eec1ec068321bacc38099/.github/pictures/workflow.jpg)


### GitHub Actions [Optional]

The team uses GitHub Actions for automatic deployment to the server. This is done by creating a ssh
channel through GitHub, which as a result, run a command on the computer to automatically install. The username,
password, and port is encrypted, and no PR or Fork can trigger a run on the computer.

##### Setting up GitHub Action

![GitHub Action Location](https://github.com/lpcvai/2021-LPCVC-Referee/blob/ec945d429b5367465c5eec1ec068321bacc38099/.github/pictures/github_secret_key.png)    

This page is located under Settings, then Secrets.

You click on New repository secret, and enter the HOST (url to computer), username, password, and port (usually 22).


```
~/scripts/referee.sh
```

This script can be anything. For this purpose, it will run scripts inside the scripts directory in this repository. 

## Using the Referee (2020)

### Starting the Referee Queue

```bash
systemctl start lpcvc.service --user
```

### Seeing the Logs Messages

```bash
systemctl status lpcvc.service --user
```

### Manually Enqueuing Submissions

```bash
touch queue/test.pyz
```
Make sure inside the "LPCVC_SUBMISSION_DIR", that there is a file called test.pyz that meets the requirements of running
the solution.

### Stopping the Referee Queue

```bash
systemctl stop lpcvc.service --user
```


# Levenstein Distance Script (LDCalc.py)
## **Usage**

Requirements can be found in requirements_Levenstein.txt

Import methods from LDCalc

`import LDCalc.py *`

`distanceCalc("realA.txt", "A.txt")`

Distance Calc method will take the ground truth answer text file as the first parameter and the generated answers text file as the second parameter and return the final score of the solution as a float.
## **Method**
The LDCalc.py script will take the answers given per question and evaluate the Levenstein distance between each word in the ground truth answers to each question and every word in the respective answers to each question from the generated answers. Then the Levenstein distance score for each word will be divided by word length to find the score to length ratio for each word. Lastly, the score to length ratios for every word in the answers will be averaged to give the final accuracy score of the generated answers. The final accuracy score will be an error float that will range from 0 to 1, 0 being a perfect set of generated answers, and 1 being a completely inaccurate set of generated answers.
## **Answer Format**
Answers must include all questions given and must also follow the format below:

MULTIPURPOSE: 137 TRAINED PERSONNEL ONLY; 137: TRAINED PERSONNEL ONLY MULTIPURPOSE; 132: MEN; MEN: 132

Questions are specified by the following colon, and answers are separated by semi-colons. All answers and questions are on one line in the .txt file.
## **Sample Output**
**Example Ground Truth Answer:**

10: Emergency Manager; 12: two

**Example Generated Answer:**

10: Emergency Emergency; 12: to

**Example Output from LDCalc.py:**

`The error of the solution is: 0.444444`