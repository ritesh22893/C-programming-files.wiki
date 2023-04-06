
#include<stdio.h>
int main()
{
	int n,m,i;
	printf("enter a number ");
	scanf("%d",&n);
	printf("the multiplication table of %d is\n",n);
    for(i=1;i<=10;i++)
	{
    char b  ='*';
	int c = 1*i;
 	char d='=';
 	printf("%d %c %d %c ",n,b,c,d);
	m= n*i;
	printf("%d\n",m);	
	}
	return 0;
}

"""""""""""""""""""""""""""""""""""""""OR""""""""""""""""""""""""""""""""""""""


#include<stdio.h>
int main()
{
int a,i;
printf("Enter a number");
scanf("%d",&a);
printf("The multiplication table of %d is\n",a);
for(i=1;i<=10;i++){
printf("%d * %d = %d ",a,i,a*i);
printf("\n");
}
return 0;
}