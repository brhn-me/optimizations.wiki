# Partial Derivatives

In calculus, **partial derivatives** are essential when dealing with functions of multiple variables. They measure how a function changes as each variable is varied individually, keeping the other variables constant.

## 1. Understanding Partial Derivatives

For a function \( f(x_1, x_2, \ldots, x_n) \) of multiple variables, a **partial derivative** represents the rate of change of \( f \) with respect to one of those variables, holding the others constant. Partial derivatives are crucial in optimization and for analyzing how variables influence each other in multivariable functions.

### Notation

For a function \( f(x, y) \), the partial derivatives with respect to \( x \) and \( y \) are written as:
\[
\frac{\partial f}{\partial x} \quad \text{and} \quad \frac{\partial f}{\partial y}
\]
The symbol \( \partial \) is used to indicate a partial derivative, differentiating it from the total derivative symbol \( d \).

### Mathematical Definition

If we have a function \( f(x, y) \), then:
\[
\frac{\partial f}{\partial x} = \lim_{h \to 0} \frac{f(x + h, y) - f(x, y)}{h}
\]
This represents the change in \( f \) as \( x \) changes by a small amount \( h \), with \( y \) held constant.

## 2. Examples of Partial Derivatives

Let’s explore some practical examples of calculating partial derivatives.

### Example 1: Basic Partial Derivatives

Consider the function:
\[
f(x, y) = x^2 + 3xy + y^2
\]

To find the partial derivatives:
1. **Partial Derivative with respect to \( x \)** (holding \( y \) constant):
   \[
   \frac{\partial f}{\partial x} = 2x + 3y
   \]
2. **Partial Derivative with respect to \( y \)** (holding \( x \) constant):
   \[
   \frac{\partial f}{\partial y} = 3x + 2y
   \]

These partial derivatives describe how \( f \) changes as \( x \) or \( y \) changes independently of each other.

### Example 2: Partial Derivatives in a Multivariable Function

Let’s calculate the partial derivatives for a more complex function:
\[
f(x, y, z) = x^2 y + yz + z^3
\]

1. **Partial Derivative with respect to \( x \)**:
   \[
   \frac{\partial f}{\partial x} = 2xy
   \]
2. **Partial Derivative with respect to \( y \)**:
   \[
   \frac{\partial f}{\partial y} = x^2 + z
   \]
3. **Partial Derivative with respect to \( z \)**:
   \[
   \frac{\partial f}{\partial z} = y + 3z^2
   \]

Each partial derivative provides information on how \( f \) changes with respect to each individual variable, assuming the others remain fixed.

## 3. Practical Applications of Partial Derivatives

Partial derivatives are widely used in various fields, including:
- **Optimization**: In finding minima or maxima of functions with multiple variables.
- **Physics and Engineering**: In understanding how quantities like velocity and temperature change in different directions.
- **Machine Learning**: In calculating gradients for optimization algorithms, especially in gradient descent.

## Resources for Learning More

- [Khan Academy: Introduction to Partial Derivatives](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives)
- [Paul’s Online Math Notes on Partial Derivatives](https://tutorial.math.lamar.edu/Classes/CalcIII/PartialDerivatives.aspx) (includes examples and detailed explanations)
- [YouTube - Partial Derivatives Explained by 3Blue1Brown](https://www.youtube.com/watch?v=ly4S0oi3Yz8) (visual approach)
