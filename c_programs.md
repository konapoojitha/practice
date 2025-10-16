# C Programming Practice Problems

### 1.to set and clear a particular bit
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,pos;
    scanf("%d",&num);
    scanf("%d",&pos);
    if(num > 0)
    {
        //num = num &~(1<<pos);
        num = num | (1<<pos)
        
    }
    printf("number:%d",num);
}
```

### 2.reverse a string using poniters
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

void reverse_str(char *start,char *end)
{
   char temp;
   while(start < end)
   {
       temp = *start;
       *start = *end;
       *end = temp;
       *start++;
       *end--;
   }
}
int main()
{
    char str[] = "pointer";
    char *start = str;
    char *end = str+strlen(str)-1;
    reverse_str(start,end);
    printf("%s",str);
}
```
### 3.count no.of set bits and clear bits in a number?
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,setcount=0,clearcount=0;
    printf("enter number: ");
    scanf("%d",&num);
    while(num>0)
    {
        if((num & 1) == 1)
        {
            setcount++;
        }
        else
        {
            clearcount++;
        }
        num = num >> 1;
    }
    printf("setcount :%d\n",setcount);
    printf("clearcount :%d",clearcount);
}
```
```c
//count number of setbits wihout using bitwise
#include<stdio.h>
#include<stdlib.h>
#include<stdint.h>

int main()
{
    int num,rem,count=0;
    printf("enter the number:\n");
    scanf("%d",&num);
    while(num > 0)
    {
        rem = num%2;
        if(rem == 1)
        {
            count++;
        }
        num = num/2;
    }
    printf("number of setbits :%d\n",count);
}
```
### 4.check number is power of 2
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,setcount=0;
    printf("enter number: \n");
    scanf("%d",&num);
    while(num>0)
    {
        if(num&1 ==1)
        {
            setcount++;
        }
        num=num>>1;
    }
    if(setcount == 1)
    {
        printf("power of 2\n");
    }
    else
    {
        printf("not a power of 2");
    }
    
}
```
### 5.check number is power of 4
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,pos=0;
    printf("enter number: \n");
    scanf("%d",&num);
    if((num&(num-1))==0)
    {
        while(num>1)
        {
            num = num>>1;
            pos++;
        }
        if(pos%2 == 0)
        {
            printf("power of 4\n");
        }
        else
        {
            printf("not a power of 4\n ");
        }
    }
    else
    {
        printf("not a power of 4");
    }
}
```
### 6.power of 8 --> if(position % 3 == 0)

### 7.power of 16 --> if(position % 4 == 0)

### 8.set a range of bits
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,start=3,end=6;
    printf("enter number: \n");
    scanf("%d",&num);
    for(int i= start;i<end;i++)
    {
        num = num | (1<<i);
    }
    printf("%d",num);
    
    
}
```
### 9.clear a range of bits
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,start=2,end=6;
    printf("enter number: \n");
    scanf("%d",&num);
    for(int i= start;i<end;i++)
    {
        num = num &~ (1<<i);
    }
    printf("%d",num);
    
    
}
```
### 10.toggle a range of bits
```
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,start=2,end=6;
    printf("enter number: \n");
    scanf("%d",&num);
    for(int i= start;i<end;i++)
    {
        num = num ^ (1<<i);
    }
    printf("%d",num);
}
```
### 11.program to size of struct with and without padding
```c
#include <stdio.h>

struct normalStruct {
    char a;
    int b;
    char c;
};

struct __attribute__((packed)) packedStruct {
    char a;
    int b;
    char c;
};

int main() {
    printf("Size of normalStruct: %lu bytes\n", sizeof(struct normalStruct));
    printf("Size of packedStruct: %lu bytes\n", sizeof(struct packedStruct));
    return 0;
}
```
### 12.create an array using dma calls and find their sum of elements
```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int sum=0;
    int *arr =(int *)malloc(5*sizeof(int));
    //int *arr =(int *)calloc(5,sizeof(int));
    for(int i=0;i<5;i++)
    {
        scanf("%d",&arr[i]);
    }
    for(int i = 0;i<5;i++)
    {
        sum += arr[i];
    }
    printf("sum: %d",sum);
    
    free(arr);
}
```
### 13.simple code for function pointer
```c
#include <stdio.h>
#include <stdlib.h>

int test(int a,int b)
{
    return a+b;
}

