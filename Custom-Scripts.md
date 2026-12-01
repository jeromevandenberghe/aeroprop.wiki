# Custom Scripts

Users can customize their use of AeroProp by writing Python scripts. The framework provides interfaces to several aerodynamic and propulsion solvers, which can be used independently or coupled.

For simulations involving BEMT and SDPM, each script follows a similar procedure:

1. Defining the wing and propeller geometries.
2. Defining the operating conditions and airfoil polars.
3. Configuring the BEMT and SDPM solvers.
4. Running the coupled simulation.
5. Post-processing the results.

The following example is based on the X-57 distributed-propulsion configuration, consisting of a rectangular wing with three propellers distributed along its span.

The simulation uses BEMT and the Conway Johnson model to calculate the propeller induced velocity field, which is then imposed on the wing through the SDPM solver.

The corresponding implementation is available in `test_x57_aeroprop_distributed.py`.

## Defining the geometry and operating conditions

The wing geometry and freestream conditions are defined as follows:

```python
import os
import numpy as np
import bemt
import sdpm

from sdpm.gmsh import MeshLoader
from aeroprop.polars.neuralfoil import get_bemt_polars
from aeroprop.coupling.bemt_sdpm import run_bemt_sdpm_solver

span = 3.048
chord_ref = 0.7141
area = span * chord_ref

vinf = 29.838
rho = 1.225
alpha_deg = 0.0
mach = 0.087674
```

where `span` is the wing span, `chord_ref` is the reference chord, `area` is the reference surface area, `vinf` is the freestream velocity, `rho` is the air density, `alpha_deg` is the angle of attack in degrees, and `mach` is the freestream Mach number.

### Propeller positions

AeroProp supports multiple propellers distributed along the wing. Their positions are specified using:

```python
prop_centers = np.array([
    [-0.259, -span / 4.0, -0.108],
    [-0.259,  0.0,        -0.108],
    [-0.259,  span / 4.0, -0.108]
])

rotation_sign = -1.0
```

Each row of `prop_centers` contains the three-dimensional coordinates of a propeller center:

```python
[x, y, z]
```

The coordinates must be expressed in the same reference system as the wing mesh.

The parameter `rotation_sign` specifies the direction of the propeller-induced tangential velocity:

- `rotation_sign = 1.0`: Positive rotation about the x-axis (counterclockwise when viewed from downstream, looking upstream).
- `rotation_sign = -1.0`: Negative rotation about the x-axis (clockwise when viewed from downstream, looking upstream).

These conventions assume a positive tangential velocity returned by the wake model. The parameter only changes the sign of the tangential velocity component; the axial and radial components remain unchanged.

For multiple propellers, the rotation direction can be specified individually:

```python
rotation_sign = [1.0, -1.0, 1.0]
```

### Propeller geometry

The propeller geometry and operating conditions are defined as follows:

```python
n_blades = 5
radius_tip = 0.576 / 2.0
radius_hub = 0.1168 / 2.0
collective_pitch = 0.0
n_elements = 50

rpm = 4550.0
omega = rpm * 2.0 * np.pi / 60.0
```

The radial chord and twist distributions are then loaded from a geometry file:

```python
thisdir = os.path.dirname(os.path.abspath(__file__))
geometry_dir = os.path.join(thisdir, 'geometry')

blade_file = os.path.join(geometry_dir, 'blade_geometry.txt')
mesh_file = os.path.join(geometry_dir, 'wing_mesh.msh')

blade_data = np.loadtxt(blade_file, skiprows=1)

radius_vect = np.asarray(blade_data[:, 0]) * radius_tip
chords_vect = np.asarray(blade_data[:, 1])
twists_vect = np.deg2rad(np.asarray(blade_data[:, 2]))

r, chord, twist = bemt.generate_bemt_mesh(radius_vect, chords_vect, twists_vect, n_elements=n_elements)
```

The function `generate_bemt_mesh` interpolates the blade geometry onto the prescribed number of radial elements.

## Defining the airfoil polars

AeroProp provides an interface to NeuralFoil for generating airfoil polars.

For the X-57 example, the MH114 airfoil is used:

```python
aoa_bounds = [-20, 20]
Reynolds_bounds = [20000.0, 500000.0]

n_aoa_vals = 100
n_Re_vals = 100

Re_vect, polar_aoa_vect, cl_matrix, cd_matrix = get_bemt_polars(
    aoa_bounds, Reynolds_bounds, n_aoa_vals, n_Re_vals,
    None, 'mh114', xtr_lower=0.0, xtr_upper=0.0
)
```

The function returns the Reynolds number vector, angle of attack vector, and corresponding lift and drag coefficient matrices.

The polar data are subsequently converted into the format required by the BEMT solver.

