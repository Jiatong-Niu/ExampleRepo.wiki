## Welcome to assignment 4 wiki

To go back to the landing page, [click here.](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/wiki)

### Code Discussion

The implementation of the code has been done such that it actually runs with a theoretical scenario - a bank depositing service. The mini project is split into 3 main java files broken down as follows:

* Account.java ([Code found here](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/code/Account.java)): This class represents the account that is considered to be the critical section of the algorithm. There are no atomic variables here so when running the code, if the balance attribute is updated by a number incorrectly, it will be immediately spotted. 
* DekkerAlgorithm.java ([Code found here](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/code/DekkerAlgorithm.java)): This class contains the implementation of the dekker algorithm taken from the assignment details - all implemented in the `getAccess()` function. As we am using processors for this implementation to prove the algorithm works, the flags field is type AtomicBoolean else this implementation would not work. The details in the assignment specify it is an assumption so we implemented the assumption.
* RunAlgo.java ([Code found here](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/code/RunAlgo.java)): This is the main class and the class you must run to being the execution of the program. The class is responsible for handling the processors and contains the details about what each processor is expected to do. Each processor is considered as a person wanting to deposit money into a joint bank account. The aim is to allow each process (each person) to deposit their money (based on their designated ID) into the account without running into a race condition or deadlock scenario.

To execute the above scenario, open you IDE and begin execution of the RunAlgo.java class. You are free to update the number of deposits made per person and the number of people depositing (processes) as you like. The attributes for these two choices are found in the RunAlgo.java class and called `numberOfProcesses` and `maxDeposits`.

Below shows two example executions run running 3 processes and the other running 5 (proving its scalability), respectively.

3 Processes Running        |  5 Processes Running
:-------------------------:|:-------------------------:
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/Assets/A4_Assets/execution_log_3_processes.png)  |  ![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/Assets/A4_Assets/execution_log_5_processes.png)

### UPPAAL Results

Model xml file can be found here for testing: [code](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/tree/main/A4/model)

The UPPAAL model can be found below. Note: There are additional states as UPPAAL did not like it when I attempted to update multiple variables in an edge.
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/UPPAAL_Model.png)

#### Model Description
Firstly, let's begin by discussing the input parameters. Each process is assigned an id which is used to access the unique attributes of each process such as `flags` and `count` (which are by default set to false and 0 for each process, respectively). Declaration can be found in the image below where the first parameter is the id and the last (3) is the number of processes in the model:
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/Init_File.png)

* Flags: This variable is used to store each processes intention of entering into the CS. False means they are waiting. True means they are either in the CS or wanting to be.
* Turn: This variable keeps track of the process in the CS. If none are present, set to 0.
* Count: This variable is used for the looping of each flag. It is also used to determine if there is a process in the CS or not.
* ID: This is the unique ID given to each process to access their unique index for flags and count

Each process can be seen more clearly as follows:
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/Processes.png)

Starting the algorithm, we go counter clockwise (sorry for that). Our first step checks to see if there is another process currently accessing / wanting to access the critical section (CS). This check is done using a while loop checking each flag position. It is not possible for the model to be stalled as only guard is true at any given time ensuring there is always a path for the process to traverse. If another process is waiting, we iterate into the wait section else we go straight to the critical section and update the flag that the current process is accessing it. To iterate through the flags to check if another process is present, the count variable is used to iterate through and if it goes through each flag (count > number of processes), it can be said that there are no current processes in the CS. If count <= number of processes, then it found a process in the CS or wanting to be in it.

If the process does not access the CS directly, the process waits once again until the turn variable (specifying the process that is in the CS) is reset giving the current process another chance to check if it can enter into the CS. This loop continues until it finally has access to the CS.

The important variables for this model are as follows:
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/Global_Decl.png)

#### Process Scaling
As stated in the rubric, we should design the model such that changing a single variable will change the number of processes that can be handled - scalability. Upon changing the attribute: `numProcesses`, it will update all required parameters throughout the model. The only thing that has to still be modified is the template initialization where a new process has to be created (with an incremented ID) and added to the system list. This process from our research, can not be automated with the numProcess variable. Once this is complete, the model should contain x processes that work with the scaled dekker algorithm.

#### Temporal Logic Formulas
The results for different temporal commands were as follows:

![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/results.png)

