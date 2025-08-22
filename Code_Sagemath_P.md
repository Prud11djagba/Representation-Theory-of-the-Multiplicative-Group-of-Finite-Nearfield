Let's consider the three-term recurrence relation over some field  defined as follows:
\begin{equation}
    \mathcal{F}_{k,0}(x)=1, \: \mathcal{F}_{k,1}(x)=x+1, \:  \mathcal{F}_{k,n+2}(x)=x^k\mathcal{F}_{k,n+1}(x)+ \mathcal{F}_{k,n}(x)
    \label{trr}
\end{equation}

where $ k \in \mathbb{N} $ are positive integers. In the literature, this case is referred to as $k$-th order generalized Fibonacci polynomials.

\textbf{Question :} For fixed parameters $k=1,2,3$ and employing computational tools like SageMath, we can explore the Galois group of $\mathcal{F}_{k,n}$ over $\mathbb{Q}$, denoted by $G_n=Gal(\mathcal{F}_{k,n}, \mathbb{Q})$, for varying values of $n$. Through these experiments, we aim to gather insights into the solvability of $G_n=Gal(\mathcal{F}_{k,n}, \mathbb{Q})$. While our observations may not conclusively prove solvability, they can provide valuable information about the structure and behavior of this Galois group.

### Code


```python
# Ensure that SageMath is properly imported
from sage.all import *

def fibonacci_poly(k, n, x):
    if n == 0:
        return 1
    elif n == 1:
        return x + 1
    else:
        return x**k * fibonacci_poly(k, n-1, x) + fibonacci_poly(k, n-2, x)

# Ask the user to input k (a non-negative integer)
while True:
    try:
        k = int(input("Enter the value of k (a non-negative integer): "))
        if k >= 0:
            break
        else:
            print("Please enter a non-negative integer.")
    except ValueError:
        print("Invalid input. Please enter an integer.")

# Construct and analyze the Polynomial for different values of n
for n in range(1, 12):  # Varying values of n from 1 to 11over
    x = QQ['x'].gen()
    F_k_n = fibonacci_poly(k, n, x)

    # Find the Roots
    roots = F_k_n.roots(QQbar, multiplicities=False)

    # Convert roots to numerical approximations with specified precision
    precision = 4  # Specify the precision as 4 decimal places
    roots_numeric = [root.n(digits=precision) for root in roots]

    # Determine the Galois Group
    G = F_k_n.galois_group()

    # Analyze the Galois Group
    order = G.order()
    transitive = G.is_transitive()

    # Determine the solvability of the Galois Group
    solvable = G.is_solvable()

    # Document and Analyze
    print(f"Polynomial F_{k}_{n}(x):", F_k_n)
    print("Roots:", roots_numeric)
    print("Galois Group:", G)
    print("Order:", order)
    print("Is Transitive:", transitive)
    print("Is Galois Group Solvable:", solvable)
    print("\n")

```

    Enter the value of k (a non-negative integer): 1
    Polynomial F_1_1(x): x + 1
    Roots: [-1.000]
    Galois Group: Transitive group number 1 of degree 1
    Order: 1
    Is Transitive: True
    Is Galois Group Solvable: True
    
    
    Polynomial F_1_2(x): x^2 + x + 1
    Roots: [-0.5000 - 0.8660*I, -0.5000 + 0.8660*I]
    Galois Group: Transitive group number 1 of degree 2
    Order: 2
    Is Transitive: True
    Is Galois Group Solvable: True
    
    
    Polynomial F_1_3(x): x^3 + x^2 + 2*x + 1
    Roots: [-0.5698, -0.2151 - 1.307*I, -0.2151 + 1.307*I]
    Galois Group: Transitive group number 2 of degree 3
    Order: 6
    Is Transitive: True
    Is Galois Group Solvable: True
    
    
    Polynomial F_1_4(x): x^4 + x^3 + 3*x^2 + 2*x + 1
    Roots: [-0.3951 - 0.5069*I, -0.3951 + 0.5069*I, -0.1049 - 1.552*I, -0.1049 + 1.552*I]
    Galois Group: Transitive group number 5 of degree 4
    Order: 24
    Is Transitive: True
    Is Galois Group Solvable: True
    
    
    Polynomial F_1_5(x): x^5 + x^4 + 4*x^3 + 3*x^2 + 3*x + 1
    Roots: [-0.4163, -0.2337 - 0.8856*I, -0.2337 + 0.8856*I, -0.05818 - 1.691*I, -0.05818 + 1.691*I]
    Galois Group: Transitive group number 5 of degree 5
    Order: 120
    Is Transitive: True
    Is Galois Group Solvable: False
    
    
    Polynomial F_1_6(x): x^6 + x^5 + 5*x^4 + 4*x^3 + 6*x^2 + 3*x + 1
    Roots: [-0.3216 - 0.3591*I, -0.3216 + 0.3591*I, -0.1429 - 1.160*I, -0.1429 + 1.160*I, -0.03547 - 1.775*I, -0.03547 + 1.775*I]
    Galois Group: Transitive group number 16 of degree 6
    Order: 720
    Is Transitive: True
    Is Galois Group Solvable: False
    
    
    Polynomial F_1_7(x): x^7 + x^6 + 6*x^5 + 5*x^4 + 10*x^3 + 6*x^2 + 4*x + 1
    Roots: [-0.3336, -0.2168 - 0.6647*I, -0.2168 + 0.6647*I, -0.09317 - 1.350*I, -0.09317 + 1.350*I, -0.02317 - 1.830*I, -0.02317 + 1.830*I]
    Galois Group: Transitive group number 7 of degree 7
    Order: 5040
    Is Transitive: True
    Is Galois Group Solvable: False
    
    
    Polynomial F_1_8(x): x^8 + x^7 + 7*x^6 + 6*x^5 + 15*x^4 + 10*x^3 + 10*x^2 + 4*x + 1
    Roots: [-0.2722 - 0.2787*I, -0.2722 + 0.2787*I, -0.1478 - 0.9135*I, -0.1478 + 0.9135*I, -0.06404 - 1.485*I, -0.06404 + 1.485*I, -0.01595 - 1.866*I, -0.01595 + 1.866*I]
    Galois Group: Transitive group number 50 of degree 8
    Order: 40320
    Is Transitive: True
    Is Galois Group Solvable: False
    
    
    Polynomial F_1_9(x): x^9 + x^8 + 8*x^7 + 7*x^6 + 21*x^5 + 15*x^4 + 20*x^3 + 10*x^2 + 5*x + 1
    Roots: [-0.2810, -0.1972 - 0.5313*I, -0.1972 + 0.5313*I, -0.1050 - 1.106*I, -0.1050 + 1.106*I, -0.04589 - 1.582*I, -0.04589 + 1.582*I, -0.01144 - 1.893*I, -0.01144 + 1.893*I]
    Galois Group: Transitive group number 34 of degree 9
    Order: 362880
    Is Transitive: True
    Is Galois Group Solvable: False
    
    
    Polynomial F_1_10(x): x^10 + x^9 + 9*x^8 + 8*x^7 + 28*x^6 + 21*x^5 + 35*x^4 + 20*x^3 + 15*x^2 + 5*x + 1
    Roots: [-0.2370 - 0.2280*I, -0.2370 + 0.2280*I, -0.1432 - 0.7509*I, -0.1432 + 0.7509*I, -0.07736 - 1.254*I, -0.07736 + 1.254*I, -0.03400 - 1.655*I, -0.03400 + 1.655*I, -0.008486 - 1.912*I, -0.008486 + 1.912*I]
    Galois Group: Transitive group number 45 of degree 10
    Order: 3628800
    Is Transitive: True
    Is Galois Group Solvable: False
    
    
    Polynomial F_1_11(x): x^11 + x^10 + 10*x^9 + 9*x^8 + 36*x^7 + 28*x^6 + 56*x^5 + 35*x^4 + 35*x^3 + 15*x^2 + 6*x + 1
    Roots: [-0.2441, -0.1797 - 0.4424*I, -0.1797 + 0.4424*I, -0.1072 - 0.9318*I, -0.1072 + 0.9318*I, -0.05869 - 1.370*I, -0.05869 + 1.370*I, -0.02589 - 1.711*I, -0.02589 + 1.711*I, -0.006464 - 1.926*I, -0.006464 + 1.926*I]
    Galois Group: Transitive group number 8 of degree 11
    Order: 39916800
    Is Transitive: True
    Is Galois Group Solvable: False
    
    


