After installation, you can launch `real-robots-generate-goals` to generate a file of goals.

```
Usage: real-robots-generate-goals [OPTIONS]

  Generates the specified number of goals and saves them in a file.

  The file is called goals-REAL2020-s{}-{}-{}-{}-{}.npy.npz where enclosed
  brackets are replaced with the supplied options (seed, n_2d_goals,
  n_25d_goals, n_3d_goals, n_obj) or the default value.

Options:
  --seed INTEGER         Generate goals using this SEED for numpy.random
  --n_2d_goals INTEGER   # of 2D goals (default 25)
  --n_25d_goals INTEGER  # of 2.5D goals (default 15)
  --n_3d_goals INTEGER   # of 3D goals (default 10)
  --n_obj INTEGER        # of objects (default 3)
  --help                 Show this message and exit.
```
