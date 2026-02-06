# Running through an end-to-end process instance with production process (work in progress). The scenario may vary depending on the input parameter. E.g. products may be on stock and therefor production process may be skipped. Please also consider the remarks / explanations in the user forms.

0. In case a connection to the physical model factory via MQTT broker shall be used the steps in "Use of the productive environment of the model factory" have to be followed. 

1. If not already done, an process (BPALabBikeFactoryOrderManagement) must first be started via the Camunda tasklist component (http://localhost:8082) in the "processes view". The BPALabBikeFactoryOrderManagement will initiate the end to end scenario involving other processes. Other processes may also be started separately for testing purposes.

> :information_source: It is important to note that a regular cleanup of old instances is recommended. For this purpose, Operate: http://localhost:8081/ can be used to check for running process instances and to cancel them. The username and password for Operate and Tasklist is **demo**.

2. Click in the Camunda tasklist at Task on the user task **"choose bikes ”**. If the task is not assigned yet, click on **"Assign to me"**. Then enter the parameters and complete the user task by clicking on **"Complete Task ”**.

3. Stay in the tasklist and execute the next user task **"Create production order"** which appears after a few seconds in the same way as in step 2.

4. Stay in the task list again and wait for the next user task **"Place order"**. Also click on **"Assign to me"**. **Now there is a important difference between the test and the productive environment.** In the test environment, any color (blue, red or white) can be selected in **"Werksstück auswählen"**. The user task can then be ended. For productive environment please see the following explanation:

> :information_source: **In the productive environment**, before completing the "Place order" user task, any workpiece (blue, red or white) must be transferred to the factory so that it can be stored first. After the physical simulation of the factory, you must check whether the factory has stored the workpiece by displaying on the touch screen of the TXT controller of the factory that the corresponding workpiece is available. If this is the case, you can select the corresponding color of the workpiece you have transferred and stored under **"Werksstück auswählen"**. You can then complete the user task. The factory should now run its physical simulation of the production process. Wait until the factory is finished before proceeding to step 5.

5. Stay in the tasklist and execute the next user task **"Show order"** which appears after a few seconds in the same way as in Step 2 and 3.

6. Stay in the tasklist and execute the next user task **"Check production order"** which appears after a few seconds in the same way as in the last step.

7. Stay in the tasklist and execute the next user task **"Check shipping information"** which appears after a few seconds in the same way as in the last step.

8. Stay in the tasklist and execute the next user task **"Check information"** which appears after a few seconds in the same way as in the last step. The end-to-end process instance with production process should now be completed. There should no longer be any running instances in Operate.