### You must change the value of $k$ for exploring others possibilities

## Matrix $A_k$ from $F_{k,n}$ over $Q$


```python
from sage.all import *

# Define the generalized Fibonacci polynomial function
def fibonacci_poly(k, n, x):
    if n == 0:
        return 1 * x^0  # Ensure it's a polynomial
    elif n == 1:
        return x + 1
    else:
        return x**k * fibonacci_poly(k, n-1, x) + fibonacci_poly(k, n-2, x)



# Function to construct the matrix A_k
def construct_A_k(k, max_n):
    x = QQ['x'].gen()
    A_k = []
    
    for n in range(max_n + 1):  # Include n from 0 to max_n
        F_k_n = fibonacci_poly(k, n, x)
        coeffs = F_k_n.coefficients(sparse=False)  # Get all coefficients, including zeros for missing degrees
        A_k.append(coeffs)
    
    # Find the maximum length of the coefficients list to pad shorter lists with zeros
    max_len = max(len(row) for row in A_k)
    
    # Pad each row with zeros to ensure all rows have the same length
    A_k = [row + [0] * (max_len - len(row)) for row in A_k]
    
    # Convert to a SageMath matrix
    A_k_matrix = matrix(QQ, A_k)
    
    return A_k_matrix

# Function to calculate sum of elements in each row, column, and diagonal
def calculate_sums(A_k_matrix):
    row_sums = [sum(row) for row in A_k_matrix.rows()]
    column_sums = [sum(A_k_matrix.column(col)) for col in range(A_k_matrix.ncols())]
    diagonals_sums = []
    
    # Initialize the diagonal sums starting from the bottom-left corner
    for d in range(1 - A_k_matrix.nrows(), A_k_matrix.ncols()):
        diag_sum = A_k_matrix[max(0, -d), max(0, d)]
        diagonals_sums.append(diag_sum)
    
    # Calculate the sum for the remaining elements of each diagonal
    for d in range(1 - A_k_matrix.nrows(), A_k_matrix.ncols()):
        diag_sum = sum(A_k_matrix[i, i + d] for i in range(max(0, -d), min(A_k_matrix.nrows(), A_k_matrix.ncols()
                                                                           - d)) if i != max(0, -d))
        diagonals_sums[d - 1 + A_k_matrix.nrows()] += diag_sum
    
    # Fill in any missing values with 0
    while len(diagonals_sums) < A_k_matrix.nrows() + A_k_matrix.ncols() - 1:
        diagonals_sums.append(0)
    
    return row_sums, column_sums, diagonals_sums

# Ask the user for input values for k and max_n
while True:
    try:
        k = int(input("Enter the value of k (a non-negative integer): "))
        max_n = int(input("Enter the maximum value of n: "))
        if k >= 0 and max_n >= 0:
            break
        else:
            print("Please enter non-negative integers.")
    except ValueError:
        print("Invalid input. Please enter integers.")

# Construct the matrix A_k
A_k_matrix = construct_A_k(k, max_n)

# Calculate the sums of rows, columns, and diagonals
row_sums, column_sums, diagonals_sums = calculate_sums(A_k_matrix)

# Display the results
print("Matrix A_k:")
print(A_k_matrix)
print("\nRow sums:")
print(row_sums)
print("\nColumn sums:")
print(column_sums)
print("\nDiagonal sums:")
print(diagonals_sums)
```

    Enter the value of k (a non-negative integer): 1
    Enter the maximum value of n: 10
    Matrix A_k:
    [ 1  0  0  0  0  0  0  0  0  0  0]
    [ 1  1  0  0  0  0  0  0  0  0  0]
    [ 1  1  1  0  0  0  0  0  0  0  0]
    [ 1  2  1  1  0  0  0  0  0  0  0]
    [ 1  2  3  1  1  0  0  0  0  0  0]
    [ 1  3  3  4  1  1  0  0  0  0  0]
    [ 1  3  6  4  5  1  1  0  0  0  0]
    [ 1  4  6 10  5  6  1  1  0  0  0]
    [ 1  4 10 10 15  6  7  1  1  0  0]
    [ 1  5 10 20 15 21  7  8  1  1  0]
    [ 1  5 15 20 35 21 28  8  9  1  1]
    
    Row sums:
    [1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144]
    
    Column sums:
    [11, 30, 55, 70, 77, 56, 44, 18, 11, 2, 1]
    
    Diagonal sums:
    [1, 6, 21, 35, 70, 56, 84, 36, 45, 10, 11, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]


