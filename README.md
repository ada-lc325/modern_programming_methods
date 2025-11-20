# ACS-1-deepimpact

This is a very brief Readme to familiarise you with how to install and run the tool you will develop. You should expand and elaborate on this in your final version.

## Installation

To install the module and any pre-requisites, from the base directory run
```
pip install -e .
```  

## Downloading postcode data

To download the postcode data
```
python download_data.py
```

## Automated testing

To run the pytest test suite, from the base directory run
```
pytest tests/
```

Note that you should keep the tests provided, adding new ones as you develop your code. If any of these tests fail it is likely that the scoring algorithm will not work.

## Documentation

To generate the documentation (in html format)
```
python -m sphinx docs html
```

See the `docs` directory for the preliminary documentation provided that you should add to.

## Example usage

For example usage see `example.py` in the examples folder:
```
python examples/example.py
```

## Airburst solver usage

### Overview
solver.py is designed to model the atmospheric entry of meteoroids, predict the consequences of airburst or cratering events. It solves a system of differential equations describing meteoroid dynamics, computes key outputs such as burst altitude, burst energy, and burst distance using empirical airblast models.

### Inputs
- Meteoroid radius (m)
- Meteoroid speed (m/s)
- Meteoroid density (kg/m³)
- Meteoroid strength (Pa)
- Trajectory angle (degrees)
- Output timestep (s)

### Outputs
Dictionary of outcomes:
- Event type
- Peak energy loss per unit height
- Burst altitude
- Horizontal distance travelled to reach burst altitude
- Burst energy

### Core functions
The solver implements:

Drag and ablation dynamics:
$$ frac{dv}{dt} & = \frac{-C_D\rho_a A v^2}{2 m} + g \sin \theta $$ 
Mass loss:
$$ frac{dm}{dt} & = \frac{-C_H\rho_a A v^3}{2 Q}$$ 
Spreading rate:
$$ r\frac{d^2r}{dt^2} = C_D \frac{\rho_a}{\rho_m} v^2$$
Break-up criterion:
$$\rho_a v^2 = Y$$
Kinetic energy:
$$1/2 mv^2$$

### Usage
For airburst solver usage see `solver.py` in the deepimpact folder:
```
python deepimpact/solver.py
```

Interface
```
python deepimpact/user_interface.py
# Link will be created to access the 
```

### APIs
'solve_atmospheric_entry'
Solve the system of differential equations for a given impact scenario, by using a single Runge-Kutta 4th order step to compute derivatives.

'calculate_energy'
Calculate the kinetic energy lost per unit altitude in kilotons TNT per km, for a given solution.

'analyse_outcome'
Inspect a pre-found solution to calculate the impact and airburst stats

### Testing
Includes:
- Nominal cases to test physical validation.
- Edge conditions considering infinitely low and high values for inputs. 
- Analytical comparison for velocity vs. altitude, energy deposition vs altitude.
- Multiple scenarios with varying meteoroid parameters.
- Exponential and tabulated atmospheric profile options.

Run tests:
```
pytest tests/
```

## More information

For more information on the project specfication, see the python notebooks: `ProjectDescription.ipynb`, `AirburstSolver.ipynb` and `DamageMapper.ipynb`.
