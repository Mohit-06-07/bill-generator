
#include <stdio.h>

int main() {
    int id,phone,amt,taxes,tot,date,duedate,rto=500;
    float c;
   char name[50];
   printf("Welcome to My Wings Motors\n"); 
    printf("Enter the name of the Buyer:\n "); 
    scanf("%s", &name); 
    
   
   // invoice input 
   
   printf("Please enter your ID-\n "); 
   scanf("%d", &id); 
    printf("\n Please enter your telephone no-\n "); 
     scanf("%d", &phone); 
   printf("\n Please enter your bill amount-\n "); 
    scanf("%d", &amt); 
  printf("\nTax is 10 %\n"); 
  c=amt*0.1;
  
   printf("Total payable tax is-%.2f",c); 
   printf("\nRTO5 Charges will be Rs.500.-\n "); 
 
  tot=amt+c+rto;
  printf("\n Enter Today's Date-\n %d",date);
  scanf("%d", &date); 
  duedate=date+7; 
    printf("\n Please Conclude the payment Amount within 7 Days\n "); 
    
    printf("\n -------------------------------\n "); 
    
    //display
    printf("\n My Wings Motors Tax Invoice \n"); 
   printf("\n Buyer Name-%s",name);
   printf("\n ID-%d",id);
   printf("\n Telephone no-%d",phone);
   printf("\n Billing Amount-%d",amt);
   printf("\n Total Pay- %d",tot);
   printf("\n Due date for the Invoice is- %d",duedate);
   printf("\n Thank You!!!Please Visit Again.-\n "); 
   printf("\n -------------------------------\n ");
    return 0;
}