### You can fix the values of $k$ and $n$ in your choice.

## Over the finite field $F_p$ where $p$ is prime

Now change the field to the finite field $F_p$ where $p$ is prime. 
Evaluate their Galois group $G_n=Gal(\mathcal{F}_{k,n}, F_p)$ for different $k$.

### Code


```python
# Import necessary modules
from sage.rings.finite_rings.finite_field_constructor import FiniteField
from sage.rings.polynomial.polynomial_ring_constructor import PolynomialRing

# Ask the user for the values of k and p
k = int(input("Enter the value of k (positive integer): "))
while k <= 0:
    k = int(input("Invalid input. Enter the value of k (positive integer): "))

p = int(input("Enter the value of p (prime number): "))
while p != 2 and not is_prime(p):
    p = int(input("Invalid input. Enter the value of p (prime number): "))

Fp = FiniteField(p)

# Define generalized Fibonacci polynomials
def fibonacci_polynomial(k, n):
    R.<x> = PolynomialRing(Fp)
    if n == 0:
        return R(1)
    elif n == 1:
        return R(x + 1)
    else:
        return x**k * fibonacci_polynomial(k, n-1) + fibonacci_polynomial(k, n-2)

def count_duplicates(lst):
    """Count duplicates in a list."""
    seen = set()
    duplicates = 0
    for item in lst:
        if item in seen:
            duplicates += 1
        else:
            seen.add(item)
    return duplicates

# Display generalized Fibonacci polynomials, their factorization, and their roots in Fp
for n in range(1, 15):  # Change the range as needed
    polynomial = fibonacci_polynomial(k, n)
    factorization = polynomial.factor()
    roots = polynomial.roots(multiplicities=False)
    
    # Check separability by counting duplicates in roots
    separable = count_duplicates(roots) == 0
    
    # Analyze the factorization to provide Galois group insights
    degree = polynomial.degree()
    if degree == len(roots) and separable:
        galois_group_info = "Cyclic (separable polynomial and all roots are in Fp)"
        # Compute the splitting field
        splitting_field = Fp.extension(polynomial)
    else:
        factor_degrees = [factor[0].degree() for factor in factorization]
        max_degree = max(factor_degrees)
        if max_degree == 1 and separable:
            galois_group_info = "Commutative (all factors are linear)"
        elif max_degree == degree and separable:
            galois_group_info = "Possibly simple (irreducible)"
        else:
            galois_group_info = "Complex (contains non-linear factors or non-separable polynomial)"

    print(f"For n = {n} :")
    print(f"Polynomial F_{k},{n}(x) =", polynomial)
    print(f"Its factorization over F_{p} is:", factorization)
    print(f"Its roots in F_{p} are:", roots)
    print(f"Galois group insight:", galois_group_info)
    if degree == len(roots) and separable:
        print(f"Splitting field:", splitting_field)
    print()

```

    Enter the value of k (positive integer): 1
    Enter the value of p (prime number): 2
    For n = 1 :
    Polynomial F_1,1(x) = x + 1
    Its factorization over F_2 is: x + 1
    Its roots in F_2 are: [1]
    Galois group insight: Cyclic (separable polynomial and all roots are in Fp)
    Splitting field: Finite Field of size 2
    
    For n = 2 :
    Polynomial F_1,2(x) = x^2 + x + 1
    Its factorization over F_2 is: x^2 + x + 1
    Its roots in F_2 are: []
    Galois group insight: Possibly simple (irreducible)
    
    For n = 3 :
    Polynomial F_1,3(x) = x^3 + x^2 + 1
    Its factorization over F_2 is: x^3 + x^2 + 1
    Its roots in F_2 are: []
    Galois group insight: Possibly simple (irreducible)
    
    For n = 4 :
    Polynomial F_1,4(x) = x^4 + x^3 + x^2 + 1
    Its factorization over F_2 is: (x + 1) * (x^3 + x + 1)
    Its roots in F_2 are: [1]
    Galois group insight: Complex (contains non-linear factors or non-separable polynomial)
    
    For n = 5 :
    Polynomial F_1,5(x) = x^5 + x^4 + x^2 + x + 1
    Its factorization over F_2 is: x^5 + x^4 + x^2 + x + 1
    Its roots in F_2 are: []
    Galois group insight: Possibly simple (irreducible)
    
    For n = 6 :
    Polynomial F_1,6(x) = x^6 + x^5 + x^4 + x + 1
    Its factorization over F_2 is: x^6 + x^5 + x^4 + x + 1
    Its roots in F_2 are: []
    Galois group insight: Possibly simple (irreducible)
    
    For n = 7 :
    Polynomial F_1,7(x) = x^7 + x^6 + x^4 + 1
    Its factorization over F_2 is: (x + 1) * (x^2 + x + 1) * (x^4 + x^3 + 1)
    Its roots in F_2 are: [1]
    Galois group insight: Complex (contains non-linear factors or non-separable polynomial)
    
    For n = 8 :
    Polynomial F_1,8(x) = x^8 + x^7 + x^6 + x^4 + 1
    Its factorization over F_2 is: (x^4 + x + 1) * (x^4 + x^3 + x^2 + x + 1)
    Its roots in F_2 are: []
    Galois group insight: Complex (contains non-linear factors or non-separable polynomial)
    
    For n = 9 :
    Polynomial F_1,9(x) = x^9 + x^8 + x^6 + x^5 + x^4 + x + 1
    Its factorization over F_2 is: x^9 + x^8 + x^6 + x^5 + x^4 + x + 1
    Its roots in F_2 are: []
    Galois group insight: Possibly simple (irreducible)
    
    For n = 10 :
    Polynomial F_1,10(x) = x^10 + x^9 + x^8 + x^5 + x^4 + x^2 + x + 1
    Its factorization over F_2 is: (x + 1) * (x^3 + x^2 + 1) * (x^6 + x^5 + 1)
    Its roots in F_2 are: [1]
    Galois group insight: Complex (contains non-linear factors or non-separable polynomial)
    
    For n = 11 :
    Polynomial F_1,11(x) = x^11 + x^10 + x^8 + x^4 + x^3 + x^2 + 1
    Its factorization over F_2 is: x^11 + x^10 + x^8 + x^4 + x^3 + x^2 + 1
    Its roots in F_2 are: []
    Galois group insight: Possibly simple (irreducible)
    
    For n = 12 :
    Polynomial F_1,12(x) = x^12 + x^11 + x^10 + x^8 + x^3 + x^2 + 1
    Its factorization over F_2 is: (x^2 + x + 1) * (x^10 + x^6 + x^5 + x^3 + x^2 + x + 1)
    Its roots in F_2 are: []
    Galois group insight: Complex (contains non-linear factors or non-separable polynomial)
    
    For n = 13 :
    Polynomial F_1,13(x) = x^13 + x^12 + x^10 + x^9 + x^8 + x^2 + x + 1
    Its factorization over F_2 is: (x + 1) * (x^3 + x + 1) * (x^9 + x^7 + x^5 + x + 1)
    Its roots in F_2 are: [1]
    Galois group insight: Complex (contains non-linear factors or non-separable polynomial)
    
    For n = 14 :
    Polynomial F_1,14(x) = x^14 + x^13 + x^12 + x^9 + x^8 + x + 1
    Its factorization over F_2 is: x^14 + x^13 + x^12 + x^9 + x^8 + x + 1
    Its roots in F_2 are: []
    Galois group insight: Possibly simple (irreducible)
    


