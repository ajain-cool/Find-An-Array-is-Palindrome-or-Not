    #include <stdio.h>
    int main()
    {
    
    int num[5];
    int i,j,right,left,flag;
     printf("Enter 5 numbers");
 
    for(i=0;i<5;i++)
        {
            scanf("%d",&num[i]);
        }
    right = 4;
    left = 0;

    flag = 0;
    while(left <= right)
        {
          
              if(num[left] != num[right])
            {
                flag = 1;
                break;
                    
            }
            right--;
            left++;
        }
    if(flag == 1)
    {
        printf("The given array is not a palindrome");
    }
    else
    {
        printf("The given array is a palindrome");
    }
    return(0);
    }
