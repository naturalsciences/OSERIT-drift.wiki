# Configuration file

The configuration file contains information about the forcings files. It is a json file.

When there is `value` and `keys`, the value `value` must be an integer between `1` and the number of elements in `value`. This integer will represent the option used in the list of option. **Boolean field** means that the field can either contains `1`, meaning that the process will be activated or `0`, meaning that the process will be deactivated. When there is `value` and `units`, the value is expected to be in the units of the field.

Fields starting by `iopt` means that this is an integer to choose between options (at least 2).

The value showed in this wiki is the default value (most of the time)

## Fields in the json file

### Options relatives to the forcings

```json
"iopt_wave":1
```

**Boolean field**, If the wave are read from the files. All the process related to wave should be deactivated if put to `0`.

---

```json
"iopt_meteo":1
```

**Boolean field**, If the meteo is read from the files. All the process related to meteo should be deactivated if put to `0`.

---

```json
"max_stockes":10
```

The Stockes drift due to the waves is either given in the waves forcing or calculated on the fly. If it is computed on the fly, it uses the bathymmetry and the value of the waves. If the waves parameters provided have been computed with another bathymmetry than the one provided, the value of the Stockes drift can go toward infinity or become Nan. This parameters is the maximum speed tolerated for the Stockes drift when computed on the fly, if it becomes larger than that, it is set to 0.

---


```json
"diffusion_slope_distance":{
      "value":0.05,
      "units":"m"
   }
```

The Kz is not constant in space, this forces some correction in the scheme that needs the gradient of the Kz. To do so, the Kz is estimated at the distance provided here above and below the particle location (Will not go below the seabed/above the surface).

---


```json
"iopt_grid_interp":{
      "value":2,
      "keys":[
         "Nearest_neighboor",
         "Nearest_neighboor_faster",
         "Trilinear_interpolation"
      ]
}
```

Which method is used to estimate the value of a variable at the location of the particle.

- `Nearest_neighboor`, will take the value in the grid that is the closest to the particle in distance
- `Nearest_neighboor_faster`, is an optimized version of the nearest neighboor. **It is not yet implemented**
- `Trilinear_interpolation`, will make a trilinear (or bilinear for 2D forcings) interpolation at the position of the particle

### Reading of the domains

#### File name

When a filename is used for the forcings, the path to this file should be given. It is expected that the file end by `YYYYMMDD.nc`.

```file_tree
data
│
└───forcing_dynamic
│   │
│   └───domain1
│       │   ...
│       │   hydro_20240310.nc
│       │   hydro_20240311.nc
│       │   ...
```

The path to read the domain hydro files in this case is `data/forcing_dynamic/hydro_`

#### Look-up table

The look-up table are needed to describe where the values of interest are located in the netcdf.

```json
"look_up_table":{
           "value":[
             1,2,3,2,7,-1
           ],
           "name":[
              "dim_a",
              "dim_b",
              "var_a",
              "var_b",
              "var_c",
              "var_d"
           ]
         }
```

In this case, the model will know that:

- The dimension `a` is the **first** dimension in the netcdf files
- The dimension `b` is the **second** dimension in the files
- The variable `a` is at the **3** position in the files
- The variable `b` is at the **2** position in the files
- The variable `c` is at the **7** position
- The variable `d` is not present in the files for this domain, and when needed the model will look at the value given in the domain after this one

#### Domains

The structure of the domains is as follows:

```json
"domains":[
    {domain1},
    {domain2},
    {domain3}
]
```

There must be at least one domain, but there is not high limit to the number of domain allowed.

Each domain must contains at least one of the following:

- `hydro` and `bathymmetry`
- `waves`
- `meteo`

Example of a domain, with all the fields filled:

```json
{
    "hydro":{...},
    "bathymmetry":{...},
    "waves":{...},
    "meteo":{...}
}
```

##### Hydro

```json
"filename":"path/to/file_"
```

Path to the files.

---

```json
"file_duration":{
        "value":"86400",
        "units":"s"
    }
```

