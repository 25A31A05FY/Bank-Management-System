# Bank-Management-System
#include <stdio.h>
#include <stdlib.h>

struct Account {
    int accNo;
    char name[50];
    float balance;
};

void createAccount() {
    struct Account a;
    FILE *fp = fopen("bank.dat", "ab");

    printf("Enter Account Number: ");
    scanf("%d", &a.accNo);

    printf("Enter Name: ");
    scanf(" %[^\n]", a.name);

    printf("Enter Initial Balance: ");
    scanf("%f", &a.balance);

    fwrite(&a, sizeof(a), 1, fp);
    fclose(fp);

    printf("Account created successfully!\n");
}

void displayAccounts() {
    struct Account a;
    FILE *fp = fopen("bank.dat", "rb");

    printf("\n--- Account List ---\n");
    while (fread(&a, sizeof(a), 1, fp)) {
        printf("Acc No: %d\nName: %s\nBalance: %.2f\n\n",
               a.accNo, a.name, a.balance);
    }

    fclose(fp);
}

void deposit() {
    struct Account a;
    int accNo, found = 0;
    float amount;

    FILE *fp = fopen("bank.dat", "rb+");

    printf("Enter Account Number: ");
    scanf("%d", &accNo);

    printf("Enter Amount to Deposit: ");
    scanf("%f", &amount);

    while (fread(&a, sizeof(a), 1, fp)) {
        if (a.accNo == accNo) {
            a.balance += amount;
            fseek(fp, -sizeof(a), SEEK_CUR);
            fwrite(&a, sizeof(a), 1, fp);
            printf("Deposit successful!\n");
            found = 1;
            break;
        }
    }

    if (!found)
        printf("Account not found!\n");

    fclose(fp);
}

void withdraw() {
    struct Account a;
    int accNo, found = 0;
    float amount;

    FILE *fp = fopen("bank.dat", "rb+");

    printf("Enter Account Number: ");
    scanf("%d", &accNo);

    printf("Enter Amount to Withdraw: ");
    scanf("%f", &amount);

    while (fread(&a, sizeof(a), 1, fp)) {
        if (a.accNo == accNo) {
            if (a.balance >= amount) {
                a.balance -= amount;
                fseek(fp, -sizeof(a), SEEK_CUR);
                fwrite(&a, sizeof(a), 1, fp);
                printf("Withdrawal successful!\n");
            } else {
                printf("Insufficient balance!\n");
            }
            found = 1;
            break;
        }
    }

    if (!found)
        printf("Account not found!\n");

    fclose(fp);
}

void checkBalance() {
    struct Account a;
    int accNo, found = 0;

    FILE *fp = fopen("bank.dat", "rb");

    printf("Enter Account Number: ");
    scanf("%d", &accNo);

    while (fread(&a, sizeof(a), 1, fp)) {
        if (a.accNo == accNo) {
            printf("Name: %s\nBalance: %.2f\n",
                   a.name, a.balance);
            found = 1;
            break;
        }
    }

    if (!found)
        printf("Account not found!\n");

    fclose(fp);
}

int main() {
    int choice;

    while (1) {
        printf("\n--- Bank Menu ---\n");
        printf("1. Create Account\n");
        printf("2. Deposit\n");
        printf("3. Withdraw\n");
        printf("4. Check Balance\n");
        printf("5. Display All Accounts\n");
        printf("6. Exit\n");

        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: createAccount(); break;
            case 2: deposit(); break;
            case 3: withdraw(); break;
            case 4: checkBalance(); break;
            case 5: displayAccounts(); break;
            case 6: exit(0);
            default: printf("Invalid choice!\n");
        }
    }

    return 0;
}
