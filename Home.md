Welcome to the scikit-fmm wiki!

```python
def contour_length(contour_set):
     """
     Calculate the length of the contours in a matplotlib.contour.ContourSet object.
     ContourSet objects are returned by matplotlib.pyplot.contour()
     """
     total_length = 0.0
     for path in contour_set.collections[0].get_paths():
          path_list = list(path.iter_segments())
          for i in range(len(path_list)-1):
               p0, p1 = path_list[i][0], path_list[i+1][0]
               total_length += (np.linalg.norm(p0-p1)).sum()
        return total_length
```

Fast Marching Method and Level Set Method resources:

http://math.berkeley.edu/~sethian/

http://www.mathworks.com/matlabcentral/fileexchange/24531

http://www.mathworks.com/matlabcentral/fileexchange/6110

http://ktchu.serendipityresearch.org/software/lsmlib/index.html

