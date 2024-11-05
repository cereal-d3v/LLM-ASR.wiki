steps to train and test data:

1. ssh into npl01 -> `ssh npl01` 
 * fill in your CCI (NLUG) password when prompted
 * fill in rpi cci duo mobile MFA code 

2. run the following command: ` salloc -N 10 -p npl —gres=gpu:8 -t 360`
    1. t = time
    2. p = partition
    3. N = number of nodes (i.e. 10)
    4. --gres=gpu: = number of GPUs (i.e. 8)
    5. max time is 360 mins
    6. Example output from running command:
	     salloc: Pending job allocation 1092806
             salloc: job 1092806 queued and waiting for resources
             salloc: job 1092806 has been allocated resources
             salloc: Granted job allocation 1092806
             salloc: Waiting for resource configuration
             salloc: Nodes npl21-30 are ready for job
3. ssh into each node that is ready (i.e. in a new terminal ssh npl21, ..., ssh npl30
3. squeue
4. accelerate launch —num_processes=8 generate.py
 ex. salloc -N 5 -p npl-2024 —gres=gpu:8 -t 360
        - [ ] if trained on 40k samples with 36 batch size then 40,000/36/(8 * 5)
        - [ ] npl-2024 is the most recent
