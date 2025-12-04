
#include <stdio.h>

struct Student {
    char name[50];
    int roll;
    float marks;
};
int main() {
    int n, i, j;
    struct Student s[100], temp;
    printf("Enter number of students: ");
    scanf("%d", &n);

  for(i = 0; i < n; i++) {
        printf("\nEnter details of student %d:\n", i + 1);
        printf("Name: ");
      scanf("%s", s[i].name);
    printf("Roll Number: ");
        scanf("%d", &s[i].roll);
    printf("Marks: ");
        scanf("%f", &s[i].marks);
    }

  for(i = 0; i < n - 1; i++) {
        for(j = i + 1; j < n; j++) {
            if(s[i].marks < s[j].marks) {
                temp = s[i];
                s[i] = s[j];
                s[j] = temp;
            }
            }
    }
     printf("\n##### Student Marks (Highest to Lowest) #####\n");
   
   for(i = 0; i < n; i++)  
    printf("\nStudent %d:”, i + 1);
        
 printf("Name : %s\n", s[i].name);
        printf("Roll : %d\n", s[i].roll);
            }

   return 0;
}
