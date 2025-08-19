#include <iostream.h>
#include <string.h>
using namespace std;
class Employee 
{
public:
    string Emp_name, Emp_id, Address, Mail_id, Mobile_no;

    void getDetails()
   {
        cout << "Enter Employee Name:";
        cin>>Emp_name;
        cout << "Enter Employee ID:";
        cin>>Emp_id;
        cout << "Enter Address:";
        cin>>Address;
        cout << "Enter Mail ID:";
        cin>>Mail_id;
        cout << "Enter Mobile Number:";
        cin>>Mobile_no;
    }

    void displayDetails() 
    {
        cout << "\nEmployee Details:\n";
        cout << "Name: " << Emp_name << "\nID: " << Emp_id << "\nAddress: " << Address << "\nMail ID: " << Mail_id
             << "\nMobile No: " << Mobile_no << endl;
    }
};
class Salary : public Employee {
public:
    float BP;
    void getSalary() 
    {
        cout << "Enter Basic Pay: ";
        cin >> BP;
    }

    void PaySlip()
    {
        float DA = 0.97f * BP;
        float HRA = 0.10f * BP;
        float PF = 0.12f * BP;
        float ClubFund = 0.001f * BP;

        float Gross = BP + DA + HRA;
        float Net = Gross - (PF + ClubFund);

        displayDetails();
        cout << "\n--- Pay Slip ---\n";
        cout << "Basic Pay: " << BP << "\nDA (97%): " << DA
             << "\nHRA (10%): " << HRA << "\nPF (12%): " << PF
             << "\nStaff Club Fund (0.1%): " << ClubFund
             << "\nGross Salary: " << Gross << "\nNet Salary: " << Net << endl;
    }
};
class AssistantProfessor : public Salary
{
public:
    void role()
    {
        cout << "\nRole: Assistant Professor\n";
    }
};

class AssociateProfessor : public Salary 
{
public:
    void role() 
    {
        cout << "\nRole: Associate Professor\n";
    }
};

class Professor : public Salary
{
public:
    void role() 
    {
        cout << "\nRole: Professor\n";
    }
};
int main() 
{
    int choice;
    cout << "Select Role:\n1. Assistant Professor\n2. Associate Professor\n3. Professor\n";
    cout << "Enter choice: ";
    cin >> choice;
    if (choice == 1)
    {
        AssistantProfessor a1;
        a1.role();
        a1.getDetails();
        a1.getSalary();
        a1.PaySlip();
    }
    else if (choice == 2) 
    {
        AssociateProfessor a2;
        a2.role();
        a2.getDetails();
        a2.getSalary();
        a2.PaySlip();
    }
    else if (choice == 3)
    {
        Professor p;
        p.role();
        p.getDetails();
        p.getSalary();
        p.PaySlip();
    }
    else 
    {
        cout << "Invalid choice!" << endl;
    }

    return 0;
}