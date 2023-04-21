# Ques1>>
#include<stdio.h>
#include<string.h>
void input(char a[10][100]);
int length(char a[100]);
void output(char a[10][100]);
void cal(char a[10][100],int c);
int main()
{

char c[10][100];
int n;
input(c);
output(c);

cal(c,n);
}

void input(char a[10][100])
{
    int i;
    for(i=0;i<10;i++)
    {
        gets(a[i]);
    }
}

int length(char a[100])
{
    int count=0;

    for(int i=0;a[i]!='\0';i++)
    {
        count++;

    }

{

}   return(count);
}
void output(char a[10][100])
{
    int i,m;
    for(i=0;i<10;i++)
    {
        printf("%s\n",a[i]);
    }
}
void cal(char a[10][100],int c)
{
    int i,m,max;
    int co[100];
for(int k=0;k<10;k++)
{
    co[k]=length(a[k]);

}
max=co[0];
for(i=0;i<10;i++)
    if(co[i]>max)
    {
        max=co[i];
m=i;
    }
    printf("length=%d string=%s\n",max,a[m]);
}

