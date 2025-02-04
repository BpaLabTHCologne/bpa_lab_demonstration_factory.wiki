# Running through an end-to-end process instance with production process

1. If not already done, an order must first be sent via the front-end single page application: http://localhost:5173/.

> :information_source: It is important to note that there is no response from the front-end single page application after sending. For this reason, Operate: http://localhost:8081/ must be used to check whether a process instance of the order management process has been started. This may take a few seconds. The username and password for Operate and Tasklist is **demo**.

2. Open the Tasklist: http://localhost:8082/ if not already done and click on the user task **"Create customer order status ”**. Then click on **"Assign to me"** and to complete the user task click on **"Complete Task ”**.

3. Stay in the tasklist and execute the next user task **"Create production order"** which appears after a few seconds in the same way as in step 2.

4. Stay in the task list again and wait for the next user task **"Place order"**. Also click on **"Assign to me"**. **Now there is a important difference between the test and the productive environment.** In the test environment, any color (blue, red or white) can be selected in **"Werksstück auswählen"**. The user task can then be ended. For productive environment please see the following explanation:

> :information_source: **In the productive environment**, before completing the "Place order" user task, any workpiece (blue, red or white) must be transferred to the factory so that it can be stored first. After the physical simulation of the factory, you must check whether the factory has stored the workpiece by displaying on the touch screen of the TXT controller of the factory that the corresponding workpiece is available. If this is the case, you can select the corresponding color of the workpiece you have transferred and stored under **"Werksstück auswählen"**. You can then complete the user task. The factory should now run its physical simulation of the production process. Wait until the factory is finished before proceeding to step 5.

5. Stay in the tasklist and execute the next user task **"Show order"** which appears after a few seconds in the same way as in Step 2 and 3.

6. Stay in the tasklist and execute the next user task **"Check production order"** which appears after a few seconds in the same way as in the last step.

7. Stay in the tasklist and execute the next user task **"Check shipping information"** which appears after a few seconds in the same way as in the last step.

8. Stay in the tasklist and execute the next user task **"Check information"** which appears after a few seconds in the same way as in the last step. The end-to-end process instance with production process should now be completed. There should no longer be any running instances in Operate.