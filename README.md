# Predator–prey dynamics with Euler and RK4

What happens to the same population cycle when you change the numerical method? These two Python scripts integrate the Lotka–Volterra equations using the same parameters and starting populations.

$$
\frac{dx}{dt}=x(1-y), \qquad \frac{dy}{dt}=y(x-1)
$$

Here, $x$ represents prey and $y$ represents predators. Both scripts start at $(4, 0.2)$ and advance in steps of $0.01$ until approximately $t=40$.

| File | Method | Output |
| --- | --- | --- |
| [main.py](main.py) | Forward Euler | Both populations over time |
| [RK4.py](RK4.py) | Fourth-order Runge–Kutta | Both populations over time |
| [Plots.pdf](Plots.pdf) | Saved figures | View the results without running Python |

## Run

```bash
python -m pip install matplotlib
python main.py
python RK4.py
```

Close the first plot window to return to the terminal before starting the second script. Compare the height and timing of successive peaks. To examine sensitivity to the step size, change `h` in both scripts while keeping the starting populations fixed.
