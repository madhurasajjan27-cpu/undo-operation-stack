#include <stdio.h>
#include <string.h>

#define MAX 100
#define SIZE 1000

char stack[MAX][SIZE];
char text[SIZE] = "";
int top = -1;

// Function to save previous text
void push()
{
    if (top == MAX - 1)
    {
        printf("\nUndo stack is full!\n");
        return;
    }

    top++;
    strcpy(stack[top], text);
}

// Function to perform undo
void undo()
{
    if (top == -1)
    {
        printf("\nNothing to undo!\n");
    }
    else
    {
        strcpy(text, stack[top]);
        top--;

        printf("\nUndo operation successful!\n");
    }
}

// Function to insert text
void insertText()
{
    char newText[SIZE];

    printf("\nEnter text to insert: ");
    getchar();
    fgets(newText, SIZE, stdin);

    newText[strcspn(newText, "\n")] = '\0';

    if (strlen(text) + strlen(newText) >= SIZE)
    {
        printf("\nText limit exceeded!\n");
        return;
    }

    push();

    strcat(text, newText);

    printf("\nText inserted successfully!\n");
}

// Function to display text
void displayText()
{
    printf("\nCurrent Text: %s\n", text);
}

// Main function
int main()
{
    int choice;

    while (1)
    {
        printf("\n===== TEXT EDITOR =====\n");
        printf("1. Insert Text\n");
        printf("2. Undo Operation\n");
        printf("3. Display Text\n");
        printf("4. Exit\n");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                insertText();
                break;

            case 2:
                undo();
                break;

            case 3:
                displayText();
                break;

            case 4:
                printf("\nExiting Text Editor...\n");
                return 0;

            default:
                printf("\nInvalid choice!\n");
        }
    }

    return 0;
}
