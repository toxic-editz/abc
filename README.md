PROGRAM 1
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() 
{
    pid_t pid;   // process ID variable
    int status;  // to store child exit status
    printf("Parent Process Started (PID: %d)\n", getpid());

    // Create a new process
    pid = fork();   // fork() returns 0 to child, child's PID to parent

    if (pid < 0)
 {
        // fork failed
        perror("fork failed");
        exit(1);
    }

    else if (pid == 0) 
{
        // This block executes in the child process
        printf("\n[Child] Child Process Created Successfully!\n");
        printf("[Child] Process ID (PID): %d\n", getpid());
        printf("[Child] Parent ID (PPID): %d\n", getppid());

        // Execute a new program using exec()
        printf("[Child] Executing 'ls -l' command using exec()\n");
        execl("/bin/ls", "ls", "-l", NULL);

        // If exec() fails, control comes here
        perror("exec failed");
        exit(2); // terminate the child process
    }
    else
 {
        // This block executes in the parent process
        printf("\n[Parent] Waiting for child process (PID: %d) to complete...\n", pid);

        // Wait for child process to finish
        wait(&status);
        printf("[Parent] Child process completed.\n");
        // Check child termination status
        if (WIFEXITED(status))
            printf("[Parent] Child exited normally with status %d.\n", WEXITSTATUS(status));
        else if (WIFSIGNALED(status))
            printf("[Parent] Child terminated due to signal %d.\n", WTERMSIG(status));
        printf("[Parent] Parent process terminating.\n");
    }
    return 0;
}




PROGRAM 2 A

#include<stdio.h>
int main()
{
int bt[20], wt[20], tat[20], i, n;
float wtavg, tatavg;
printf("\nEnter the number of processes -- ");
scanf("%d", &n);
for(i=0;i<n;i++)
{
printf("\nEnter Burst Time for Process %d -- ", i);
scanf("%d", &bt[i]);
}
wt[0] = wtavg = 0;
tat[0] = tatavg = bt[0];
for(i=1;i<n;i++)
{
wt[i] = wt[i-1] +bt[i-1];
tat[i] = tat[i-1] +bt[i];
wtavg = wtavg + wt[i];
tatavg = tatavg + tat[i];
}
printf("\t PROCESS \tBURST TIME \t WAITING TIME\t TURNAROUND
 TIME\n");
for(i=0;i<n;i++)
printf("\n\t P%d \t\t %d \t\t %d \t\t %d", i, bt[i], wt[i],
 tat[i]);
printf("\nAverage Waiting Time -- %f", wtavg/n);
printf("\nAverage Turnaround Time -- %f", tatavg/n);
}




PROGRAM 2 B

#include<stdio.h>
int main()
{
int i,j,n,bu[10],wa[10],tat[10],t,ct[10],max;
float awt=0,att=0,temp=0;
printf("Enter the no of processes -- ");
scanf("%d",&n);
for(i=0;i<n;i++)
{
printf("\nEnter Burst Time for process %d -- ", i+1);
scanf("%d",&bu[i]);
ct[i]=bu[i];
}
printf("\nEnter the size of time slice -- ");
scanf("%d",&t);
max=bu[0];

for(i=1;i<n;i++)
if(max<bu[i])
max=bu[i];

for(j=0;j<(max/t)+1;j++)
for(i=0;i<n;i++)
if(bu[i]!=0)
if(bu[i]<=t)
{
    tat[i]=temp+bu[i];
     temp=temp+bu[i];
     bu[i]=0;
}
else
{
bu[i]=bu[i]-t;
temp=temp+t;
}
for(i=0;i<n;i++)
{
wa[i]=tat[i]-ct[i];
att+=tat[i];
awt+=wa[i];
}
printf("\nThe Average Turnaround time is -- %f",att/n);

printf("\nThe Average Waiting time is -- %f ",awt/n);
printf("\n\tPROCESS\t BURST TIME \t WAITING TIME\tTURNAROUND 
TIME\n");
for(i=0;i<n;i++)
printf("\t%d \t %d \t\t %d \t\t %d \n",i+1,ct[i],wa[i],tat[i]);
}




PROGRAM 3



#include<stdio.h>
#include <stdlib.h>
int mutex = 1;
 int full = 0;
int empty = 3, x = 0;
void producer()
{
    --mutex;
    ++full;
    --empty;
    x++;
    printf("\nProducer produces item %d",x);
    ++mutex;
}

void consumer()
{
    --mutex;
    --full;
    ++empty;
    printf("\nConsumer consumes item %d",x);
    x--;
    ++mutex;
}
int main()
{
    int n, i;
    printf("\n1. Press 1 for Producer"
           "\n2. Press 2 for Consumer"
           "\n3. Press 3 for Exit");

#pragma omp critical

    for (i = 1; i > 0; i++) 
{
       printf("\nEnter your choice:");
        scanf("%d", &n);
        // Switch Cases
        switch (n) {
        case 1:
            if ((mutex == 1) && (empty != 0))
            {
                producer();
            }
            else
            {
                printf("Buffer is full!");
            }
            break;
        case 2:
            if ((mutex == 1)&& (full != 0))
            {
                consumer();
            }
            else
            {
                printf("Buffer is empty!");
            }
            break;
         case 3:
            exit(0);
            break;
        }
    }
}
