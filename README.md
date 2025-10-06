Activity 2  Bill Generator
Research
To make a bill generator which calculates the amount payable is objective behind the activity. Bill includes Information of Company or institution, client information, invoice number, date, description of items or services, costs, and payment terms.billing, improves organization and record-keeping. Creating  bills helps businesses meet tax requirements and the detailed records can be used for audits and to demonstrate financial health of a company or organisation.In some contexts, bill generation helps track time and budget spent on specific clients or projects. Generation of a bill ensures compliance with GST laws and legality of the goods.Bill generation is the important  factor between interactions of business and individuals.Hence designing a system which generates speedy and accurate bills would be extremely useful for both business and customers. 

Analysis 
To create a bill generation system the user would get to know name,id telephone number,type,units bill amount with taxes and due date.It involves taking input for items or services, calculating the total amount, and then displaying the bill. 
Billing for a bike in India involves receiving a tax invoice from the dealer for a new purchase and a bill of sale for used bikes to transfer ownership. The invoice is crucial for registration, while the bill of sale serves as a legal document for ownership transfer, both aligning with the Motor Vehicles Act.  When buying a new bike, user will receive a tax invoice from the dealer. This is a mandatory legal document that serves as proof of your purchase and includes the GST amount.
The system will generate a bill for My Wings Motors.
Invoices will be generated when the customer will buy a bike or scooter and is about to make a payment. The system will generate an e-Bill.


For programing in c we can use print f,scan f,arithmetic operators and display the invoice.








Ideate
The bill generator will ask the user for name,telephone number,bike specifications and payable amount.the program will then add the RTOand accessories charges.make the total of all items.Then it  display the contents of bill to the user.If you are buying a bike on a loan, user  will be entering the emi option.
Steps involved are as follows 
Step 1-start
Step 2-user would enter the data required 
Step 3-syste will calculate the total amount 
Step 4- it will display the bill
Step 5-end of the program 



// Bill generator 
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

Testing
Welcome to My Wings Motors
Enter the name of the Buyer:
 Ramesh
Please enter your ID-
 456

 Please enter your telephone no-
 1234567891

 Please enter your bill amount-
 75000

Tax is 10 %
Total payable tax is-7500.00
RTO5 Charges will be Rs.500.-
 
 Enter Today's Date-
 05

 Please Conclude the payment Amount within 7 Days
 
 -------------------------------
 
 My Wings Motors Tax Invoice 

 Buyer Name-Ramesh
 ID-456
 Telephone no-1234567891
 Billing Amount-75000
 Total Pay- 83000
 Due date for the Invoice is- 12
 Thank You!!!Please Visit Again.-
 
 -------------------------------
 
Implementation
