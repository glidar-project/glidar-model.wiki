Welcome to the `glidar-model` wiki!

`glidar-model` is an implementation of a simple one dimensional atmospheric convection model based on the buoyancy of a warm parcel. It is a combination of a theoretical model depending on observed values. We are using the `metpy` package to calculate theoretical profiles of a lifted parcel. We then compare the theoretical profile with an observation of the background profile to get the buoyancy. We implement a simple entrainment scheme, where the theoretical profile is mixed with the background observation. The vertical velocity is obtained as a numerical integration of the buoyancy.

To use the model you will need to provide the background profiles (pressure, temperature, dew point), including the units. For units we're using the `pint` library. You will also need to provide the surface properties of the thermal: Temperature anomaly, dew point anomaly, entrainment rate for temperature and dew point, and the drag coefficient.

There are a few usage examples in the jupyter notebooks included in the `ntb` folder.

If you just wanna play with the model, we have an application that let's you interactively adjust and explore the dependencies between parameters.