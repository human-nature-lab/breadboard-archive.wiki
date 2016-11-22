###The AMT dialog allows you to submit Human Intelligence Tasks (HITs) to Amazon Mechanical Turk. 

Before using the AMT dialog, you will have to properly configure breadboard, please refer to [the section on Amazon Mechanical Turk](Amazon-Mechanical-Turk) for a guide.

To submit a HIT to AMT fill out the form in the AMT dialog and click the "Submit AMT Task" button:

| Parameter                      | Description |
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
| Title                          | This should be a short (< 128 characters), descriptive, title to identify the task. | 
| Description                    | This is a general description of the HIT and should give the worker any information they need to know before accepting the HIT, including the approximate length of the task. |
| Reward                         | This is the amount, in US Dollars, that the workers will receive on completion of the task. This does NOT include any bonus you will apply based on the performance of the workers. |
| HIT lifetime (in seconds)      | This is the amount of time, in seconds, after you press the "Submit AMT Task" button that the workers will have to claim an assignment and join your game. |
| Tutorial time (in seconds)     | This is the additional time, after the HIT lifetime has expired, that you will allow players to complete the tutorial and comprehension test before the game begins. **After the total time (HIT lifetime + Tutorial time) elapses, initStep is automatically run.** |
| Max Assignments                | This is the maximum number of workers allowed to accept your HIT. Keep in mind that you are not guaranteed a number of players equal to the Max Assignments parameter. You will have to over-recruit in order to obtain a specific number of players.|
| Disallow previous players?     | This allows you to prevent players of your previous games, either this game specifically, or any game run using this copy of breadboard from joining. ```Only this game type``` prevents players who have played this experiment before, ```Any``` prevents players who have participated in any of your experiments, and ```None``` allows repeat play. |
| Sandbox                        | If this box is checked the HIT will be submitted to the [AMT Sandbox](https://workersandbox.mturk.com/mturk/welcome) for test and development. Otherwise, the HIT will be submitted to AMT and will be available to all AMT workers. | 

####Important Experiment Considerations

* You need to make sure that you have provided a Submit form at the end of the task; otherwise, the workers will be unable to submit their assignments for approval. See the documentation on the [g.getSubmitForm method](Language-Reference#get-submit-form) for information on how to generate this form.
* You cannot guarantee that all workers will participate until the end of the task. Make sure you have implemented a procedure for dropping idle players. See the DropPlayerStep in the included PublicGoods game for an example.  
* If you do drop players or start the game before players are ready you will have to filter out those players as the game proceeds. In the example PublicGoods Experiment we set an ```active``` property of the nodes and filter out inactive players using the ```g.V.filter{it.active}``` method.
