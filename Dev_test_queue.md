# Testing queues & submissions


## Test protocol


### Enter a competition as organizer on staging server

- Go to a staging server for Codalab v1.5. (for instance: http://13.82.145.119/)

- log in as an organizer or impersonnify as an organizer

- choose a competition you are familiar with
(for instance: http://13.82.145.119/competitions/9)

- to impersonnify the organiser of the competition, click on the transparent button "switch user" on the bottom left of the web page. Choose the name of the organizer of the competition in the list.

![switch_user-cropped](https://user-images.githubusercontent.com/6131050/30980874-cbef10f6-a482-11e7-866f-de2400f1959e.png)

### Re Run a submission

- Under the admin features, clic on "Submissions"

- Select a phase that is not yet ended (for instance Development) or change the dates if needed.

![select_phase-croped](https://user-images.githubusercontent.com/6131050/30981083-82e2a28c-a483-11e7-911b-594ecbd51922.png)

- Choose a submission with status "Finished" and leaderboard "True"

- You can scroll on the right to see more possible options, like: "Show/Hide", "Failed", "Re-Run", "Migrate"

![rerun other_options-croped](https://user-images.githubusercontent.com/6131050/30981030-5c386504-a483-11e7-9f11-f6f5d42973d5.png)

- Click on "Re-Run"

- You should see a pop-up window like this "Successfully re-ran submission, please refresh the page!"

![successfully_re_ran_submission-croped](https://user-images.githubusercontent.com/6131050/30980976-2dfeb918-a483-11e7-84a9-7c8634371a6a.png)

### Create a new queue and link your competition to it

- Click on your profile on the top right, select "Worker Queue Management"

![worker_queue_management-croped](https://user-images.githubusercontent.com/6131050/30979119-f82ffb0e-a47c-11e7-8a2e-78f40f268a45.png)

- Click on "Add Queue"

![add_queue-croped-c](https://user-images.githubusercontent.com/6131050/30979075-d3cc64aa-a47c-11e7-8270-1db01e999c76.png)

- Create a new queue, give it a name, declare it public or not, and optionally allow some other organizers to view this queue so that they can attach their competitions to it

![define_new_queue-croped](https://user-images.githubusercontent.com/6131050/30980701-37822af2-a482-11e7-87a4-b79ac64bf01a.png)

- Go back to "My Competitions" on the top bar

- Choose the same competition as before

- Under Admin features click on "Edit"

- In "Queue:", select the new queue you have just created

![select_new_queue-croped](https://user-images.githubusercontent.com/6131050/30981057-723e7230-a483-11e7-97de-d5cc3db114a9.png)


- scroll down and click on "Submit" to apply changes

### Check submissions on the new queue

- Under the Admin features menu, click on "Submissions", select the right phase (not yet ended)

- Like earlier, "Re Run" a submission that is in status "Finished" and "True".

- If everything goes well, like earlier you should see a pop-up window like this "Successfully re-ran submission, please refresh the page!"