int main()
{
    int (*fptr)(int,int) = &test;
    int res = (*fptr)(5,10);
    printf("%d",res);
}
```
### 14.program to implement function pointer in callback function
```c
#include <stdio.h>
#include <stdlib.h>

int test1(int a,int b)
{
    printf("sum:%d",a+b);
    return 0;
}

int test2(int a,int b)
{
    printf("sum:%d",a-b);
    return 0;
}

int test3(int a,int b)
{
    printf("sum:%d",a*b);
    return 0;
}

int hp(int (*fptr)(int,int))
{
    (*fptr)(2,5);
    return 0;
}
int main()
{
    hp(test1);
    hp(test2);
    hp(test3);
}
```
### 15.return a function pointer in a function
```c
#include<stdio.h>

char type_A(char x)
{
    printf("%c\n",x);
    return x;
}
char type_B(char y)
{
    printf("%c\n",y);
    return y;
}
char type_C(char z)
{
    printf("%c\n",z);
    return z;
}
char (*hp(char w))(char)
{
    if(w=='A'||w=='a')
        return type_A;
    else if(w=='B'||w=='b')
        return type_B;
    else if(w=='C'||w=='c')
        return type_C;
    else
        printf("invalid input\n");
        return NULL;
}
void main()
{
    char a;
    printf("Enter character\n");
    scanf("%c",&a);
    char(*HP)(char)=hp(a);
    if(HP!=NULL)
        HP(a);
    
}
```
### 16.find maximum and minimum element in array
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int n,temp;
    printf("enter the number of elements in an array: ");
    scanf("%d",&n);
    int arr[n];
    printf("enter the array elements: ");
    for(int i=0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    int min = arr[0],max = arr[0];
    for(int i=0;i<n;i++)
    {
        if(arr[i]<min)
        {
            min = arr[i];
        }
        if(arr[i]>max)
        {
            max = arr[i];
        }
    }
    printf("minimum element: %d\n",min);
    printf("maximum element: %d",max);
}
```
### 17.program to find sum in one thread and subtraction in one thread
```c
#include<stdio.h>
#include<stdlib.h>
#include<pthread.h>

pthread_mutex_t mt;

void *sum_thread(void *args)
{
    int a = 10,b = 5;
    printf("a+b : %d\n",a+b);
}

void *sub_thread(void *args)
{
     int a = 10,b = 5;
    printf("a-b : %d",a-b);
}

int main()
{
    pthread_t th1,th2;
    pthread_create(&th1,NULL,sum_thread,NULL);
    pthread_create(&th2,NULL,sub_thread,NULL);
    
    pthread_join(th1,NULL);
    pthread_join(th2,NULL);
    
}
```
### 18.program to print even numbers in one thread and odd numbers in another thread using condition variable
```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

#define NUM 10

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;

int count = 0;
int turn = 0;  // 0 for even, 1 for odd

void* print_even(void* arg)
{
    while (count < NUM)
    {
        pthread_mutex_lock(&mutex);
        while (turn != 0)
            pthread_cond_wait(&cond, &mutex);

        if (count < NUM && count % 2 == 0)
        {
            printf("%d is even\n", count);
            count++;
            turn = 1;
            pthread_cond_signal(&cond);
        }

        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

void* print_odd(void* arg)
{
    while (count < NUM)
    {
        pthread_mutex_lock(&mutex);
        while (turn != 1)
            pthread_cond_wait(&cond, &mutex);

        if (count < NUM && count % 2 == 1)
        {
            printf("%d is odd\n", count);
            count++;
            turn = 0;
            pthread_cond_signal(&cond);
        }

        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

int main()
{
    pthread_t t1, t2;

    pthread_create(&t1, NULL, print_even, NULL);
    pthread_create(&t2, NULL, print_odd, NULL);

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    return 0;
}
 ```
