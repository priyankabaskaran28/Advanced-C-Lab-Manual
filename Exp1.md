EXP NO:1 C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.

Aim:
To write a C program for array of structure to check eligibility for the vaccine person age above 6 years of age.

Algorithm:
1.	Declare structure eligible with age (integer) and n (character array)
2.	Declare variable e of type eligible
3.	Input age and name using scanf, store in e
4.	If e.age <= 6
-	Print "Vaccine Eligibility: No"
Else
-	Print "Vaccine Eligibility: Yes"
5.	Print details (e.age, e.n)
6.	Return 0
 
Program:
```
#include<stdio.h>
struct person{
    int x;
    char y[20];
};
int main()
{
   struct person p;
   printf("Enter age: ");
   scanf("%d",&p.x);
   printf("Enter Name: ");
   scanf("%s",p.y);
   printf("Age:%d\n",p.x);
   printf("Name:%s\n",p.y);
   
   if(p.x>6)
   {
       printf("eligibility:yes");
   }
   else
   {
       printf("eligibility:no");
   }
}
```

Output:

<img width="661" height="470" alt="image" src="https://github.com/user-attachments/assets/4c3930cf-630e-455f-ab40-4b736eba6733" />

Result:
Thus, the program is verified successfully. 



EXP NO:2 C PROGRAM FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION
Aim:
To write a C program for passing structure as function and returning a structure from a function

Algorithm:
1.	Define structure numbers with members a and b.
2.	Declare variable n of type numbers.
3.	Prompt the user to enter values for a and b.
4.	Input values for a and b into n using scanf.
5.	Call the add function with n as an argument.
6.	Print the result returned by the add function.
7.	Return 0
 
Program:
```
#include <stdio.h>

struct Result {
    int sum;
};


struct Result calculate(int a, int b) {
    struct Result res;
    res.sum = a + b;
    return res;
}

int main() {
    int num1, num2;
    struct Result result;
    scanf("%d %d", &num1, &num2);

    
    result = calculate(num1, num2);

    
    printf("%d\n", result.sum);

    return 0;
}
```

Output:

<img width="502" height="373" alt="image" src="https://github.com/user-attachments/assets/c334b8cf-d982-46c0-96a0-d82916cf8ccd" />

Result:
Thus, the program is verified successfully


 


Result:
Thus, the program is verified successfully
