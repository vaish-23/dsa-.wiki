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


QUES>>2



#include<stdio.h>
void input(char str[10][100]);
void output(char str[10][100],char check[10]);
int main()
{
    char a[10][100];
    input(a);
    char check[10];
    printf("Enter the word to search=\t");
    gets(check);
    output(a,check);
    return 0;
}

void input(char str[10][100])
{
int i;
for(i=0;i<4;i++)
{
gets(str[i]);
}

}
void output(char str[10][100],char check[10])
{
    char checkkey=0;
    int i,j;
    for(i=0;i<4;i++)
    {
        j=0;
        while(str[i][j]!='\0')
        {
            if(str[i][j]==check[checkkey])
            {


             j++;
                checkkey++;


            }
            if(check[checkkey]=='\0')
            {
                printf("%s\n",str[i]);
                checkkey=0;
                break;
            }
            if(str[i][j]!=check[checkkey])
            {
                j++;
                checkkey=0;
            }
        }
    }
}


/*Ah dear could you and i with fate conspure
to grasp this orry scheme of things entire
would not we shatter it to bits --and then
re mould it nearer to the hearts desire*/



QUES>>3



#include<stdio.h>

void input(int a[100][100],int m,int n);
void output(int a[100][100],int m,int n);
void mul(int a[100][100],int b[100][100],int m,int n,int l,int o);

int main()
{
    int a1[100][100],b1[100][100];
int a[100][100],b[100][100],m ,n,l,o;

printf("Enter number of row and column size for mat 1\n");
scanf("%d\n%d",&m,&n);

printf("Enter number of row and column size for mat 2\n");
scanf("%d\n%d",&l,&o);

//a[m][n]=&a1[m][n];
//b[l][o]=&b1[l][o];
printf("mat1\n");
input(a,m,n);
printf("mat2\n");
input(b,l,o);
printf("mat1\n");
output(a,m,n);
    printf("\t\t\n");
    printf("mat2\n");
     output(b,l,o);
    printf("\t\t\n");
mul(a,b,m,n,l,o);
}

void input(int a[100][100],int m,int n)
{
    int i,j;
    for(i=0;i<m;i++)
    {
        for(j=0;j<n;j++)
        {
            scanf("%d",&a[i][j]);
        }
    }
}

void output(int a[100][100],int m,int n)
{
    int i,j;
    for(i=0;i<m;i++)
    {
        for(j=0;j<n;j++)
        {

            printf("%d\t",a[i][j]);
    }
    printf("\n");
}
}

void mul(int a[100][100],int b[100][100],int m,int n,int l,int o)
{
    int i,j,k,sum,res[100][100];

    for(i=0;i<m;i++)
    {
        for(j=0;j<o;j++)
        {
            sum=0;
            for(k=0;k<l;k++)
            {
                sum=sum+(*(*(a+i)+k))*(*(*(b+k)+j));
            }

            *(*(res+i)+j) = sum;
        }
    }
   output(res,m,n);
}



