# Numpy

## Global Methods

##### [`np.array(array_like): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.array.html#numpy.array)

##### [`np.arange([start, ], stop, [step, ]): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.arange.html#numpy.arange) - Evenly spaced values by `step` from `start` to `stop`

##### [`np.zeros(shape): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.zeros.html#numpy.zeros)
- Methods with the same format: `ones`, `empty`.

##### [`linspace(start, stop, num=50): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.linspace.html#numpy.linspace) - Returns evenly spaced numbers from `start` to `stop`

##### [`eye(N): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.eye.html#numpy.eye) - Creates an identity matrix of size `NxN`

##### `np.sqrt`, `np.exp`, `np.sin`, `np.log` - All take an `np.ndarray` and perform the corresponding operation on all values

## np.random Methods

##### [`np.random.rand(d0, d1, ...): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.random.rand.html#numpy.random.rand) - No args gives a single value, pass args gives a matrix with those dimensions

##### [`np.random.randn(d0, d1, ...): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.random.randn.html#numpy.random.randn) - Same as `rand` but samples over a standard normal distribution.

##### [`np.random.randint(low, [high, size]): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.random.randn.html#numpy.random.randint) - Random integers from `low` to `high`

## np.ndarray Methods

##### [`reshape(d0, d1, ...): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.reshape.html#numpy.reshape)

##### [`copy(): np.ndarray`](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.copy.html) Create a new reference to the matrix

##### `max`, `min`, `argmax`, `argmin` - Self explanatory, `arg___` methods return the index at which the match exists

## np.ndarray Properties

##### shape, dtype
