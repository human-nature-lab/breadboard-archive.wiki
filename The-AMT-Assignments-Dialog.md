###The AMT Assignments dialog allows you to approve submitted assignments and quickly apply earned bonuses. 

After you have run an experiment using AMT workers open the AMT Assignments dialog. You will see a list of experiment instances, if the experiment instance has an associated AMT HIT there will be a "Get Assignments" button. Press the "Get Assignments" button to view the currently submitted assignments. **Note: It may take a few minutes for your players to submit their assignments, particularly if you have provided them with a survey or comment box at the end of the game.**

The displayed Assignments table will provide the following information:

| Column                         | Description |
|--------------------------------|-------------|
| ID                             | This unique numeric ID is automatically assigned by breadboard. |
| Assignment ID                  | This unique ID provided by AMT identifies the assignment and was also used by breadboard as the node ID. | 
| Worker ID                      | This is a unique ID that identifies the worker. This ID can be used to link workers who participated in multiple experiment instances. |
| Accept Time                    | The date and time when the worker accepted the assignment. |
| Submit Time                    | The date and time when the worker submitted the assignment. |
| Bonus                          | Click the "Grant Bonus" button to automatically grant the specified bonus to the worker. The amount is what you provided as the ```reward``` parameter to the [g.getSubmitForm method](Language-Reference#get-submit-form). |
| Reason                         | This text label identifies how the worker completed the game. You provide this as the ```reason``` parameter of the g.getSubmitForm method. |
| Status                         | Click the "Approve" button to pay the worker the assignment reward. Click the "Reject" button if the worker did not adequately complete the task. |
| Block Worker                   | A blocked worker will no longer be able to participate in ANY of your tasks. **Warning: Workers' reputations are negatively affected by being blocked. Use the Assignment Completed button and Disallow Previous Players to prevent repeat play.** |
| Assignment Completed?          | If you want to prevent this worker from repeating this task, click the "Mark Completed" button and then use the ```Only this game type``` or ```Any``` setting for the "Disallow Previous Players" setting for future experiments. |
