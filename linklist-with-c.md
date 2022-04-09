#include<stdio.h>
#include<stdlib.h>
struct node {
    int data;
    struct node *next;
} ;
struct node  *head ;
void create();
void display( struct node *);
void insertbeg();
void insertlst();
void search();

int main()
{
    int n,choice,i,count=0;

    for(i=0; i<1; count++) {

        printf("\n1:For creating a linklist\n2:For displaying linklist\n 3:Insertion in liklist; ");
        scanf("%d",&choice);
        switch(choice) {
        case 1:
            create();
            break;
        case 2:
            display(head);
            break;
        case 3:
            insertbeg();
            break;
        case 4:
            insertlst();
            break;
        case 5:
            search();

        case 8:
            i=2;
            break;

        }


    }
    return 0;
}
void create() {
    int i,n;
    struct node *p;
    puts("\nEnter the length of linklist");
    scanf("%d",&n);

    head=(struct node *) malloc (sizeof( struct node));
    head->next=NULL;
    printf("\nEnter the value of node:");
    scanf("%d",&(head->data));

    p=head;

    for(i=1; i<n; i++) {
        p->next=(struct node *) malloc (sizeof( struct node));
        p=p->next;
        scanf("%d",&(p->data));
        p->next=NULL;
    }
    display( head);
}
void display( struct node *head) {

    if(head==NULL)
        printf("\nCreate linklist");
    else {
        while(head!=NULL) {
            printf("%d->",(head->data));
            head=head->next;
        }
        printf("NULL\n");
    }
}
void insertbeg() {
    struct node * start;

    printf("\nEnter the number want to insert:");

    start=(struct node *) malloc(sizeof(struct node));
    scanf("%d",&start->data);
    start->next=head;
    head=start;
    display(head);
}
void insertlst() {
    struct node *last,*temp;
    printf("\nEnter the number insert in last:");
    last=(struct node *) malloc(sizeof(struct node));
    scanf("%d",&last->data);
    temp=head;
    while(temp->next!=NULL) {
        temp=temp->next;
    }
    temp->next=last;
    last->next=NULL;


    display(head);

}
void search() {
    int num,i=0;
    struct node *comp;
    printf("\nEnter the number you want search:");
    scanf("%d",&num);
    comp=head;
    while(comp!=NULL) {
        i++;
        if(comp->data==num) {
            printf("%d is avalilable in list",num);
            printf("\n%d is position of number:",i);
        }
        comp=comp->next;


    }


}