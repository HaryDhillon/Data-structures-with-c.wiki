Stack with array.
#include<stdio.h>
struct stack {
    int size;
    int top;
    int array[50];
} arr;


void push( );
void pop();
void display();
void status();
int main()
{

    int l=1;//For loop;
    int option;//for switch case
    printf("Enter the size of stack:");
    scanf("%d",&arr.size);
    arr.top=-1;
    while(l>0) {
        puts("\nEnter:1:For push operation");
        puts("Enter:2:For display stack");
        puts("Enter:3:For pop operation");
        puts("Enter:4:For status of stack");
        puts("Enter:5:For exit");
        printf("\nEnter the number for operation:");
        scanf("%d",&option);
        switch(option) {
        case 1:
            push();
            break;
        case 2:
            display();
            break;
        case 3:
            pop();
            break;
        case 4:
            status();
            break;
        case 5:
            exit(0);
            break;
        default:
            puts("Please!Enter a valid number");

        }
    }


}
void push() {
    int i;


        if(arr.top+1>=arr.size) {
        puts("STACK OVERFLOW");

    }
    else
    {
        puts("Enter the element for stack");

        arr.top++;
        scanf("%d",&arr.array[arr.top]);



//for(i=arr.top;i>=0;i--){
//printf("%d ",arr.array[i]);}

    }

}
void display()
{

    if(arr.top==-1)
        puts("STACK UNDERFLOW");
    else
    {
        for(int i=arr.top; i>=0; --i) {
            printf("%d  ",arr.array[i]);

        }
    }

}
void pop() {


    arr.top--;
    display();


}
void status() {

    if(arr.top==-1)
        puts("STACK UNDERFLOW");
    else
        printf("\n %d element present in stack\n",arr.top+1);

}
    