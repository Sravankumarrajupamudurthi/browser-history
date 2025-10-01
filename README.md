#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Doubly Linked List Node
struct Node {
    char url[100];
    struct Node* prev;
    struct Node* next;
};

struct Node* head = NULL;
struct Node* current = NULL;

// Function to visit a new website
void visitWebsite(char url[]) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    strcpy(newNode->url, url);
    newNode->next = NULL;
    newNode->prev = current;

    if (head == NULL) {
        head = newNode;
    } else {
        current->next = newNode;
    }
    current = newNode;

    printf("Visited: %s\n", url);
}

// Function to display all history
void displayHistory() {
    if (head == NULL) {
        printf("\nHistory is empty.\n");
        return;
    }

    printf("\n--- Browser History ---\n");
    struct Node* temp = head;
    while (temp != NULL) {
        printf("%s\n", temp->url);
        temp = temp->next;
    }
}

// Function to move backward
void back() {
    if (current == NULL || current->prev == NULL) {
        printf("No previous website.\n");
    } else {
        current = current->prev;
        printf("Moved back to: %s\n", current->url);
    }
}

// Function to move forward
void forward() {
    if (current == NULL || current->next == NULL) {
        printf("No forward website.\n");
    } else {
        current = current->next;
        printf("Moved forward to: %s\n", current->url);
    }
}

// Function to delete a website from history
void deleteWebsite(char url[]) {
    struct Node* temp = head;

    while (temp != NULL) {
        if (strcmp(temp->url, url) == 0) {
            if (temp->prev != NULL)
                temp->prev->next = temp->next;
            else
                head = temp->next;

            if (temp->next != NULL)
                temp->next->prev = temp->prev;

            if (current == temp)
                current = temp->prev ? temp->prev : temp->next;

            free(temp);
            printf("Deleted: %s\n", url);
            return;
        }
        temp = temp->next;
    }
    printf("Website not found in history.\n");
}

// Function to clear entire history
void clearHistory() {
    struct Node* temp = head;
    while (temp != NULL) {
        struct Node* next = temp->next;
        free(temp);
        temp = next;
    }
    head = NULL;
    current = NULL;
    printf("History cleared.\n");
}

// Linear search
void searchWebsite(char url[]) {
    struct Node* temp = head;
    int pos = 1;
    while (temp != NULL) {
        if (strcmp(temp->url, url) == 0) {
            printf("Website '%s' found at position %d in history.\n", url, pos);
            return;
        }
        temp = temp->next;
        pos++;
    }
    printf("Website not found.\n");
}

// Bubble Sort to sort history alphabetically
void sortHistory() {
    if (head == NULL) return;

    int swapped;
    struct Node* ptr1;
    struct Node* lptr = NULL;

    do {
        swapped = 0;
        ptr1 = head;

        while (ptr1->next != lptr) {
            if (strcmp(ptr1->url, ptr1->next->url) > 0) {
                char temp[100];
                strcpy(temp, ptr1->url);
                strcpy(ptr1->url, ptr1->next->url);
                strcpy(ptr1->next->url, temp);
                swapped = 1;
            }
            ptr1 = ptr1->next;
        }
        lptr = ptr1;
    } while (swapped);

    printf("History sorted alphabetically.\n");
}

// Main menu
int main() {
    int choice;
    char url[100];

    while (1) {
        printf("\n--- Browser History Manager ---\n");
        printf("1. Visit Website\n");
        printf("2. Display History\n");
        printf("3. Back\n");
        printf("4. Forward\n");
        printf("5. Delete Website\n");
        printf("6. Clear History\n");
        printf("7. Search Website\n");
        printf("8. Sort History Alphabetically\n");
        printf("9. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);
        getchar(); // clear input buffer

        switch (choice) {
            case 1:
                printf("Enter URL: ");
                fgets(url, sizeof(url), stdin);
                url[strcspn(url, "\n")] = 0; // remove newline
                visitWebsite(url);
                break;
            case 2:
                displayHistory();
                break;
            case 3:
                back();
                break;
            case 4:
                forward();
                break;
            case 5:
                printf("Enter URL to delete: ");
                fgets(url, sizeof(url), stdin);
                url[strcspn(url, "\n")] = 0;
                deleteWebsite(url);
                break;
            case 6:
                clearHistory();
                break;
            case 7:
                printf("Enter URL to search: ");
                fgets(url, sizeof(url), stdin);
                url[strcspn(url, "\n")] = 0;
                searchWebsite(url);
                break;
            case 8:
                sortHistory();
                break;
            case 9:
                printf("Exiting Browser History Manager.\n");
                clearHistory();
                exit(0);
            default:
                printf("Invalid choice! Try again.\n");
        }
    }
}
