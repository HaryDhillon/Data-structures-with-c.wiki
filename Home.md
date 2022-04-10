Welcome to the Data-structures-with-c wiki!.
This is code for creating linked list and triverse our linked list.

#include<stdio.h>
#include<stdlib.h>
struct node{
int data;
struct node * next
};
int main()

{
   
 struct node * head,* p;
int i,n;
puts("Enter the node in linked list");
scanf("%d",&n);
head=(struct node*) malloc (sizeof(struct node));
 
scanf("%d",&(head->data));
p=head;
for(i=1;i<n;i++){
 p->next=(struct node*) malloc (sizeof (struct node));
scanf("%d",&(p->data));
p->next=NULL;
}

while(head!= NULL){
printf("%d ",(head->data));
head=head->next;
}

    return 0;
}
