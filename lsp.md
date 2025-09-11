### 1.deadlcok
```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>
#include <unistd.h>

#define SIZE 5
#define N_ITEMS 10

int buffer[SIZE];
int in = 0, out = 0, count = 0;

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t not_full = PTHREAD_COND_INITIALIZER;
pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;

void* producer(void* arg) {
    int item = 0;
    while (item < N_ITEMS) {
        pthread_mutex_lock(&mutex);

        while (count == SIZE)
            pthread_cond_wait(&not_full, &mutex);

        buffer[in] = item;
        printf("Produced: %d\n", item);
        in = (in + 1) % SIZE;
        count++;
        item++;

        pthread_cond_signal(&not_empty);
        pthread_mutex_unlock(&mutex);

        sleep(1);
    }
    return NULL;
}

void* consumer(void* arg) {
    int item, consumed = 0;
    while (consumed < N_ITEMS) {
        pthread_mutex_lock(&mutex);

        while (count == 0)
            pthread_cond_wait(&not_empty, &mutex);

        item = buffer[out];
        printf("Consumed: %d\n", item);
        out = (out + 1) % SIZE;
        count--;
        consumed++;

        pthread_cond_signal(&not_full);
        pthread_mutex_unlock(&mutex);

        sleep(1);
    }
    return NULL;
}

int main() {
    pthread_t prod, cons;

    pthread_create(&prod, NULL, producer, NULL);
    pthread_create(&cons, NULL, consumer, NULL);

    pthread_join(prod, NULL);
    pthread_join(cons, NULL);

    return 0;
}
```
### 2.sort two files into 3rd file
```c
#include<stdio.h>
#include<unistd.h>
#include<stdlib.h>
#include<fcntl.h>
#include<string.h>

void main()
{
 int fd1,fd2,fd3,count=0;
 int ret1,ret2;
 char buff,buff1;
 fd1=open("file1.txt",O_CREAT|O_APPEND|O_RDONLY,0666);
 if(fd1<0)
 {
  printf("Couldn't open the file\n");
  return;
 }

 fd2=open("file2.txt",O_CREAT|O_APPEND|O_RDONLY,0666);
 if(fd2<0)
 {
  printf("Couldn't open the file\n");
  return;
 }

 fd3=open("file3.txt",O_TRUNC|O_CREAT|O_RDWR,0666);
 if(fd3<0)
 {
  printf("Couldn't open the file\n");
  return;
 }

 while(ret1=(read(fd1,&buff,1)) && buff!='\n')
 {
   write(fd3,&buff,ret1);
   printf("%c",buff);
   if(buff==' ' || buff=='\n')
   {
     while(ret2=(read(fd2,&buff1,1)))
     {
      write(fd3,&buff1,ret2);
      printf("%c",buff1);
       if(buff1==' ')
       {
         break;
       }

     }
   }
 }
close(fd1);
close(fd2);
close(fd3);
}
```
### Synchronisation of 3 arrays using Conditional variables
```c
#include <stdio.h>
#include <pthread.h>
#include <stdlib.h>

int arr[10];
int arr1[10];
int arr2[10];

pthread_mutex_t mtx;
pthread_cond_t cond;
int id = 0;

void *th1(void *args)
{
    pthread_mutex_lock(&mtx);
    for (int i = 0; i < 10; i++)
    {
            scanf("%d",&arr[i]);
    }
    id = 1;
    pthread_cond_signal(&cond);
    pthread_mutex_unlock(&mtx);
    return NULL;
}

void *th2(void *args)
{
    pthread_mutex_lock(&mtx);
    while (id != 1)
        pthread_cond_wait(&cond, &mtx);

    for (int i = 0; i < 10; i++)
    {
        arr1[i] = arr[i];
    }
    printf("the array elements: ");
    for (int i = 0; i < 10; i++)
    {
        printf("%d ", arr1[i]);
    }
    printf("\n");

    id = 2;
    pthread_cond_signal(&cond);
    pthread_mutex_unlock(&mtx);
    return NULL;
}

void *th3(void *args)
{
    pthread_mutex_lock(&mtx);
    while (id != 2)
        pthread_cond_wait(&cond, &mtx);

    printf("the reverse elements: ");
    for (int i = 9; i >= 0; i--)
    {
        arr2[i] = arr1[i];
        printf("%d ", arr2[i]);
    }
    printf("\n");

    pthread_mutex_unlock(&mtx);
    return NULL;
}

int main()
{
    pthread_t t1, t2, t3;

    //pthread_mutex_init(&mtx, NULL);
    //pthread_cond_init(&cond, NULL);

    pthread_create(&t1, NULL, th1, NULL);
    pthread_create(&t2, NULL, th2, NULL);
    pthread_create(&t3, NULL, th3, NULL);

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    pthread_join(t3, NULL);

    return 0;
}
```
