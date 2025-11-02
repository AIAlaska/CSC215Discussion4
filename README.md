# CSC215Discussion4

printf() prints formatted output to the console using placeholders for variables in C #include int main() { printf("Speed: %d mph\n", 74); return 0; } 

scanf() reads formatted input from the user and stores to corresponding variables #include int main() { int miles; printf("Enter miles: "); scanf("%d", &miles); printf("Miles entered: %d\n", miles); return 0; } 

sizeof is an operator to get the memory size of a variable or type #include int main() { int x; printf("Size of int: %lu bytes\n", sizeof(x)); return 0; } 

struct defines a simple data grouping, group related variables into one place #include #include struct Car { char name[20]; int horsepower; }; int main() { struct Car truck; strcpy(truck.name, "Highboy"); truck.horsepower = 335; printf("%s has %d HP\n", truck.name, truck.horsepower); return 0; }

return exits a function optionally passing back a value #include int add(int a, int b) { return a + b; } int main() { printf("Sum: %d\n", add(4, 9)); return 0; }
