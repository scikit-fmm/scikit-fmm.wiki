```python
def optimal_path_2d(travel_time, starting_point, dx, coords, 
                 N=100):
    """
    Find the optimal path from starting_point to the zero contour
    of travel_time. dx is the grid spacing 
    Solve the equation x_t = - grad t / | grad t |
    """
    grad_t_y, grad_t_x = np.gradient(travel_time, dx)    
    if isinstance(travel_time, np.ma.MaskedArray):
        grad_t_y[grad_t_y.mask]=0.0
        grad_t_y = grad_t_y.data
        grad_t_x[grad_t_x.mask]=0.0
        grad_t_x = grad_t_x.data

    gradx_interp = RectBivariateSpline(coords, coords,
                                       grad_t_x)
    grady_interp = RectBivariateSpline(coords, coords,
                                       grad_t_y)

    def get_velocity(position):
        """ return normalized velocity at pos """
        x, y = position
        vel = np.array([gradx_interp(y, x)[0][0],
                        grady_interp(y, x)[0][0]])
        return vel / np.linalg.norm(vel)
    
    def euler_point_update(pos, ds):
        return pos - get_velocity(pos) * ds

    def runge_kutta(pos, ds):
        """ Fourth order Runge Kutta point update """
        k1 = ds * get_velocity(pos)
        k2 = ds * get_velocity(pos - k1/2.0)
        k3 = ds * get_velocity(pos - k2/2.0)
        k4 = ds * get_velocity(pos - k3)
        return pos - (k1 + 2*k2 + 2*k3 + k4)/6.0

    x = runge_kutta(starting_point, dx)
    xl, yl = [x[1]], [x[0]]
    for i in range(N):
        xl.append(x[1])
        yl.append(x[0])
        x = runge_kutta(x, dx)
    return yl, xl
```

```python
def normal_direction(phi):
    vectors = np.array(np.gradient(phi))
    norms = np.apply_along_axis(np.linalg.norm, 0, vectors)
    nv = vectors / norms
```