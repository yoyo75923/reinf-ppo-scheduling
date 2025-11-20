# CPU Scheduling with Deep Reinforcement Learning

## Introduction

Hello,this is our project for the os course(MA3105)
GLY Satvik, Siddhartha reddy, Pravesh Tiwari,Aryaman,Harsh Upadhayay

To replicate results, the following steps are detailed below:
1) Environment setup
2) Custom gym environment
3) Generate synthetic data
4) Train PPO reinforcement model
5) Evaluate results


## Environment Setup
We used the Anaconda package manager for this project.  Install required packages with the following:
``` 
conda env create -f environment.yml
```

## Custom Gym Environment
This project required the implementation of a custom Gymnasium environment.  This needs to be installed with the following:
```
pip install -e gym_env
```

## Generate Synthetic Data
We used synthetic data to simulate processes arriving in the ready queue of the kernel.  This synthetic data was generated randomly using the file `make_dataset.py`.  This file takes the following parameters from the command line:

`-n` - number (integer) : the number of processes to simulate

`-mi` - max instructions (integer) : the maximum number of instructions any process can have

`-ma` - maximum arrival time (integer) : the latest time unit a process can arrive

`-d` - distribution ('n'|'u'|'f'|'cs') : the type of statistical distribution to use to generate number of instructions.  The strings correspond to (Normal, Uniform, Fischer(F), Chi-Squared).

`-s` - seed (integer) : seed for intantiation of random generator

`-f` - filename (string) : filename to save generated data to

`-dir` - data directory (string) : path to data directory 

The datasets used to train our PPO model can be replicated with the bash script `make_training_data.sh`

To generate custom data, use `python make_dataset.py [options]`

Data will follow the format seen in `dataset/example_data.csv`

## Train PPO Model
The training process we used can be replicated with the following code:
```
python priority_prediction/train_ppo_priority_scheduler.py
```

The model weights for the actor model will be saved to `model_weights/ml_priority_scheduler.py`

An basic example for training can be seen at `priority_prediction/run_ppo_example.py` 

## Evaluate Results
Three test suites were generated for the evaluation of the model. To generate these test files, run the command 
```
bash make_testing_data.sh
```

- Test 1 contains datasets of increasing number of tasks.
- Test 2 contains datasets of varying statistical distribution.
- Test 3 contains datasets of increasing average burst time of processes.


The following algoritms were used to compare against the PPO priority scheduler:
- First in First Out (FIFO)
- Multilevel Queue (MLQ)
- Round Robin (RR)
- Completely Fair Scheduler (CFS)

The following statistics are tracked for each algorithm:
- CPU Utilization
- Throughput
- Average Turnaround Time
- Average Waiting Time
- Average Response Time
- Overhead

Code to generate tabulated results is ;ocated within the jupyter notebook `results_report.ipynb`, and tables are saved to `results/test#`

Figure generation code is contained within `plot figures.ipynb`

