  
#include <stdio.h>
#include<math.h>
void  function(int *a,int *b){
    printf("enter frist number");
    scanf("%d",a);
    printf("enter second number");
    scanf("%d",b);
}
int main() {
    int a,b,choise,s,c;
    double power;
printf(" ****advance calculater in c*****");
while(1){
printf("\n1.addition");
printf("\n2.subtraction");
printf("\n3.multipication");
printf("\n4.division");
printf("\n5.power");
printf("\n6.square root");
printf("\n7.cube root");
printf("\n8.exit ");
printf("\nenter your choise ::");
scanf("%d",&choise);
switch(choise){
    case 1:
     function(&a,&b);
      printf("Result = %d + %d = %d\n", a, b, a + b);
    break;
    case 2:
         function(&a,&b);
      printf("Result = %d - %d = %d\n", a, b, a-b);
    break;
    case 3:
         function(&a,&b);
      printf("Result = %d * %d = %d\n", a, b, a * b);
    break;
    case 4:
         function(&a,&b);
         if(b!=0){
      printf("Result = %d / %d = %.2f\n", a, b, (float)a / b);
         } else
         {
             printf("divisio by zero is not allowed\n");
         }
    break;
    case 5:
    function(&a,&b);
    printf("power=%.2f",a,b,pow(a,b));
    break;
    case 6:
        printf("enter square root number:");
    scanf("%d",&s);
    printf("square root=%.2f",s,sqrt(s));
    break;
    case 7:
      printf("enter cude root number:");
    scanf("%d",&c);
    printf("square root=%.2f",s,cbrt(c));
    break;
    case 8:
    printf("exiting calculater ");
    return 0;
    default:
    printf("invalid choice try again");
}
}
    return 0;
}
