#include<stdio.h> 
#include<stdbool.h>

struct Node{
    int data;
    Node* link; 
};

struct List{
    Node* first;
    Node* last; 
};

void Init(List &l)
{
    l.first = l.last = NULL; 
}

Node* GetNode(int x)
{
    Node* p = new Node;
    if (p==NULL) return NULL;
    p->data = x;
    p->link = NULL;
    return p;
}

void AddFirst(List &l, Node* new_ele)
{
    if(l.first == NULL)
    {
        l.first = new_ele; 
        l.last = l.first;
    }
    else
    {
        new_ele->link = l.first;
        l.first = new_ele;
    }
}

void InsertFisrt(List &l, int x)
{
    Node* new_ele = GetNode(x);
    if(new_ele == NULL) return; 
    AddFirst(l, new_ele);
}

void CreateListFirst(List &l)
{
    int x; 
    do
    {
        printf("Nhap gia tri cho danh sach(Nhap -1 de ket thuc nhap): ");
        scanf("%d", &x); 
        if(x == -1) break;
        InsertFisrt(l, x);
    }while(x != -1);
}

void PrintList(List &l)
{
    Node* p = l.first; 
    while(p!=NULL)
    {
        printf("%3d", p->data);
        p = p->link;
    }
}

long SumEvenNumber(List &l)
{
    Node* p=l.first;
    long sum = 0; 
    while(p!=NULL)
    {
        if(p->data%2==0) sum+=p->data;
        p = p->link;
    }
    return sum;
}

bool Search(List &l, int x)
{
	Node* p = l.first;
	if(p == NULL) return NULL;
	while(p!=NULL)
	{
		if(p->data == x) return p; 
		p = p -> link;
	}
	return NULL;
}

void AddLast(List &l, Node* new_ele)
{
	if(l.first == NULL)
    {
        l.first = new_ele; 
        l.last = l.first;
    }
    else
    {
    	l.last->link = new_ele;
    	l.last = new_ele;
    }
}

void InsertLast(List &l, int x)
{
    Node* new_ele = GetNode(x);
    if(new_ele == NULL) return; 
    AddLast(l, new_ele);
}

void CreateListLast(List &l)
{
    int x; 
    do
    {
        printf("Nhap gia tri cho danh sach(Nhap -1 de ket thuc nhap): ");
        scanf("%d", &x); 
        if(x == -1) break;
        InsertLast(l, x);
    }while(x != -1);
}

void InsertFisrt_CheckX(List &l, int x)
{
    Node* new_ele = GetNode(x);
    if(new_ele == NULL) return;

	Node* p = l.first;
	int flag = 1;
	while(!p)
	{
		if(p->data == new_ele->data) flag = 0;
		p = p->link;
    }
    if(flag = 1) AddFirst(l, new_ele);
}

void CreateListFirst_CheckX(List &l)
{
    int x; 
    do
    {
        printf("Nhap gia tri cho danh sach(Nhap -1 de ket thuc nhap): ");
        scanf("%d", &x); 
        if(x == -1) break;
        InsertFisrt_CheckX(l, x);
    }while(x != -1);
}

void Separating_List(List &l, List &l1, int x);
{
	Node* p = l.first;
	Node* q = l1.first;
}

int main()
{
        List l, l1;

        Init(l);
        CreateListLast(l);
        PrintList(l);
        
//        if(Search(l, 3) == NULL) 
//		printf("Khong Ton tai x trong danh sach");
//        else 
//		printf("Ton Tai X trong danh sach");
        
}