### 19.program to rotate an array left by 2
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int n,temp;
    printf("enter the number of elements: ");
    scanf("%d",&n);
    int arr[n];
    for(int i=0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    for(int i=0;i<=2;i++)
    {
        temp = arr[0];
        for(int j=0;j<n-1;j++)
        {
            arr[j] = arr[j+1];
        }
        arr[n-1] = temp;
    }
    for(int i=0;i<n;i++)
    {
        printf("%d",arr[i]);
    }
}
```
### 20.program to extract numbers in a string
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    char str[] = "a1bc23d45";
    int count = 0;
    char ext[count];
    for(int i = 0;str[i] != '\0';i++)
    {
        if(str[i] >= '0' && str[i] <= '9')
        {
            ext[count++] = str[i];
        }
    }
    ext[count] = '\0';
    for(int i = 0;i<count;i++)
    {
        printf("%c ",ext[i]);
    }
    
}
```
### 21.find a substring in a sentence and count
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main()
{
    char str[100], sub[20];
    int i, j, count = 0;

    printf("Enter main string: ");
    fgets(str, 100, stdin);  
    int len = strlen(str);
    if (len > 0 && str[len - 1] == '\n')
    {
        str[len - 1] = '\0';
    }
    printf("Enter substring to search: ");
    fgets(sub, 20, stdin);  
    len = strlen(sub);  
    if (len > 0 && sub[len - 1] == '\n')
    {
        sub[len - 1] = '\0';
    }

    for (i = 0; str[i] != '\0'; i++)
    {
        for (j = 0; sub[j] != '\0'; j++)
        {
            if (str[i + j] != sub[j])
            {
                break;
            }
        }
        if (sub[j] == '\0')
        {
            count++;
        }
    }

    printf("Substring found %d time(s).\n", count);
    return 0;
}
```
### 22.count number of words in a string
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    char str[100],wcount=0;
    printf("enter a string: ");
    fgets(str,100,stdin);
    int size = strlen(str)-1;
    for(int i=0;i<=size;i++)
    {
        if(str[i] == ' ')
        {
            wcount++;
        }
    }
   printf("no of words: %d\n",wcount+1); 
}
```
### 23.linkedlists
```c
#include<stdio.h>
#include<stdlib.h>

struct linkedlist{
    int data;
    struct linkedlist *link;
};

struct linkedlist *head = NULL;

void list_creation()
{
    struct linkedlist *newnode = NULL;
    struct linkedlist *temp = NULL;
    int numofnodes;
    printf("enter the number of node u want:");
    scanf("%d",&numofnodes);
    for(int i=0;i<numofnodes;i++)
    {
        newnode = (struct linkedlist*)malloc(sizeof(struct linkedlist));
        if(newnode == NULL)
        {
            printf("error while allocating memory\n");
            return;
        }
        int value;
        printf("enter the data: ");
        scanf("%d",&value);
        newnode -> data = value;
        if(head == NULL)
        {
            head = temp = newnode;
        }
        else
        {
        temp -> link = newnode;
        temp = newnode;
        }
        
    }
    printf("\n");
}

void display()
{
    struct linkedlist *temp = head;
    while(temp)
    {
        printf("node : %d\n",temp->data);
        temp = temp->link;
    }
    printf("\n");
}

void add_node_at_beg()
{
    struct linkedlist *newnode = (struct linkedlist*)malloc(sizeof(struct linkedlist));
    newnode -> data = 100;
    newnode -> link = head;
    head = newnode;
    printf("\n");
}

void add_node_at_end()
{
    struct linkedlist *newnode = (struct linkedlist*)malloc(sizeof(struct linkedlist));
    struct linkedlist *temp = head;
    newnode -> data = 200;
    newnode -> link = NULL;
    while(temp -> link)
    {
        temp = temp -> link;
    }
    temp -> link = newnode;
    printf("\n");
}

void del_node_at_beg()
{
    struct linkedlist *temp = head;
    head = temp -> link;
    free(temp);
    printf("\n");
    
}

void del_node_at_end()
{
    struct linkedlist *temp = head;
    struct linkedlist *prev = NULL;
    while(temp -> link)
    {
        prev = temp;
        temp = temp -> link;
    }
    free(temp);
    prev -> link = NULL;
    printf("\n");
}

int main()
{
    list_creation();
    display();
    add_node_at_beg();
    display();
    add_node_at_end();
    display();
    del_node_at_beg();
    display();
    del_node_at_end();
    display();
}
```
### 24.reverse linked_list
```c
#include<stdio.h>
#include<stdlib.h>

struct linkedlist{
    int data;
    struct linkedlist *link;
};

struct linkedlist *head = NULL;
//struct linkedlist *temp;

void reverse_list()
{
    struct linkedlist *temp = NULL;
    struct linkedlist *prev = NULL;
    
    while(head)
    {
        temp  = head -> link;
        head -> link = prev;
        prev = head;
        head = temp;
    }
    head = prev;
}

void list_display()
{
 struct linkedlist *temp = head;
 if(temp == NULL)
 {
     printf("list is empty\n");
     return;
 }
 printf("reversed linked list nodes :");
 while(temp)
 {
     printf("%d",temp -> data);
     temp = temp -> link;
 }
 printf("\n");
}

void list_creation()
{
    struct linkedlist *newnode = NULL;
    struct linkedlist *temp = NULL;
    int numberofnodes=0;
    printf("enter no of nodes: ");
    scanf("%d",&numberofnodes);
    for(int i=0;i<numberofnodes;i++)
    {
    newnode = (struct linkedlist *)malloc(sizeof(struct linkedlist));
    if(newnode == NULL)
    {
        printf("error while allocating memory\n");
        return;
    }
    int value;
    printf("enter value:");
    scanf("%d",&value);
    newnode->data = value;
    newnode->link = NULL;
    if(head == NULL)
    {
        head = temp = newnode;
    }
    else
    {
        temp -> link = newnode;
        temp = newnode;
    }
    }
    printf("\n");
    
}

int main()
{
    list_creation();
    reverse_list();
    list_display();
}
```
### 25.Allocate memory for string dynamically
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    char *str;
    int n;
    printf("enter n value: ");
    scanf("%d ",&n);
    str = (char *)malloc(n*sizeof(char));
    printf("enter the string\n");
    //getchar();
    fgets(str,n+1,stdin);
    printf("%s",str);
}
```
### 26.two strings equal or not
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    char str1[100],str2[100];
    printf("enter the 1st string:\n");
    scanf("%s",str1);
    printf("enter the 2nd sring:\n");
    scanf("%s",str2);
    int size1 = strlen(str1);
    int size2 = strlen(str2);
    int flag = 0;
    if(size1 != size2)
    {
        printf("string lenghths are not equal\n");
    }
    for(int i = 0;str1[i] != '\0';i++)
    {
        if(str1[i] != str2[i])
        {
            flag = 1;
            break;
        }
    } 
    if(flag == 0)
    {
        printf("strings are equal\n");
    }
    else
    {
        printf("strings are not equal\n");
    }
}
```
### 27.string palindrome or not
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    char str[100];
    printf("enter the string:\n");
    scanf("%s",str);
    int size = strlen(str);
    int flag = 0;
    for(int i = 0;str[i] != size/2;i++)
    {
        if(str[i] != str[size - 1])
        {
            flag = 1;
            break;
        }
        size--;
    }
    if(flag == 0)
    {
        printf("palidrome\n");
    }
    else
    {
        printf("not palindrome\n");
    }
}
```
### 28.remove duplicate characters in a string
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    char str[100];
    printf("enter the string:\n");
    scanf("%s",str);
    int size = strlen(str);
    for(int i = 0;str[i] != '\0';i++)
    {
        for(int j = i+1;str[j] != '\0';)
        {
            if(str[i] == str[j])
            {
                 for (int k = j; str[k] != '\0'; k++)
                 {
                    str[k] = str[k + 1];
                 }
            }
            else
            {
                j++;
            }
        }
    }
    printf("%s ",str);
}
```
### 29.Program to find length of the string without using strlen()
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int strlength(char *str)
{
    int count = 0;
    while(*str != '\0')
    {
        count++;
        str++;
    }
    return count;
}
int main()
{
    char str[100];
    printf("enter the string:\n");
    scanf("%s",str);
    int len = strlength(str);
    printf("length of a string: %d\n",len);
}
```
```c
//using single variable
#include<stdio.h>
#include<stdlib.h>
#include<stdint.h>

