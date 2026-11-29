# Sigmas

Sigmas is a vector that describe the amount of noise added at each step. Vector size is NUM_STEP+1 with last element zero

Sampler has it internally using ```Basic Scheduler``` node that outputs a SIGMAS vector of floats

You can construct sigmas manually giving a vector using ```Manual Sigmas``` node

Examples 25 steps, vector size 26

# Cosine Sigmas

They all seem to follow a cosine shape, starting high, decaying slow, then fast. Not ending at exactly zero.

## Simple 

Is a cosine with a minimum value that is above zero

```python
tensor([1.0000, 0.9917, 0.9829, 0.9735, 0.9633, 0.9524, 0.9406, 0.9278, 0.9140,
        0.8989, 0.8824, 0.8642, 0.8442, 0.8219, 0.7971, 0.7692, 0.7377, 0.7018,
        0.6604, 0.6122, 0.5556, 0.4878, 0.4054, 0.3030, 0.1724, 0.0000])
```

## Sgm Uniform

It keeps the tail end longer, end at an earlier degree of the cosine

```python
tensor([1.0000, 0.9918, 0.9830, 0.9736, 0.9635, 0.9527, 0.9410, 0.9283, 0.9146,
        0.8996, 0.8832, 0.8652, 0.8454, 0.8234, 0.7989, 0.7714, 0.7404, 0.7050,
        0.6643, 0.6171, 0.5616, 0.4955, 0.4153, 0.3160, 0.1899, 0.0000])
```

## Linear Quadratic

```python
tensor([1.0000, 0.9979, 0.9958, 0.9937, 0.9917, 0.9896, 0.9875, 0.9854, 0.9833,
        0.9812, 0.9792, 0.9771, 0.9750, 0.9673, 0.9484, 0.9183, 0.8769, 0.8244,
        0.7606, 0.6856, 0.5994, 0.5019, 0.3933, 0.2734, 0.1423, 0.0000])
```

## DDIM Uniform

Decays faster then cosine, seems to end closer to 90° and start slightly after 0°

```python
tensor([0.9922, 0.9834, 0.9739, 0.9638, 0.9529, 0.9412, 0.9285, 0.9147, 0.8997,
        0.8832, 0.8651, 0.8452, 0.8231, 0.7984, 0.7707, 0.7394, 0.7037, 0.6626,
        0.6148, 0.5586, 0.4915, 0.4099, 0.3087, 0.1798, 0.0099, 0.0000])
```

## Normal

Another cosine variant similar to beta

```python
tensor([1.0000, 0.9914, 0.9822, 0.9724, 0.9618, 0.9503, 0.9379, 0.9244, 0.9097,
        0.8936, 0.8759, 0.8564, 0.8347, 0.8105, 0.7833, 0.7525, 0.7173, 0.6768,
        0.6296, 0.5740, 0.5074, 0.4262, 0.3252, 0.1958, 0.0244, 0.0000])
```

## Beta

Decays faster than DDIM seems to end closer to 90° and start slightly earlier 0°

```python
tensor([1.0000, 0.9982, 0.9945, 0.9889, 0.9815, 0.9727, 0.9622, 0.9495, 0.9350,
        0.9179, 0.8981, 0.8748, 0.8483, 0.8178, 0.7822, 0.7402, 0.6920, 0.6361,
        0.5721, 0.4970, 0.4144, 0.3227, 0.2220, 0.1259, 0.0481, 0.0000])
```

## KL Optimal

Decays extremely quickly

```python
tensor([1.0000, 0.9370, 0.8777, 0.8217, 0.7686, 0.7182, 0.6700, 0.6239, 0.5796,
        0.5369, 0.4957, 0.4558, 0.4171, 0.3795, 0.3427, 0.3067, 0.2715, 0.2369,
        0.2028, 0.1692, 0.1359, 0.1029, 0.0701, 0.0375, 0.0050, 0.0000])
```

# NON Cosine Sigmas


## Karras

Decays very quickly

```python
tensor([1.0000, 0.8550, 0.7284, 0.6182, 0.5227, 0.4400, 0.3689, 0.3078, 0.2556,
        0.2112, 0.1736, 0.1419, 0.1152, 0.0930, 0.0746, 0.0594, 0.0469, 0.0367,
        0.0285, 0.0219, 0.0167, 0.0126, 0.0094, 0.0069, 0.0050, 0.0000])
```

## Exponential

Decays extremely quickly, seems a negative exponential

```python
tensor([1.0000, 0.8018, 0.6428, 0.5154, 0.4132, 0.3313, 0.2656, 0.2130, 0.1708,
        0.1369, 0.1098, 0.0880, 0.0706, 0.0566, 0.0454, 0.0364, 0.0292, 0.0234,
        0.0187, 0.0150, 0.0121, 0.0097, 0.0077, 0.0062, 0.0050, 0.0000])
```