We can adjust the values of $k$ and $p$.

## Over the function field $Q(t)$

Now change the field to the function field $Q(t)$
Evaluate their Galois group $G_n=Gal(\mathcal{F}_{k,n}, Q(t))$ for different $k$.


```python
from sage.all import *

# Define the recurrence relation for the k-th order generalized Fibonacci polynomials
def F_k_n(k, n, x):
    # Initial conditions
    if n == 0:
        return 1
    elif n == 1:
        return x + 1
    else:
        # Recursively compute the polynomials using the given relation
        F_prev_1 = F_k_n(k, n-1, x)
        F_prev_2 = F_k_n(k, n-2, x)
        return x^k * F_prev_1 + F_prev_2

# Fixed parameter k (you can change this value to explore different cases)
k = 1

# Define the polynomial ring in one variable x over the rational numbers
R.<x> = PolynomialRing(QQ)

# Generate and display the polynomials for varying n
n_max = 10  # You can change this value to explore more polynomials
polynomials = [F_k_n(k, n, x) for n in range(n_max+1)]

# Display the polynomials
for n, poly in enumerate(polynomials):
    print(f"F_{k},{n}(x) = {poly}")

# Function to compute and display the Galois group of a given polynomial
def compute_galois_group(poly):
    # Compute the Galois group
    G = poly.galois_group()
    # Return the Galois group structure
    return G.structure_description()

# Analyze the Galois group for each polynomial
galois_groups = {}
for n, poly in enumerate(polynomials):
    if n >= 2:  # Skip n = 0 and n = 1 as they are trivial
        galois_group_structure = compute_galois_group(R(poly))
        galois_groups[n] = galois_group_structure
        print(f"Galois group of F_{k},{n}(x): {galois_group_structure}")
```

    F_1,0(x) = 1
    F_1,1(x) = x + 1
    F_1,2(x) = x^2 + x + 1
    F_1,3(x) = x^3 + x^2 + 2*x + 1
    F_1,4(x) = x^4 + x^3 + 3*x^2 + 2*x + 1
    F_1,5(x) = x^5 + x^4 + 4*x^3 + 3*x^2 + 3*x + 1
    F_1,6(x) = x^6 + x^5 + 5*x^4 + 4*x^3 + 6*x^2 + 3*x + 1
    F_1,7(x) = x^7 + x^6 + 6*x^5 + 5*x^4 + 10*x^3 + 6*x^2 + 4*x + 1
    F_1,8(x) = x^8 + x^7 + 7*x^6 + 6*x^5 + 15*x^4 + 10*x^3 + 10*x^2 + 4*x + 1
    F_1,9(x) = x^9 + x^8 + 8*x^7 + 7*x^6 + 21*x^5 + 15*x^4 + 20*x^3 + 10*x^2 + 5*x + 1
    F_1,10(x) = x^10 + x^9 + 9*x^8 + 8*x^7 + 28*x^6 + 21*x^5 + 35*x^4 + 20*x^3 + 15*x^2 + 5*x + 1
    Galois group of F_1,2(x): C2
    Galois group of F_1,3(x): S3
    Galois group of F_1,4(x): S4
    Galois group of F_1,5(x): S5
    Galois group of F_1,6(x): S6
    Galois group of F_1,7(x): S7
    Galois group of F_1,8(x): S8
    Galois group of F_1,9(x): S9
    Galois group of F_1,10(x): S10


