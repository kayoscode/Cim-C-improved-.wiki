Code for fizzbuzz as well as a demo class. As you can see, you don't need to declare the arithmetic class or the fizzBuzz function beforehand.

```

int main(int argv, const char** argv) {
	fizzBuzz(100);
}

void fizzBuzz(int c) {
	for(int i = 0; i <= c; i++) {
		if(i % 15 == 0) print("fizzbuzz\n");
		else if(i % 5 == 0) print("buzz\n");
		else if(i % 3 == 0) print("fizz\n");
	}
}

class arithmetic {
	public static int add(int a, int b) return a + b;
	public static int sub(int a, int b) return a - b;
	public static int mul(int a, int b) return a * b;
	public static int div(int a, int b, int* remainder) {
		*remainder = a % b;
		return a / b;
	}
	
	struct structThatCanOnlyBeAccessedByClassMaybeThatWillChange {
	}
}
```