//Welcome to the parking-in-c++- wiki!
#include<iostream>

using namespace std;
# ## ### **_`* 1. > `_**
int main()
{
    int c = 0;
    int r = 0;
    int b = 0;
    int u_input;
    int amount = 0 , count = 0;

    while(true)
    {


    cout<<"********************************"<<endl;
    cout<<"welcom to parking system"<<endl;
    cout<<"press 1 for riksshaw"<<endl;
    cout<<"press 2 for car"<<endl;
    cout<<"press 3 for bus"<<endl;
    cout<<"press 4 to show the record "<<endl;
    cout<<"press 5 to delete the record"<<endl;
    cout<<"********************************"<<endl;
    cin>>u_input;

    if(u_input == 1)
    {
        if (count <= 50)
        {
            r = r+1;
        amount = amount + 100;
        count = count +1;
        }
        else
            cout<<"no more cars, parking full"<<endl;
    }
    else if(u_input == 2)
    {
         if (count <= 50)
        {
            c++;
        amount = amount + 200;
        count = count +1;
    }
     else
            cout<<"no more cars, parking full"<<endl;
    }
    else if(u_input == 3)
    {
        if (count <= 50)
        {
            b++;
        amount = amount + 300;
        count = count +1;
        }
         else
            cout<<"no more bus, parking full"<<endl;
    }
    else if(u_input == 4)
    {
        cout<<"The total amount ="<<amount<<endl;
        cout<<"The total number of vehicles parked = "<<count<<endl;
        cout<<"The total number of rickshaw parked = "<<r<<endl;
        cout<<"The total number of car parked = "<<c<<endl;
        cout<<"The total number of bus parked = "<<b<<endl;


    }
    else if(u_input == 5)
    {
        amount = 0;
        count = 0;
        r = 0;
        c = 0;
        b = 0;
        cout<<"********************************"<<endl;
        cout<<"RECORD DELETED"<<endl;
        cout<<"********************************"<<endl;
    }
    else {
        cout<<"inviled number"<<endl;
    }
    }
    return 0;
}
