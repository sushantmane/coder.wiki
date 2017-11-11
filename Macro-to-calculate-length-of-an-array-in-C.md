`#define ARRAY_LENGTH(ARRAY, TYPE) sizeof(ARRAY) / sizeof(TYPE)`

Example:
```
int A[] = {11, 22, 33, 44};
length_of_array_A = ARRAY_LENGTH(A, int);

char B[] = {'N', 'S'};
length_of_array_B = ARRAY_LENGTH(B, char);

```