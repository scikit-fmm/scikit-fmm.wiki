Extension velocities not quite working
```python
N     = 50
X, Y  = np.meshgrid(np.linspace(-1, 1, N), np.linspace(-1, 1, N))
r     = 0.5
dx    = 2.0 / (N - 1)
phi   = (X) ** 2 + (Y) ** 2 - r ** 2
speed = np.ones_like(phi)
speed[X>0.25] = 3.0
d     = distance(phi, dx, self_test=True)
exact = np.sqrt(X ** 2 + Y ** 2) - r
d, f_ext = extension_velocities(phi, speed, dx)
t = travel_time(phi, speed, dx)

assert (f_ext<=3.000001).all()
```