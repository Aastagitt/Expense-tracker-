# Expense-tracker-
This is an expense tracker that performs 11 different tasks that includes the category and time of every expenses.






#include <stdio.h>
#include <string.h>
#include <time.h>
int main()
{
    int choice,i,found;
    char category[100][50],cat[50],date[100][11];
    float amount[100],total=0,budget,budget_percentage;
    int count=0;
    char month_year[8];
    float monthly_total=0;
    int monthly_count=0;
    float average;
    printf("*****My Expense Tracker*****\n");
    char *menu[]={
        "1.Add expense",
        "2.view all expenses",
        "3.calculate all expense",
        "4.control expenditure",
        "5.search by category",
        "6.search by date",
        "7.highest expense",
        "8.lowest expense",
        "9.delete an expense",
        "10.monthly summary",
        "11.set a budget",
        "12.exit"
    };
    for(int i=0;i<12;i++)
    { 
     printf("%s\n",menu[i]);
    }
    do
    {
        printf("Enter your choice:");
        choice=0;
        scanf("%d",&choice);
        printf("You have selected option %d\n",choice);
        switch(choice)
        {
            case 1:
                printf("Add expense selected\n");
                time_t t;
                        struct tm *current_time;

                        time(&t);
                        current_time = localtime(&t);

                        strftime(date[count], sizeof(date[count]), "%d/%m/%Y", current_time);
                        printf("Date saved: %s\n", date[count]);
    
                if(count<100)
                {
                    printf("Enter the category of expense:");
                    scanf("%49s",category[count]);
                    printf("Enter the expense amount:");
                    scanf("%f",&amount[count]);
                    count++;
                    if(total > 0)
                       total += amount[count];
                    printf("Expenses added successfully!\n");
                }
                else
                {
                    printf("OOPS!Expense limit reached!");
                }
            break;
            case 2:
                printf("View all expenses selected\n");
                if(count==0)
                {
                    printf("No expense added yet\n");
                }
                else{
                        for(i=0;i<count;i++){
                             printf("the expense so far are:%s-%f\n",category[i],amount[i]);
                        }
                }
            break;
            case 3:
                printf("Calculate all expense selected . Number of items : %d\n", count);
                total=0;

                for(i=0;i<count;i++)
                {
                    printf("amount at index %d=%f\n",i,amount[i]);
                    total+=amount[i];
                }
                printf("The total expense are:%f\n",total);
            break;
            case 4:
                printf("control expenditure selected\n");
                printf("Enter your budget:");
                scanf("%f",&budget);
                budget_percentage=(total*100)/budget;
                if(budget<total)
                {
                printf("Warning:Your budget limit has been reached.Your expenditure has exceeded your budget.\n");
                }
                else
                {
                    printf("Your expenditure is currently %f percent of your budget\n",budget_percentage);
                    break;
                }
            case 5:
                printf("Search by category selected\n");
                printf("Enter the category to search:\n");
                scanf("%49s",&cat);
                found=0;
                    for(i=0;i<count;i++)
                {
                    if(strcmp(category[i],cat)==0)
                    {
                    printf("%s-%f\n",category[i],amount[i]);
                    found=1;
                    }
                }
                    if(found==0)
                    {
                    printf("No such search category is specified\n");
                    }
                
            break;
            case 6:
            printf("Search by date selected\n");
            for(i=0;i<count;i++)
            {
            printf("Expense: %s | Amount: %.2f | Date: %s\n",
               category[i], amount[i], date[i]);
            }
            break;
            case 7:
            float temp;
            int j;
            char tempcategory[50],tempdate[11];
                printf("Highest expense selected\n");
                if(count>0)
                {
                for(i=0;i<count-1;i++)
            {
                    for(j=0;j<count-i-1;j++)
                {
                    if(amount[j]<amount[j+1])
                    {
                        temp=amount[j];
                        amount[j]=amount[j+1];
                        amount[j+1]=temp;

                        strcpy(tempdate,date[j]);
                        strcpy(date[j],date[j+1]);
                        strcpy(date[j+1],tempdate);

                        strcpy(tempcategory,category[j]);
                        strcpy(category[j],category[j+1]);
                        strcpy(category[j+1],tempcategory);    
                    }
                }
            }
            printf("The highest amount is:%f\n",amount[0]);
                        printf("category:%s\n",category[0]);
                        printf("date:%s\n",date[0]);
        }
                else
                {
                printf("no such expenses\n");
                }
            break;
            case 8:
                printf("Lowest expense selected\n");
            float tempp;
            int k;
            char temppcategory[50],temppdate[11];
                printf("Highest expense selected\n");
                if(count>0)
                {
                for(i=0;i<count-1;i++)
            {
                    for(k=0;k<count-i-1;k++)
                {
                    if(amount[k]>amount[k+1])
                    {
                        tempp=amount[k];
                        amount[k]=amount[k+1];
                        amount[k+1]=tempp;

                        strcpy(temppdate,date[k]);
                        strcpy(date[k],date[k+1]);
                        strcpy(date[k+1],temppdate);

                        strcpy(temppcategory,category[k]);
                        strcpy(category[k],category[k+1]);
                        strcpy(category[k+1],temppcategory);
                    }
                }
            }
            printf("The lowest amount is:%f\n",amount[0]);
                        printf("category:%s\n",category[0]);
                        printf("date:%s\n",date[0]);
        }
        else{
            printf("no such expenses");
        }
            break;
            case 9:
                 printf("delete an expense selected\n");
                printf("Enter the category to delete:");
                scanf("%49s",&cat);
                found=0;
                for(i=0;i<count;i++)
            {
                    if(strcmp(category[i],cat)==0)
                {
                    found=1;
                    for(j=i;j<count;j+1)
                    {amount[j]=amount[j+1];
                    strcpy(category[j],category[j+1]);
                    strcpy(date[j],date[j+1]);
                    }
                }
                    else
                    {
                        printf("No such category found\n");
                    }
                }
                count--;
            
                 break;
            case 10:
            monthly_total=0;
            monthly_count=0;
            printf("monthly summary selected\n");
            printf("Enter the month and year in MM/YYYY format:");
            scanf("%7s",month_year);
            for(i=0;i<count;i++)
            {
                if(strncmp(date[i]+3,month_year,7)==0)
                {
                    monthly_total += amount[i];
                    monthly_count++;
                }
            }
                if(monthly_count>0)
                {
                    printf("Total expenses: %.2f\n",monthly_total);
                    printf("Number of expenses: %d\n",monthly_count);
                    printf("Average expense: %.2f\n",monthly_total/monthly_count);
                }
                else
                {
                    printf("No expenses found for this month.\n");
                }
            break;
            case 11:
            printf("Calculate the average of expenses selected\n");
            if(count>0)
            {
                average=total/count;
            printf("The average of all expenses so far is:%f\n",average);
            }
            else
            {
                printf("No expenses added yet\n");
        }
            break;
            case 12:
                printf("exit\n");
            break;
            default:
                printf("invalid choice\n");
                while(getchar()!='\n');
            break;
        }
    }while(choice!=12);
    return 0;
}








