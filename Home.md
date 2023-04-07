Code:
```C
// Online C compiler to run C program online
#include <stdio.h>

int main() {
    // Write C code here
    int Items[25];
    int temp;
    int i;
    for(i = 0; i<25; i++){
        printf(">");
        scanf("%d",&Items[i]);
        if (Items[i] == -999){
            break;
        }
    }
    printf("%d\n\n",i+1);
    for(int i = 0; (i<25) && (Items[i]!=-999); i++){
        temp += (1-(Items[i]%2));
    }
    printf("%d\n\n",temp);
    for(int i = 0; (i<25) && (Items[i]!=-999); i++){
        if(1-(Items[i]%2)){
            printf("%d\n",Items[i]);
        }
    }
    return 0;
}```




Run:

```\>12
\>12
\>34
\>00
\>97
\>25
\>-999
7

4

12
12
34
0
```