Here, $k$ is fixed to $1$

## Character table of $G_n$

We fixed $k=1$ and $G_n=Gal(\mathcal{F}_{k,n}, \mathbb{Q})$.


```python
from sage.all import *

def fibonacci_poly(k, n, x):
    if n == 0:
        return 1
    elif n == 1:
        return x + 1
    else:
        return x**k * fibonacci_poly(k, n-1, x) + fibonacci_poly(k, n-2, x)

# Input validation for non-negative integer
def get_non_negative_integer(prompt):
    while True:
        try:
            value = int(input(prompt))
            if value >= 0:
                return value
            else:
                print("Please enter a non-negative integer.")
        except ValueError:
            print("Invalid input. Please enter an integer.")

# Ask the user to input k and n
k = get_non_negative_integer("Enter the value of k (a non-negative integer): ")
n = get_non_negative_integer("Enter the value of n (a non-negative integer): ")

# Construct the polynomial
x = QQ['x'].gen()
F_k_n = fibonacci_poly(k, n, x)
```

    Enter the value of k (a non-negative integer): 1
    Enter the value of n (a non-negative integer): 5


You can build the character table in your choice, in this case $n=5$


```python
# Determine the Galois group and the character table
G = F_k_n.galois_group()
char_table = G.character_table()

# Print the results
print(f"Character table of the Galois group of the polynomial F_{k},{n}(x):")
print(char_table)
```

    Character table of the Galois group of the polynomial F_1,5(x):
    [ 1 -1  1  1 -1 -1  1]
    [ 4 -2  0  1  1  0 -1]
    [ 5 -1  1 -1 -1  1  0]
    [ 6  0 -2  0  0  0  1]
    [ 5  1  1 -1  1 -1  0]
    [ 4  2  0  1 -1  0 -1]
    [ 1  1  1  1  1  1  1]


