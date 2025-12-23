#include <stdio.h>

int main() {
    int n, x;
    int arr[100];

    printf("Massivin olcusunu daxil edin: ");
    scanf("%d", &n);

    printf("Massivin elementlerini daxil edin (artan sira ile):\n");
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("Axtarilan ededi daxil edin: ");
    scanf("%d", &x);

    int left = 0;
    int right = n - 1;
    int mid;
    int found = 0;

    while (left <= right) {
        mid = (left + right) / 2;

        if (arr[mid] == x) {
            printf("Element tapildi, index = %d\n", mid);
            found = 1;
            break;
        }
        else if (arr[mid] < x) {
            left = mid + 1;
        }
        else {
            right = mid - 1;
        }
    }

    if (found == 0) {
        printf("Element tapilmadi\n");
    }

    return 0;
}