int strlength(char str[])
{
    int i = 0;
    //int length = 0;
    for( i = 0;str[i] != '\0';i++)
    {
    //   length++;
         
    }
    return i;
}

int main()
{
    char str[20];
    printf("enter the string:\n");
    scanf("%s",str);
    int res = strlength(str);
    printf("length of the string:%d\n",res);
}
```
### 30.Count number of vowels and consonants in a string
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<ctype.h>

int main()
{
    char str[100];
    printf("enter the string:\n");
    scanf("%s",str);
    int vcount = 0;
    int ccount=0;
    for(int i = 0;str[i] != '\0';i++)
    {
       str[i] = tolower(str[i]);
        if(str[i] == 'a' || str[i] == 'e' || str[i] == 'i' || str[i] == 'o' || str[i] == 'u')
        {
           vcount++;
        }
        else
        {
            ccount++;
        }
    }
    printf("vowels count : %d\n",vcount);
    printf("consonants count : %d\n",ccount);
}
```
### 31.Addition two numbers using bitwise
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num1,num2;
    printf("enter the numbers:\n");
    scanf("%d%d",&num1,&num2);
    while(num2 != 0)
    {
        int carry = num1 & num2;
        num1 = num1^num2;
        num2 = carry << 1;
    }
    
    printf("sum : %d\n",num1);
}
```
### 32.Multiplication of two numbers 
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num1,num2;
    printf("enter the numbers:\n");
    scanf("%d%d",&num1,&num2);
    int result = 0;
    while(num2 > 0)
    {
        if(num2&1)
        {
            result += num1;
        }
        
        num1 <<= 1;
        num2 >>= 1;
    }
    printf("mul = %d\n",result);
}
```
### 33.subtraction of two numbers
```c
#include<stdio.h>
int main()
{
        int a;
        int b;
        scanf("%d %d",&a,&b);
        int carry=0;
        b=~b+1;

        while(b!=0)
        {
                carry=a&b;
                a=a^b;
                b=carry<<1;
        }
        printf("%d",a);
}
```
### 34.count substrings in a string
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    char str[100];
    char substr[100];

    printf("Enter a string:\n");
    scanf("%s", str);

    printf("Enter the substring:\n");
    scanf("%s", substr);

    int count = 0;
    int i, j;

    for(i = 0; str[i] != '\0'; i++)
    {
        for(j = 0; substr[j] != '\0'; j++)
        {
            if(str[i + j] != substr[j])
                break;
        }

        if(substr[j] == '\0')
        {
            count++;
        }
    }

    if(count)
    {
        printf("Substring found %d time(s)\n", count);
    }
    else
    {
        printf("Substring not found\n");
    }

    return 0;
}
```
### 35.program to sum adjacent elements of an array and print highest element
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int n,sum=0,maxsum=0;
    printf("enter the number of elements:\n");
    scanf("%d",&n);
    int arr[n];
    for(int i = 0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    for(int i = 0;i<n-1;i++)
    {
        sum = arr[i] + arr[i+1];
        if(sum > maxsum)
        {
            maxsum = sum;
        }
    }
    
    printf("sum :%d\n",maxsum);
}
```
### 36.Find the two non-repeating elements in an array where every other element repeats twice.
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int n;
    printf("enter the number of elements:\n");
    scanf("%d",&n);
    int arr[n];
    for(int i = 0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    printf("non repeated elements:\n");
    for(int i = 0;i<n;i++)
    {
        int flag = 0;
        for(int j = 0;j<n;j++)
        {
            if(i !=j && arr[i] == arr[j])
            {
                flag = 1;
                break;
            }
        }
        if(flag == 0)
        {
            printf("%d ",arr[i]);
        }
    }
}
```
### 37.find the size of structure
```c
#include<stdio.h>
#include<stdlib.h>

