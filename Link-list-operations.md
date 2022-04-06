Code for different operation for linked list

#include<stdio.h>
#include<stdlib.h>
typedef struct node
{
   int data;
   struct node *link; 
}node_data_type;
node_data_type *create(int);
void insertion_in_begining(node_data_type *);
void insertion_in_given_position(node_data_type *);
void insertion_in_last(node_data_type *);
void deletion_in_begining(node_data_type *);
void deletion_of_given_element(node_data_type *); // work on
void deletion_in_last(node_data_type *);
void show(node_data_type *);
void search(node_data_type *) ;
int main()
{ 
    int nodes,end=1;
    node_data_type *head;
    head=NULL;
    char choose;
    while (end!=0)
    {
        printf("\nYOU HAVE NUMBER OF CHOICES - WHAT YOU WANT TO DO?\n");
        printf("1.Type = C  To create a link list.\n2.Type = I  To insert in begning.\n3.Type = R  To insert in random position.\n4.Type = L  To insert at last.\n5.Type = D  To delete from begining.\n6.Type = A  To delete from any position.\n7.Type = E  To delete from the end.\n8.Type = S  To show the data.\n9.Type = F  To find the element.\n10.Type = K  To exit.\n\n");
        scanf("%c",&choose);
        switch (choose)
        {
        case 'C' :
            printf("How many nodes do you want to create?\n");
            scanf("%d",&nodes);
            head=create(nodes);
            break;
        case 'I' :
            insertion_in_begining(head);
            break;    
        case 'R' :
            insertion_in_given_position(head);
            break;
        case 'L' :
            insertion_in_last(head);
            break;   
        case 'D' :
            deletion_in_begining(head);
            break;  
        case 'A' :
            deletion_of_given_element(head);
            break;  
        case 'E' :
            deletion_in_last(head);
            break;  
        case 'S' :
            show(head);
            break;
        case 'F' :
            search(head);
            break;
        case 0 :
            exit(0);
            break;                         
        default:
            printf("You choose invalid option,please valid option.");
        }
}
    
    return 0;
}
node_data_type *create(int nodes)
{
    node_data_type *head,*adress_taker;
    head = (node_data_type*)malloc(sizeof(node_data_type));
    head->link=NULL;
    scanf("%d",&(head->data));
    adress_taker = head;
    for(int i=1;i<nodes;i++)
    {
        adress_taker->link=(node_data_type*)malloc(sizeof(node_data_type));
        adress_taker=adress_taker->link;
        scanf("%d",&(adress_taker->data));
        adress_taker->link=NULL;
    }
    return(head);
}
void show(node_data_type *link_list)
{
    while (link_list!=NULL)
    {
        printf("%d->",link_list->data);
        link_list=link_list->link;
    }
    printf("NULL\n");
}
void insertion_in_begining(node_data_type *head)
{
    node_data_type *ship;
    ship=(node_data_type*)malloc(sizeof(node_data_type));
    printf("Which number do you want to enter in begining.\n");
    scanf("%d",&ship->data);
    ship->link=head;
    head=ship;
    show(head);
} 
void insertion_in_given_position(node_data_type *head)
{
    node_data_type *given,*temp;
    int loc;
    given=(node_data_type*)malloc(sizeof(node_data_type));
    printf("Enter the element that you want to add in list.\n");
    scanf("%d",&(given->data));
    printf("Enter the position number ,where you want to insert.\n");
    scanf("%d",&loc);
    temp=head;
    for(int i=1;i<loc-1;i++)
    {
      temp=temp->link;
    }
    given->link=temp->link;
    temp->link=given;
    show(head);
}
void insertion_in_last(node_data_type *head)
{
   node_data_type *ship,*temp;
   ship=(node_data_type*)malloc(sizeof(node_data_type));
   printf("Which number do you want to insert in last.\n");
   scanf("%d",&(ship->data));
   temp=head;
   while(temp->link!=NULL){
       temp=temp->link;
   }
   temp->link=ship;
   ship->link=NULL;
   show(head);
}
void deletion_in_begining(node_data_type *head)
{
   node_data_type *ship;
   ship=head;
   head=ship->link;
   free(ship);
   show(head);
}
void deletion_of_given_element(node_data_type *head)
{
    node_data_type *match,*temp,*temp2;
    int element,position=0,change;
    printf("Enter the element ,which do you want to delete \n");
    scanf("%d",&element);
    match=head;
    while(match != NULL)
    {
        position++;
        if(match->data==element)
        {
            change=0;
            break;
        }
        else
        {
            change =1;
        }
        match =match->link;
    }
    if(change==1)
    {
        printf("Sorrry , This number is not present in list.\n");
    }
    temp=head;
    for(int i=1;i<position;i++)
    { 
        temp2=temp;
      temp=temp->link;
    }
    temp2->link=temp->link;
    free(temp);
    show(head);
}
void deletion_in_last(node_data_type *head)
{
    node_data_type *ship ,*temp;
    if(head->link==NULL)
    {
        head=NULL;
        free(head);
        printf("Now node is empty.\n");
    }
    else
    {
        ship=head;
    while(ship->link!=NULL)
    {
        temp=ship;
        ship=ship->link;
    }
    temp->link=NULL;
    free(ship);
    show(head);
    }
}   
void search(node_data_type *head)
{
    node_data_type *match;
    int change =0,element , position=0;
    match=head;
    printf("Which element do you want to search ,Please insert!\n");
    scanf("%d",&element);
    while(match != NULL)
    {
        position++;
        if(match->data==element)
        {
            printf("YES , %d is present in %d position in our list.\n",element,position);
            change=0;
            break;
        }
        else
        {
            change =1;
        }
        match =match->link;
    }
    if(change==1)
    {
        printf("Sorrry , This number is not present in list.\n");
    }
}