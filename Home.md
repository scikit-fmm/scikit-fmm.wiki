Welcome to the scikit-fmm wiki!


        local_sa = 0
        for path in contour_set.collections[0].get_paths():
            path_list = list(path.iter_segments())
            for i in range(len(path_list)-1):
                p0, p1 = path_list[i][0], path_list[i+1][0]
                local_sa += (np.linalg.norm(p0-p1)).sum()
        return local_sa
