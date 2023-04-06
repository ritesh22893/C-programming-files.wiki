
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