struct size{
    char a;
    long b;
    int c;
    char d;
    short e;
    char f;
};

int main()
{
   printf("%ld\n",sizeof(struct size));
}
```
### 38.find the size of structure
```c
#include<stdio.h>
#include<stdlib.h>

struct size{
    int a;
    char b;
    long c;
    char d;
    double e;
};

int main()
{
   printf("%ld\n",sizeof(struct size));
}
```
### 39.convert decimal to binary
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num;
    printf("enter the number:\n");
    scanf("%d",&num);
    int bin[32];
    int i = 0;
    while(num > 0)
    {
        bin[i++] = num%2;
        num=num/2;
    }
    for(int j = i-1;j>=0;j--)
    {
        printf("%d",bin[j]);
    }
}

or
//without using bitwise
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,base = 1,bin = 0,rem = 0;
    printf("enter the number:\n");
    scanf("%d",&num);
    while(num > 0)
    {
        rem = num % 2;
        bin = bin + (base * rem);
        num = num/2;
        base = base * 10;
    }
    printf("binary:%d ",bin);
}
```
### 40.convert binary to decimal
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,base = 1,bin = 0,rem = 0;
    printf("enter the number:\n");
    scanf("%d",&num);
    while(num > 0)
    {
        rem = num % 10;
        dec = dec + (base * rem);
        num = num/10;
        base = base * 2;
    }
    printf("binary:%d ",dec);
}
```
### 41.how many bits to be toggled to change from one number to another number
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num1,num2,count = 0;
    printf("enter the number:\n");
    scanf("%d",&num1);
    printf("enter the 2nd number to be change:\n");
    scanf("%d",&num2);
    int res_diff = num1^num2;
    while(res_diff)
    {
        if(res_diff & 1 )
        {
            count++;
        }
        res_diff>>=1;
    }
    printf("number of bits to be toggled:%d\n",count);
}
```
### 42.largest of three numbers using ternary operator
```c
#include <stdio.h>

int main() 
{
    int a,b,c;
    printf("enter the values of a,b,c:\n");
    scanf("%d%d%d",&a,&b,&c);
    
    int max = (a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c);
    
    printf("Maximum value is: %d\n", max);
    return 0;
}
```
### 43.Find the longest word in a string
```c
#include <stdio.h>

int main() 
{
    char str[100], longest[100];
    int i = 0, max = 0, start = 0;
    int curr_len = 0, max_start = 0;

    printf("Enter the string:\n");
    fgets(str, 100, stdin);

    while (str[i] != '\0') {
        if (str[i] == '\n') {
            str[i] = '\0';
            break;
        }
        i++;
    }

    i = 0;
    while (1) {
        if (str[i] != ' ' && str[i] != '\0') {
            curr_len++;
        } else {
            if (curr_len > max) {
                max = curr_len;
                max_start = start;
            }
            curr_len = 0;
            start = i + 1;
        }

        if (str[i] == '\0')
            break;

        i++;
    }

    for (i = 0; i < max; i++) {
        longest[i] = str[max_start + i];
    }
    longest[i] = '\0';

    printf("The longest word is: %s\n", longest);
    printf("Length of the longest word: %d\n", max);

    return 0;
}
```
### 44.Clear a rightmost set bit
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
	int num,mask = 0;
	printf("enter the number:\n");
	scanf("%d",&num);
	if(num > 0)
	{
		for(int i = 0; i<32; i++)
		{
			mask = 1<<i;
			if(num & mask)
			{
				num = num & (~mask);
				break;
			}

		}
        printf("result : %d",num);
	}
}
```
### 45.highest sum of 4 consecutive elements and print sum and those elements
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
	int n,sum = 0,maxsum = 0,pos;
	printf("enter the number of elements:\n");
	scanf("%d",&n);
	int arr[n];
	for(int i = 0;i<n;i++)
	{
	    scanf("%d",&arr[i]);
	}
	for(int i = 0;i<=n-4;i++)
	{
	    sum = 0;
	    for(int j = i;j<i+4;j++)
	    {
	        sum += arr[j];
	    }
	    if(sum > maxsum)
	    {
	        pos = i;
	        maxsum = sum;
	    }
	}
	printf("elemnts:\n");
	for(int i = pos;i< pos+4;i++)
	{
	    printf("%d ",arr[i]);
	}
	printf("max sum :\n%d\n",maxsum);
}
```
### 46.swap adjacent 4 bits in a 32 bit
```c
#include<stdio.h>
#include<stdlib.h>
#include<stdint.h>

uint32_t swap_bytes(uint32_t x)
{
    uint32_t result = 0;
    
    result |= (x & 0x0000000F) << 4;
    result |= (x & 0x000000F0) >> 4;
    result |= (x & 0x00000F00) << 4;
    result |= (x & 0x0000F000) >> 4;
    result |= (x & 0x000F0000) << 4;
    result |= (x & 0x00F00000) >> 4;
    result |= (x & 0x0F000000) << 4;
    result |= (x & 0xF0000000) >> 4;
    return result; 
}
int main()
{
    uint32_t x = 0x12345678;
    x = swap_bytes(x);
    printf("%x\n",x);
    return 0;
}
```
### 47.add elemen to an array
```c
#include<stdio.h>
#include<stdlib.h>
#include<stdint.h>

int main()
{
    int n;
    printf("initial value of n :%d\n",n);
    printf("enter the number of elements:\n");
    scanf("%d",&n);
    int arr[n];
    for(int i = 0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    int new_ele;
    printf("enter the new element\n");
    scanf("%d",&new_ele);
    arr[n] = new_ele;
    n++;
    printf("Array after adding element:\n");
    for(int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }

    return 0;
}
```
### 48.clear alternate bits 
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num;
    printf("enter a number:\n");
    scanf("%d",&num);
    for(int i = 0;i < 32;i++)
    {
        if(i%2 == 0)
        {
            num = num & ~(1<<i);
        }
    }
    printf("result : %d\n",num);
}
```
### 49.replace 0's in a decimal number with 1's
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num,digit,res = 0,place = 1;
    printf("enter the number:\n");
    scanf("%d",&num);
    
    if(num == 0)
    {
        num = 1;
    }
    else
    {
        while(num > 0)
        {
            digit = num %10;
            if(digit == 0)
            {
                digit = 1;
            }
            res += digit * place;
            place *= 10;
            num = num/10;
        }
    }
    printf("result:%d\n",res);
}
```
```c
or
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main() {
    int num;
    char str[20];
    printf("Enter number: ");
    scanf("%d", &num);

    sprintf(str, "%d", num);  // Convert int to string

    for (int i = 0; str[i]; i++) {
        if (str[i] == '0') str[i] = '1';
    }

    int result = atoi(str);  // Convert back to int
    printf("Result: %d\n", result);

    return 0;
}
```
### 50.to add 1 to a given number using bitwise
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
  int num;
  printf("enter a number:\n");
  scanf("%d",&num);
  
  for(int i = 0;i<32;i++)
  {
      int mask = 1<<i;
      if((num & mask) != 0) 
      {
          num = num & ~(mask);
      }
      else
      {
          num = num | mask;
          break;
      }
  }
  printf("result:%d\n",num);
}
```
```c
or
#include <stdio.h>
#include <string.h>