Duration of a file.

---

```json
"start_time":{
        "value":"0",
        "units":"s"
    }
```

When the file starts after _00:00_ (GMT) on the day in the name of the file. For instance, starting at _01:00 AM_ will mean a start time of `3600` seconds.

---

```json
iopt_uniform_depth:1
```

**Boolean field** , if the grid depth given is constant in time (in case of sigma, that means that the value should be `0`)

---

The lookup table is as follows:

- `dim_times`: dimension of the time
- `dim_lons`: dimension of the longitude
- `dim_lats`: dimension of the latitude
- `dim_depths`: dimension of the depths
- `times`: time variable
- `lons`: longitude variable
- `lats`: latitude variable
- `depths`: depth variable
- `uvel`: horizontal current toward the _east_
- `vvel`: horizontal current toward the _north_
- `wvel`: vertical current toward the _top_ of the water colunm
- `depth_tot`: total water column depht (mean depth + zeta at each timestep)
- `temperature`: temperature of the water
- `salinity`: salinity of the water
- `density`: density of the water
- `turbulent diffusivity z`: vertical turbulent diffusivity of the water

##### Bathymetry

```json
"filename":"path/to/file_"
```

Path to the files.

---

The lookup table is as follows:

- `dim_lons`: dimension of the longitude
- `dim_lats`: dimension of the latitude
- `lons`: longitude variable
- `lats`: latitude variable
- `depthmean`: mean water depth

##### Waves

```json
"filename":"path/to/file_"
```

Path to the files.

---

```json
"file_duration":{
        "value":"86400",
        "units":"s"
    }
```

Duration of a file.

---

```json
"start_time":{
        "value":"0",
        "units":"s"
    }
```

When the file starts after _00:00_ (GMT) on the day in the name of the file. For instance, starting at _01:00 AM_ will mean a start time of `3600` seconds.

---

```json
"direction_dirw":{
        "value":90.0,
        "units":"degrees"
    }
```

This parameter is a value in degree relative to the direction of the waves, which is added before the conversion from clockwise to counter-clockwise (if `iopt_clockwise_dirw` is at `1`). The amount should make the direction toward the east. For instance, for waves given from the south in counterclockwise the value should be `90` and `270` in counterclockwise.

---

```json
"iopt_clockwise_dirw":{
        "value":1,
        "keys":[
        "counterclockwise",
        "clockwise"
        ]
    }
```

If the angle given by `direction_dirw` is clockwise, should be at `1`, if it is counter-clockwise should be `0`. The conversion is done from clockwise to counterclockwise if needed by substracting the angle from 0°.

---

The lookup table is as follows:

- `dim_times`: dimension of the time
- `dim_lons`: dimension of the longitude
- `dim_lats`: dimension of the latitude
- `times`: time variable
- `lons`: longitude variable
- `lats`: latitude variable
- `hstt`: height of the waves
- `Tm1`: period of the waves
- `dirw`: direction of the waves

##### Meteo

```json
"filename":"path/to/file_"
```

Path to the files.

---

```json
"file_duration":{
        "value":"86400",
        "units":"s"
    }
```

Duration of a file.

---

```json
"start_time":{
        "value":"0",
        "units":"s"
    }
```

When the file starts after _00:00_ (GMT) on the day in the name of the file. For instance, starting at _01:00 AM_ will mean a start time of `3600` seconds.

---

The lookup table is as follows:

- `dim_times`: dimension of the time
- `dim_lons`: dimension of the longitude
- `dim_lats`: dimension of the latitude
- `times`: time variable
- `lons`: longitude variable
- `lats`: latitude variable
- `uvel wind`: horizontal wind **toward** the _east_
- `vvel wind`: horizontal current **toward** the _north_
- `temperature`: temperature of the air
- `low cloud cover`: low cloud cover between 0-1
- `medium cloud cover`: medium cloud cover between 0-1
- `high cloud cover`: high cloud cover between 0-1