For additional information on the BEMT configuration, refer to the [[BEMT Wiki](https://github.com/jeromevandenberghe/BEMT/wiki)](https://github.com/jeromevandenberghe/BEMT/wiki).

## Configuring BEMT

Each propeller is configured using a dictionary containing its geometry, operating conditions, airfoil polars, wake model, and solver settings.

```python
bemt_cfg_1 = {
    'geometry': {
        'radius_vect': r.tolist(),
        'chords_vect': chord.tolist(),
        'twists_vect': twist.tolist(),
        'radius_hub': radius_hub,
        'radius_tip': radius_tip,
        'collective_pitch': collective_pitch,
        'n_elements': n_elements,
        'n_blades': n_blades,
        'airfoil_thickness_ratio': 0.1302,
    },
    'performance_map': {
        'vinf_vect': [vinf],
        'Omega_vect': [omega],
        'collective_pitch_vect': [collective_pitch],
        'altitude_vect': [0.0],
    },
    'wake': {'method': 'ConwayJohnson'},
    'polars': {
        'Re_vect': Re_vect.tolist(),
        'alpha_vect': np.deg2rad(polar_aoa_vect).tolist(),
        'cl_matrix': cl_matrix.T.ravel(order='C').tolist(),
        'cd_matrix': cd_matrix.T.ravel(order='C').tolist(),
    },
    'freestream': {
        'vinf': vinf,
        'altitude': 0.0,
        'Omega': omega,
        'aoa': np.deg2rad(alpha_deg),
    },
    'solver': {
        'max_iter': 1000,
        'tol': 1e-6,
    },
}
```

The `wake` entry selects the model used to evaluate the propeller induced velocity field. In this example, the Conway Johnson model is selected.

### Configuring multiple propellers

For a configuration involving several propellers, AeroProp requires a list of BEMT configurations.

Since the three propellers in this example are identical and operate under the same conditions, the same configuration is used for each:

```python
bemt_cfg = [bemt_cfg_1] * 3
```

The number of configurations must correspond to the number of propeller centers.

Different configurations can also be supplied to represent propellers with different geometries or operating conditions:

```python
bemt_cfg = [bemt_cfg_1, bemt_cfg_2, bemt_cfg_3]
```

## Configuring SDPM

The SDPM solver is initialized using the wing mesh and reference geometry.

### Loading the wing mesh

```python
mesh = MeshLoader(mesh_file).run()

problem = sdpm.Problem(mesh)
problem.setGeometry(area, chord_ref, 0.0, 0.0, 0.0, False)
problem.setFreestream(np.deg2rad(alpha_deg), 0.0, mach)
```

The wing is then added to the problem:

```python
wing = sdpm.Body(mesh, 'Wing')
wing.addWake('wTe', chord_ref, 10)
wing.initialize(1, 1)

problem.addBody(wing)
```

Here, `Wing` is the name of the aerodynamic body in the mesh, while `wTe` identifies the trailing edge to which the wake is attached.

The SDPM solver is then instantiated and initialized:

```python
solver = sdpm.Solver(problem, vrb=1)
solver.update()
```

For more information about SDPM geometry, mesh generation, and solver configuration, refer to the [[SDPM Wiki](https://gitlab.uliege.be/am-dept/sdpm/-/wikis/home)](https://gitlab.uliege.be/am-dept/sdpm/-/wikis/home).

The BEMT–SDPM coupling requires the `jerome` branch of the SDPM repository.

## Running the coupled simulation

Once BEMT and SDPM have been configured, the coupled calculation can be performed using:

```python
results = run_bemt_sdpm_solver(
    solver, bemt_cfg, prop_centers, rotation_sign=rotation_sign
)
```

The function computes the propeller performance and associated induced velocity fields, then applies these velocities to the SDPM aerodynamic calculation.

The current coupling is one-way: the propellers influence the aerodynamic solution, without feedback from the wing to the BEMT solver.

The function returns a dictionary containing the aerodynamic and propulsion results.

## Post-processing the results

The aerodynamic coefficients can be extracted using:

```python
CL = results['CL']
CDi = results['CDi']
```

The dimensional aerodynamic loads are obtained from:

```python
qS = 0.5 * rho * vinf**2 * area

lift = CL * qS
drag = CDi * qS
```

The total propeller thrust and power can be accessed using:

```python
thrust = results['thrust']
power = results['power']
```

The propeller induced velocities are also available at the SDPM panel centers:

```python
panel_centers = results['panel_centers']
propeller_velocity = results['propeller_velocity']
```

The results can then be displayed:

```python
print('CL =', CL)
print('CDi =', CDi)
print('Lift (N) =', lift)
print('Induced drag (N) =', drag)
print('Total thrust (N) =', thrust)
print('Total power (W) =', power)
print('Maximum induced speed (m/s) =', max_velocity)
```