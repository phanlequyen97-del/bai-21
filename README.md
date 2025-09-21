#include <stdio.h>
#include <math.h>
//Bài 21: Tính tổng tất cả các “ước số” của số nguyên dương n
//N = 6, 1 + 2  + 3 + 6 = 12
int main()
{
int n;
printf("Nhap n");
scanf("%d", &n);
int i;
int tong;
for(int i = 1; i <= n; i ++)
n % i = 0;
tong += i;
printf(' Tong cac uoc so %d là:", n);
return 0;
}
