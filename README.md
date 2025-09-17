# program-44
#include <stdio.h>

int main() {
    int n;
    float sum = 0.0;
    int numerator = 1, denominator = 2;
    printf(: Enter the number of terms ");
    scanf("%d", &n);
    for (int i = 1; i <= n; i++) {
        sum += (float)numerator / denominator;
        numerator += 2;   
        denominator += 2; 
    }
    printf("Approximate sum: %.1f", sum);
    return 0;
}