## Counting the number of roots of $F_{k,n}$ over the Galois  field $GF(p^l)$

We have fixed $k=1$


```python
from sage.all import GF, PolynomialRing

# Define the finite field GF(2^3)
p = 2
l = 4
GF_field = GF(p^l, 'a')
a = GF_field.gen()

# Define the polynomial ring over GF(2^3)
x = PolynomialRing(GF_field, 'x').gen()

# Define the initial polynomials
F = [GF_field(1), x + 1]

# Calculate F_{1,n} for n from 2 to 9
for n in range(2, 21):
    F_n = x * F[-1] + F[-2]
    F.append(F_n)

# Print the polynomials
print(f"Polynomials F_{1,n}(x) in GF(2^{l}):")
for n in range(1, 21):
    print(f"F_{1,{n}}(x) = {F[n]}")

# Find the number of roots of each polynomial in GF(2^3)
print(f"\nNumber of roots in GF(2^{l}):")
for n in range(1, 21):
    poly = F[n]
    roots = poly.roots(ring=GF_field, multiplicities=False)
    print(f"Number of roots of F_{1,{n}}(x) in GF(2^{l}) : {len(roots)}")

```

    Polynomials F_(1, 20)(x) in GF(2^4):
    F_(1, {1})(x) = x + 1
    F_(1, {2})(x) = x^2 + x + 1
    F_(1, {3})(x) = x^3 + x^2 + 1
    F_(1, {4})(x) = x^4 + x^3 + x^2 + 1
    F_(1, {5})(x) = x^5 + x^4 + x^2 + x + 1
    F_(1, {6})(x) = x^6 + x^5 + x^4 + x + 1
    F_(1, {7})(x) = x^7 + x^6 + x^4 + 1
    F_(1, {8})(x) = x^8 + x^7 + x^6 + x^4 + 1
    F_(1, {9})(x) = x^9 + x^8 + x^6 + x^5 + x^4 + x + 1
    F_(1, {10})(x) = x^10 + x^9 + x^8 + x^5 + x^4 + x^2 + x + 1
    F_(1, {11})(x) = x^11 + x^10 + x^8 + x^4 + x^3 + x^2 + 1
    F_(1, {12})(x) = x^12 + x^11 + x^10 + x^8 + x^3 + x^2 + 1
    F_(1, {13})(x) = x^13 + x^12 + x^10 + x^9 + x^8 + x^2 + x + 1
    F_(1, {14})(x) = x^14 + x^13 + x^12 + x^9 + x^8 + x + 1
    F_(1, {15})(x) = x^15 + x^14 + x^12 + x^8 + 1
    F_(1, {16})(x) = x^16 + x^15 + x^14 + x^12 + x^8 + 1
    F_(1, {17})(x) = x^17 + x^16 + x^14 + x^13 + x^12 + x^9 + x^8 + x + 1
    F_(1, {18})(x) = x^18 + x^17 + x^16 + x^13 + x^12 + x^10 + x^9 + x^8 + x^2 + x + 1
    F_(1, {19})(x) = x^19 + x^18 + x^16 + x^12 + x^11 + x^10 + x^8 + x^3 + x^2 + 1
    F_(1, {20})(x) = x^20 + x^19 + x^18 + x^16 + x^11 + x^10 + x^8 + x^4 + x^3 + x^2 + 1
    
    Number of roots in GF(2^4):
    Number of roots of F_(1, {1})(x) in GF(2^4) : 1
    Number of roots of F_(1, {2})(x) in GF(2^4) : 2
    Number of roots of F_(1, {3})(x) in GF(2^4) : 0
    Number of roots of F_(1, {4})(x) in GF(2^4) : 1
    Number of roots of F_(1, {5})(x) in GF(2^4) : 0
    Number of roots of F_(1, {6})(x) in GF(2^4) : 0
    Number of roots of F_(1, {7})(x) in GF(2^4) : 7
    Number of roots of F_(1, {8})(x) in GF(2^4) : 8
    Number of roots of F_(1, {9})(x) in GF(2^4) : 0
    Number of roots of F_(1, {10})(x) in GF(2^4) : 1
    Number of roots of F_(1, {11})(x) in GF(2^4) : 0
    Number of roots of F_(1, {12})(x) in GF(2^4) : 2
    Number of roots of F_(1, {13})(x) in GF(2^4) : 1
    Number of roots of F_(1, {14})(x) in GF(2^4) : 0
    Number of roots of F_(1, {15})(x) in GF(2^4) : 0
    Number of roots of F_(1, {16})(x) in GF(2^4) : 1
    Number of roots of F_(1, {17})(x) in GF(2^4) : 2
    Number of roots of F_(1, {18})(x) in GF(2^4) : 0
    Number of roots of F_(1, {19})(x) in GF(2^4) : 1
    Number of roots of F_(1, {20})(x) in GF(2^4) : 0


You are free to change the value of $l$.


```python

```
