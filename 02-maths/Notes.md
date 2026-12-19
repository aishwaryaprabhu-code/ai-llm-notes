# Chapter 2 – Mathematics for AI

- A vector is an ordered collection of numbers used to represent data and features.
- NumPy creates vectors using `np.array()`.
- Dot product multiplies corresponding elements and adds the results.
- NumPy syntax: `np.dot(a, b)` or `a @ b`.
- A neuron receives inputs and multiplies them by weights.
- A neuron calculates the dot product, adds bias and applies an activation function.
- A matrix is a collection of numbers arranged in rows and columns.
- Matrix shape represents `(rows, columns)`, accessed using `A.shape`.
- Matrix multiplication combines inputs and weights to calculate outputs.
- A neural network layer uses a weight matrix to calculate outputs of multiple neurons together.
- Formula: `output = W @ x + b`.
- A derivative represents the slope of a function at a particular point.
- Slope tells us how quickly a value changes.
- Derivatives help AI understand how weights affect prediction errors.
- Gradient descent uses derivatives to adjust weights and reduce loss during training.
- Probability measures how likely an event is, ranging from 0 to 1.
- A probability of 0.8 means the model assigns an 80% probability to an outcome.
- Standard deviation measures how spread out values are from the mean.
- Small standard deviation means values are close to the mean; large means they are spread out.
- Standard deviation helps understand data variation and is useful in data standardisation.
formula = (x - x.mean()) / x.std()

Inputs       Weight Matrix       Outputs

 x1  ───┐     [ w11  w12 ]  ───>   y1
 x2  ───┼──>  [ w21  w22 ]  ───>   y2
 x3  ───┘

          W @ x + b
