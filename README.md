//# Piggy-Bank-Calculator
//A Little bit of code shows how can Calculate Total Pennies and Dollars 
#include <iostream>
#include <Cmath>
using namespace std;

void MAX_Num()
{
    
    int Pennies = 0,Nickels = 0,Dimes = 0,Quarters = 0,Dollars = 0;
    
    //Ask the user to enter pennies , Nickels, Dimes , Quarters , Dollars.
    cout << "Enter Pennies : " << endl;
    cin >> Pennies;
    cout << "Enter Nickels : " << endl;
    cin >> Nickels;
    cout << "Enter Dimes : " << endl;
    cin >> Dimes;
    cout << "Enter Quarters : " << endl;
    cin >> Quarters;
    cout << "Enter Dollars : " << endl;
    cin >> Dollars;

    // calculate the total Pennies = P = 1 , N = 5 , D = 10 , Q = 25 , $ = 100
    int Total_Pennies = (Pennies * 1) + (Nickels * 5) + (Dimes * 10) + (Quarters * 25) + (Dollars * 100);
    

    // switch Pennies to Dollars.
    int Total_Dollars = Total_Pennies / 100;
   
    
    //Print TotalPennies and TotalDollars
    cout << Total_Pennies << endl;
    cout << Total_Dollars << endl;

    

   
    
  

    
    

    
}



int main()
{
    
    MAX_Num();
    

    return 0;
}



