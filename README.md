#include <stdio.h>
#include <string.h>

#define MAX_TASKS 100
#define MAX_LENGTH 100

void addTask(char tasks[][MAX_LENGTH], int *count) {
    if (*count >= MAX_TASKS) {
        printf("Task list is full!\n");
        return;
    }

    printf("Enter new task: ");
    getchar();  
    fgets(tasks[*count], MAX_LENGTH, stdin);

    tasks[*count][strcspn(tasks[*count], "\n")] = '\0'; // Remove newline