Command        |  Result         | Description | Objective
:-------------------------:|:-------------------------:|:------------------------:|:------------------------:
E<> P1.Critical_State and P2.Critical_State and P3.Critical_State  | Property is not satisfied | This test checks if there is a single path that allows all 3 processes to be in the critical state at the same time. As it fails, it is impossible | Mutual Exclusion Check
A[] not(P1.Critical_State and P2.Critical_State and P3.Critical_State)  | Property is satisfied | Check to make sure for every possible path, there is no path that can result in all processes being in the critical section at the same time. As this check is satisfied it means there is no such path that results in all processes being in the critical section at the same time | Mutual Exclusion Check
A[] not(P1.Critical_State and P2.Critical_State)  | Property is satisfied | Check to make sure process 1 and 2 are not in the critical section at the same time. As it is satisfied, there is no way for P1 and P2 to be in the same state at the same time | Mutual Exclusion Check
A[] not(P2.Critical_State and P3.Critical_State)  | Property is satisfied | Check to make sure process 2 and 3 are not in the critical section at the same time. As it is satisfied, there is no way for P2 and P3 to be in the same state at the same time | Mutual Exclusion Check
A[] not(P3.Critical_State and P1.Critical_State)  | Property is satisfied | Check to make sure process 3 and 1 are not in the critical section at the same time. As it is satisfied, there is no way for P3 and P1 to be in the same state at the same time | Mutual Exclusion Check
E[] P1.Wait_For_Turn and P2.Wait_For_Turn and P3.Wait_For_Turn | Property is not satisfied | This test checks to see if there is a path that allows for all processes to be in the wait state at the same time which is impossible, so it fails | Deadlock Check
A<> not(P1.Wait_For_Turn and P2.Wait_For_Turn and P3.Wait_For_Turn) | Property is satisfied | Check to make sure that for all paths, there is no path that leads to deadlock where each process is stuck in the Wait_For_Turn state | Deadlock Check
E<> (P1.Wait_For_Turn or P2.Wait_For_Turn or P3.Wait_For_Turn) | Property is satisfied | Check to make sure each process has to wait at one point in the execution. As it passes, this means that processes are attempting to access the Critical critical Section at the same time and it is not a sequential test | Non Sequential Check
E[] (P1.Start and P2.Start and P3.Start) | Property is satisfied | Check to make sure each process starts in the same start position to prove the algorithm is self sufficient and does not require a certain environment to work. As this test is satisfied, it means that the algorithm is capable of handling processes from beginning to end on its own | Self-sufficient
E<> P1.Critical_State and P1.flags[P1.id] | Property is satisfied | Check if when accessing the critical section, the appropriate flag is active to prevent other processes from entering. As this is satisfied, it means the flag is properly set | Mutual Exclusion Check
E<> P1.Critical_State | Property is satisfied | Check to make sure P1 eventually accesses the critical section | Accessing Critical State
E<> P2.Critical_State | Property is satisfied | Check to make sure P2 eventually accesses the critical section | Accessing Critical State
E<> P3.Critical_State | Property is satisfied | Check to make sure P3 eventually accesses the critical section | Accessing Critical State
A[] not deadlock | Property is satisfied | Check if there is a possibility for deadlock which is impossible as it is satisfied | Deadlock Check

For the tests that were not satisfied (as expected), the end state attempting to allow all processes into the critical section / waiting section can be found below:

![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/Wait%20turn%20error%20E%5B%5D%20state.png)

The trace can be found below:
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/trace1.png)
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/trace2.png)
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/trace3.png)
![](https://github.com/McGill-ECSE429-Fall2021/assignment3-4-fm-21/blob/main/A4/UPPAAL/trace4.png)

The above images show the trace of the unsatisfied logic which was expected. To find a counter example for this, the logic: A[] not(P1.Critical_State and P2.Critical_State and P3.Critical_State) was written. The logic trying to be satisfied was to ensure there was no possibility for processes to be in the critical section at the same time. The counter example which states that it is impossible for all possible paths to reach the CS at the same time, shows it to be satisfied meaning it is impossible.

### Conclusion
Each test conducted was to check if certain states of the Dekker Algorithm were reached or not. This included checking 3 crucial states / properties:
1. Deadlock: A state where all processes are stuck with no ability of moving forward
2. Mutual Exclusion: A property of concurrent program where resources are able to enter the critical section where a process can modify and read data without having to check if another process is accessing / modifying at the same time. This could cause race conditions where data is becomes corrupt.
3. Critical Section Reachability: This property is important as it ensures that each process will have a chance to access the critical section.

After completing formal verification of the algorithm, both through code and using UPPAAL, it is evident this algorithm is successful in ensuring mutual exclusion is held while also giving each process a turn to access the critical section (no starvation). Most importantly, there is no possibility for the algorithm to reach a deadlock. However, it must be noted that the tests conducted were only for 3 processes, but it is expected that scaling will not impact the algorithm's results.
 
