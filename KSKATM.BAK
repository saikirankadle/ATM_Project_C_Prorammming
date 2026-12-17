/* aim   :TO WRITE A PROGRAM OF KSK ATM
   DATE  :30-11-2013
   AUTHOR:SAIKIRAN KADLE
		       GIFT ASSIGNMENT*/
# include <stdio.h>
# include <conio.h>
int main()
{
int a,b,c,e,f,n,d; //declarations used to make ksk atm
clrscr(); //clearing screen

//welcome note

textcolor(10);
cprintf("\n \r W     W EEEEEE  L       CCCCCCC OOOOOOO Mm   mM EEEEEE");
cprintf("\n \r W     W E       L       C       O     O M M M M E");
cprintf("\n \r W  W  W Eeee    L       C       O     O M  M  M EEEE");
cprintf("\n \r W W W W E       L       C       O     O M     M E");
cprintf("\n \r Ww   wW EEEEEEE LLLLLLL ccccccc OOOOOOO M     M EEEEEEE");

textcolor(9);
cprintf("\n\n \r           TTTTTTT OOOOOOO     K   KK SSSSSSS K   KK");
cprintf("  \n \r              T    O     O     K KK   S       K KK");
cprintf("  \n \r              T    O     O     KK     SSSSSSS KK");
cprintf("  \n \r              T    O     O     K KK         S K KK");
cprintf("  \n \r              T    OOOOOOO     K   KK SSSSSSS K   KK");

textcolor(6);
cprintf("\n \n\r                         AAAAA  TTTTTTT Mm   mM");
cprintf("  \n \r                        A     A    T    M M M M");
cprintf("  \n \r                        AAAAAAA    T    M  M  M");
cprintf("  \n \r                        A     A    T    M     M");
cprintf("  \n \r                        A     A    T    M     M");

textcolor(4);
cprintf("\n\n\rPLEASE INSERT ATM\n\rand press any key");
getch();
cprintf("\n\r SAIKIRAN\n\rWELCOME TO 'KSK'ATM CENTER");
cprintf("\n \rPLEASE ENTER YOUR ATM PIN NUMBER:");

//checking pin and display choosing options

scanf("%d",&a);
if (a!=1234)
{printf("INVALID PIN\nPLEASE CHECK YOUR PIN & TRY AGAIN");
}
else
{
printf("\n1.WITHDRAWAL \n2.MINI STATEMENT \n3.BALANCE ENQUIRY \n4.PIN CHANGE \n5.BILL PAYMENTS\n");
scanf("%d",&n);

switch(n)
{case 1:
printf("\nPLEASE ENTER AMOUNT U WANT TO WITHDRA:\n");
scanf("%d",&b);
printf("\nDO YOU WANT RECEIPT?\n1.YES 2.NO\n");
getch();
printf("\nPLEASE COLLECT YOUR CASH\n      THANK YOU\nPLEASE VISIT AGAIN");
break;

case 2:
printf("\nPLEASE COLLECT YOUR MINI STATEMENT\n\r      THANK YOU\n\rPLEASE VISIT AGAIN");
break ;

case 3:
printf("\nYOUR CREDIT BALANCE IS: 1000252\nDO YOU WANT RECEIPT?\n1.YES 2.NO");
getch();
printf("\n       THANK YOU FOR USING 'KSK' ATM\nPLEASE VISIT AGAIN");
break ;

case 4:
printf("\nENTER YOUR OLD PIN:");
scanf("%d",&e);
printf("\nENTER YOUR NEW PIN:");
scanf("%d",&f);
printf("\nYOUR PIN HAS BEEN CHANGED\n       THANK YOU FOR USING 'KSK' ATM\nPLEASE VISIT AGAIN");
break ;

case 5:
printf("\nSELECT YOUR BILL:\n1.ELECTRICITY BILL\n2.TELEPHONE BILL");
getch();
printf("\nENTER YOUR BILL NUMBER:");
scanf("%d",&c);
printf("\nENTER YOUR BILL AMOUNT:");
scanf("%d",&d);
printf("\nYOUR TRANSACTION NUMBER:%d\nYOUR BILL AMOUNT:%d\nTRANSACTION HAS BEEN SUCCESSFULLY DONE\n\n       THANK YOU FOR USING 'KSK' ATM\nPLEASE VISIT AGAIN",c,d);
break ;

default:
cprintf("\nINVALID SELECTION PLEASE TRY AGAIN\n\r      THANK YOU\n\rPLEASE VIST AGAIN");
}
}
getch();
return 1;
}