int main() 
{
    char str[100];
    printf("Enter a number: ");
    scanf("%s", str);  

    int len = strlen(str);

    printf("Reversed number: ");
    for (int i = len - 1; i >= 0; i--) 
    {
        printf("%c", str[i]); 
    }
    printf("\n");

    return 0;
}
```
### 51.program to remove white spaces in a string without using another array
```c

#include<stdio.h>
#include<string.h>

int main()
{
    char str[100];
    fgets(str,100,stdin);
    int len=strlen(str);
    for(int i=0;i<len;i++)
    {
        if(str[i]==' ')
        {
        for(int j=i;j<len-1;j++)
        {
            str[j]=str[j+1];
        }
        i--;
        len--;
    }
    }
    printf("%s",str);
}
```
### 52.captalize each word in a sentence
```c
#include<stdio.h>
#include<stdlib.h>
#include<ctype.h>
#include<string.h>

int main()
{
    int n;
    printf("enter the size of sentence\n");
    scanf("%d",&n);
    getchar();
    char str[n+1];
    printf("enter the sentence:\n");
    fgets(str,n+1,stdin);
    
    for(int i = 0;str[i] != '\0';i++)
    {
        if(i == 0)
        {
            //str[i] = toupper(str[i]);
            str[i] = str[i] - 32;
        }
        else if(str[i] == ' ' || str[i] == ',' || str[i] == '.')
        {
            if(str[i+1] >= 'a' && str[i+1] <= 'z')
            {
            //str[i+1] = toupper(str[i+1]);
            str[i+1] = str[i+1] - 32;
            }
        }
    }
    printf("result:%s\n",str);   
}
```
### 53.code to print hello world
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    if(printf("hello ") == 0)
    {
        printf("hello");
    }
    else
    {
        printf("world");
    }
}
```
### 54.character with highest frequency
```c

#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    int n;
    printf("enter the size of sentence:\n");
    scanf("%d",&n);
    char str[n],freq;
    int arr[n],count = 0,maxcount = 0;
    printf("enter the string:\n");
    getchar();
    fgets(str,n+1,stdin);
    int i = 0;
    int len = strlen(str);
    for(i = 0;i<len;i++)
    {
        if (str[i] == ' ' || str[i] == '\n') 
        {
          continue;
        }
        count = 1;
        for(int j = 0;j<len;j++)
        {
            if(str[i] == str[j])
            {
                count++; 
            }
        }
        if(maxcount < count)
        {
            maxcount = count;
            freq = str[i];
        }
    }
    printf("frequency of character:%c\n",freq);
    return 0;
}
```
or
```
#include<stdio.h>
#include<string.h>
int main()
{
    char str[100];
    fgets(str,100,stdin);
    char maxchar;
    str[strcspn(str,"\n")]='\0';
    //scanf("%s",str);
    int visited[100]={0};
    int max=0;
    for(int i=0;str[i]!='\0';i++)
    {
        if(str[i]==' ')
        {
            continue;
        }
        if(visited[i]==1)
        {
            continue;
        }
        int count=0;
        for(int j=0;str[j]!='\0';j++)
        {
            if(str[i]==str[j])
            {
                count++;
                visited[j]=1;
            }
        }
        if(count>max)
        {
            max=count;
            maxchar=str[i];
        }
    }
      printf("%c count is %d\n",maxchar,max);
}
```
### 55.move all the zeros to right side of the array
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int n,count = 0;
    printf("enter the number of elements:");
    scanf("%d",&n);
    int arr[n];
    for(int i = 0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    for(int i = 0;i<n-count;i++)
    {
        if(arr[i] == 0)
        {
            for(int j = i;j<n-1;j++)
            {
               arr[j] = arr[j+1];
               //arr[n-1] = 0;
            }
            arr[n-1] = 0;
            count++;
            i--;
        }
    }
    printf("array elements:\n");
    for(int i = 0;i<n;i++)
    {
        printf("%d ",arr[i]);
    }
}
```
### 56.remove special characters from a sentence,print only alphabets
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    int n;
    printf("enter the number of characters\n");
    scanf("%d",&n);
    getchar();
    char str[n];
    fgets(str,n+1,stdin);
    for(int i = 0;str[i] != '\0';i++)
    {
       if((str[i] >= 65 && str[i] <= 90) || str[i] >= 97 && str[i] <= 122)
       {
           printf("%c",str[i]);
       }
    }
}
```
### 57.find pairs of sum in an array
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main()
{
    int n;
    printf("enter the number of elements\n");
    scanf("%d",&n);
    int arr[n];
    int sum = 6;
    for(int i = 0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    for(int i = 0;i<n;i++)
    {
        for(int j = i+1;j<n;j++)
        {
          if(arr[i] + arr[j] == sum)
          {
            printf("%d %d\n",arr[i],arr[j]);
            break;
          }
        }
    }
}
```
### 58.perform xor operation without using xor operator
```c
#include<stdio.h>
#include<stdlib.h>

int main()
{
    int num1,num2;
    printf("enter the numbers:\n");
    scanf("%d%d",&num1,&num2);
    int bin[32];
    int i = 0;
    while(num1 !=0 || num2 != 0)
    {
        if(((num1 & 1) == 0 && (num2 & 1) == 1) || ((num1 & 1) == 1 && (num2 & 1) == 0))
        {
            bin[i] = 1;
        }
        else
        {
            bin[i] = 0;
        }
        num1 = num1>>1;
        num2 = num2>>1;
        i++;
    }
    for(int j = i-1;j>=0;j--)
    {
        printf("%d",bin[j]);
    }
    int result = binaryToDecimal(bin,i);
    printf("\ndecimal value:%d\n",result);
}

int binaryToDecimal(int bin[], int n)
{
    int dec = 0, base = 1;
    for (int i = n - 1; i >= 0; i--)   
    {
        dec += bin[i] * base;
        base *= 2;
    }
    return dec;
}
```
### circular linkedlist
```c
#include<stdio.h>
#include<stdlib.h>

struct linkedlist{
        int data;
        struct linkedlist *link;
};

struct linkedlist *head = NULL;

void list_creation()
{
        static struct linkedlist *temp = NULL;
        struct linkedlist *newnode = NULL;
        int num_of_nodes;
        printf("enter the number of nodes :");
        scanf("%d",&num_of_nodes);
        for(int i = 0;i<num_of_nodes;i++)
        {
                newnode = (struct linkedlist *)malloc(sizeof(struct linkedlist));
                if(newnode == NULL)
                {
                        printf("error while creating node\n");
                        return 1;
                }
                int value;
                printf("enter the value:");
                scanf("%d",&value);
                newnode->data = value;
                newnode->link = NULL;
                if(head == NULL)
                {
                        head = temp = newnode;
                }
                else
                {
                        temp->link = newnode;
                        temp = newnode;
                }
                temp -> link = head;
        }
}

void display()
{
        struct linkedlist *temp = head;
        if(temp == NULL)
        {
                printf("list is empty\n");
                return;
        }
        do{
                printf("%d->",temp->data);
                temp = temp->link;
        }while(temp != head);
        printf("head\n");
}

int main()
{
        list_creation();
        display();
        list_creation();
        display();
}
```

